# workerd 及同类开源项目：SQLite 在非本地 PVC 上的 I/O 优化调研

> 文档版本: v1.0
> 日期: 2026-12-21
> 状态: 调研稿；含后续 NFS 端点验证计划，未做性能实测
> 范围: 拆解 workerd（Cloudflare 开源 Workers 运行时，2026-12 的 bucket-backed 集群实验特性）及其同类开源项目（celld、Rivet OpenOrange、Litestream、LiteFS、Turso/libSQL、rqlite、dqlite、Ceph libcephsqlite、Kine 等）如何把 SQLite 的 I/O 落到非本地存储上、各自优化了什么；给出把同一组手法映射到 Kubernetes 非本地 PVC（网络块设备 / NFS 类文件系统）的选型与参数建议；并列出以 OpenClaw 新版本 SQLite 模式为原型的 NFS 端点验证计划
> 证据: 阅读 cloudflare/workerd、k3s-io/kine、openclaw/openclaw 源码与文档，SQLite 官方文档（useovernet/wal/pragma），Litestream / LiteFS / Turso / rqlite / dqlite / Ceph 官方文档；OpenClaw 原型为本仓库关联项目（D:/pro/AgentTeams 体系）；未做性能实测，本文性能数字均引用来源或标注为机制推断
> 关联: [高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)、[Rivet OpenOrange 存储一致性拆解](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)、[Agent 沙箱持久化方案原型与 LayerFS 评估](./agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md)、[Team Controller 沙箱存储选型](./team-controller-storage.md)

---

## 0. 结论

先把一句话说清楚：**SQLite 的随机 4KB 页写、POSIX 锁、`-shm` 共享内存和每次提交的 fsync，本身就假设“本地文件系统 + 单机”。** 非本地 PVC 上能做的优化，不是让 SQLite 把网络盘当本地盘用，而是从四个层面改 I/O 形态：

1. **存储语义层**：区分 RWO 网络块设备（Ceph RBD / Longhorn / iSCSI / NVMe-oF）和 RWX 网络文件系统（NFS / CephFS / Longhorn RWX 的 NFSv4）。WAL 只能在“同一主机、共享内存可用”的前提下工作；网络文件系统上应从 WAL 回退到 rollback journal，且最好只做快照/冷层。
2. **提交语义层**：把“每条语句一次提交/一次 fsync”变成“事务批 + 组提交”；把每次事务的锁协商（`locking_mode=EXCLUSIVE`）和 journal 文件创建/删除（`journal_mode=PERSIST`）省掉；把 checkpoint 从热路径挪走。Ceph VFS 文档给出的量级：默认 30ms/事务 → EXCLUSIVE 15ms → WAL+EXCLUSIVE 2–5ms，是网络盘上"每次提交打一次网络 RTT"的直接体现（[Ceph libcephsqlite]）。
3. **架构顶层**：把“权威持久化”从 SQLite 文件本身拆出去，SQLite 只做本地热库或内存镜像。workerd / celld / Rivet OpenOrange 都把提交转成**追加式页帧日志（LTX / Cap'n Proto page frames）**，本地盘落 WAL/日志，按批上传到 bucket/PVC，按快照压缩，崩溃后按快照+日志重放；dqlite 更进一步，SQLite 的 VFS 放在内存里，磁盘上只持久化 Raft 日志。
4. **单写者 + fencing 层**：所有项目都用“租约/epoch/CAS/独占锁 + 单写者”保证不会有第二个写者；这既是一致性前提，也顺带消除网络文件系统上最不可靠的那部分锁语义。

按“如果只能在非本地 PVC 上跑 SQLite，该先做什么”排序：

| 优先级 | 方向 | 代表做法 | 预期收益 | 主要风险 | 验证项 |
|---|---|---|---|---|---|
| P0 | 判定 PVC 语义；RWX（NFS/CephFS）上禁止 live SQLite | SQLite 官方 `useovernet`；OpenClaw 自动策略；workerd/LiteFS 等都不让 SQLite 走共享文件系统 | 消除数据损坏 | 无（这是前提） | H1/H13/H14 |
| P0 | 单写者 + 事务批处理（组提交） | workerd output gate 隐式事务；rqlite bulk/batch；liustack group commit；OpenClaw 单 Gateway | 吞吐提升最直接，常是数量级 | 延迟略增；批量过大导致事务回滚成本 | H4 |
| P1 | RWO 网络块设备上直接调 SQLite 参数 | `WAL`、`synchronous=NORMAL`、`locking_mode=EXCLUSIVE`、`journal_mode=PERSIST`（rollback 时）、更大 `page_size`/`cache_size`、checkpoint 调优 | 把 RTT 次数降下来；Ceph 文档量级 2–5ms/事务（WAL+EXCLUSIVE） | `page_size` 只能新库设；`synchronous=NORMAL` 牺牲掉电持久性；EXCLUSIVE 禁多连接 | H2/H3/H5/H6/H7/H8 |
| P1 | 本地盘做热库 + 异步复制/快照到 PVC/S3 | Litestream sidecar（LTX）；LiteFS；Turso embedded replica；空目录 emptyDir + 复制 | 写路径回到本地盘；网络只承载顺序日志/快照 | RPO > 0；恢复时间；sidecar 与重启协调 | H10/H12 |
| P2 | 自研/引入 actor 级存储（页面日志 + 快照 + fencing） | workerd cluster（bucket 页帧日志 + 组上传 + 快照压缩）；celld（LTX + peer 落盘确认）；Rivet OpenOrange（3 副本 volume log + S3 冷层） | 可跨节点 HA；提交只付一次批量上传 | 工程量大（周级到月级）；恢复重放与压缩复杂度 | H11 |
| P2 | 共识式复制，每节点本地 SQLite | rqlite（Raft + WAL 本地）；dqlite（内存 VFS + Raft log） | 不依赖共享盘；读本地 | 每写一次共识 fsync；延迟取决于网络 | 不在本次 NFS 直接验证范围（需多节点） |

**对 OpenClaw 原型最重要的一条**：OpenClaw 当前策略在网络文件系统上把 journal mode 回退为 `DELETE`（rollback），并拒绝 SSHFS；这意味着 NFS 端点上默认路径**没有 WAL 的批量提交优势**。所以验证计划（第 11 节）应先把“rollback 模式下的基线+可调项”测清楚，再对比“本地盘热库+快照/LTX”和“单客户端强制 WAL 的边界实验”，最后才决定是否值得做 workerd 式页日志。

---

## 1. 基线：SQLite 在非本地 PVC 上慢/坏在哪里

### 1.1 先区分两类 PVC

| 类型 | 典型实现 | 语义 | 对 SQLite 的影响 |
|---|---|---|---|
| 网络块设备 RWO | Ceph RBD、Longhorn（iSCSI）、OpenEBS Mayastor（NVMe-oF）、云盘（EBS/云硬盘） | 单节点 attach，节点内是一个普通 ext4/xfs 块设备；K8s `ReadWriteOnce` 是**节点级** | 锁/共享内存语义与本地盘相同（同一节点内）；但每次写、每次 fsync 都是网络/副本往返，延迟和 p99 抖动是主要成本 |
| 网络文件系统 RWX | NFS（含 Longhorn RWX 的 NFSv4 share-manager）、CephFS、SMB/CIFS、JuiceFS、WekaFS、9p/virtiofs | 多节点并发挂载同一目录；锁、缓存一致性、mmap 语义依赖实现 | 不能跑 WAL 模式（共享内存不跨主机）；POSIX 锁在部分实现上不可靠；SQLite 官方明确不建议 |

### 1.2 四条硬约束（有出处）

1. **WAL 不能跨主机**：SQLite 官方 WAL 文档：“All processes using a database must be on the same host computer; WAL does not work over a network filesystem.” 原因是 WAL 需要一个所有连接共享的 wal-index（`-shm` 文件 mmap 的共享内存），且在多个主机上 mmap 页不具备一致性（[SQLite WAL]）。
2. **网络文件系统的锁与 fsync 不可靠**：SQLite `useovernet` 文档指出，网络文件系统的 sync 和文件锁可靠性因实现而异，锁错误会直接导致损坏；`How To Corrupt` 也把“网络文件系统（尤其 NFS）上损坏或缺失的锁实现”列为已知损坏原因（[SQLite useovernet]；Open WebUI 的排障文档甚至直接写“No setting fixes this while SQLite stays on network storage”）。
3. **每次提交都要 fsync；网络盘上就是一次网络 RTT（或更多）**：rollback journal 模式一次事务至少涉及 journal 写 + fsync + 数据库页写 + fsync + journal 失效（DELETE 模式还要 unlink/create 文件）；WAL 模式把页追加到 `-wal`，但也需要按策略 fsync 与周期性 checkpoint。Ceph VFS 文档给出的数字最直观：默认小事务最多 30ms，`locking_mode=EXCLUSIVE` 降到 15ms，WAL+EXCLUSIVE 降到约 2–5ms，且整体仍比本地 SSD 慢 3–10 倍（[Ceph libcephsqlite]）。
4. **checkpoint / VACUUM 会带来写放大与长尾**：checkpoint 把 WAL 中的页按随机位置写回主库并 fsync；VACUUM 重写整个库。rqlite 文档明确写出 snapshot 期间**写被阻塞**；`VACUUM` 会暂时占用两倍空间并阻塞写（[rqlite performance]）。

### 1.3 一个现实的中间地带

`ReadWriteOnce` 不等于“只有一个 Pod”：它只约束到节点级，同一节点上滚动更新期间旧 Pod 和新 Pod 可能同时挂同一块 PVC。单机多进程场景下 SQLite 的锁仍然有效（因此不会立刻坏），但如果文件系统换成了 NFS/CephFS，就没有这层保护。工程上要配合：

- 单写者部署（`strategy: Recreate`，或应用层 leader election / 租约）
- 不把 `-wal`/`-shm` 放到不具备共享内存语义的网络文件系统
- 在 NFS 上宁可回退 `journal_mode=DELETE` 并接受性能损失，也不要赌锁语义

---

## 2. workerd（Cloudflare）：本地 WAL + bucket 页帧日志 + 组提交

### 2.1 单节点基线

workerd 里每个 Durable Object 一个 SQLite 数据库（`ActorSqlite`，见 `src/workerd/io/actor-sqlite.h`），关键机制：

- **按 turn 合并写入**：同一 JS turn 内（没有 `await` 隔开）的多次写“automatically be combined into a single atomic write”，用事务包起来；注释直说这会让 “SQLite … coalesce writes across statements that modify the same page”。
- **提交闸门（output gate）**：提交完成后才放行输出；`commitCallback` 返回的 promise 会挡住响应，供复制层接 durability proof。
- **数据落在本地磁盘**：DO 的 DB 目录包含 SQLite 文件、WAL 和 `-shm`；旧版本说明里提到“关闭最后一个连接时把 WAL checkpoint 回文件”。
- **可插拔 VFS 与 VFS options**：`src/workerd/util/sqlite.c++` 的 `Vfs` 支持覆盖设备能力标志（如默认上报 `SQLITE_IOCAP_POWERSAFE_OVERWRITE`）和 `sync` 选项；只有 `sync=false` 才会设 `PRAGMA synchronous=OFF`（测试/内存场景），正常路径仍依赖 fsync。

### 2.2 集群模式（2026-12-03 公布的实验特性）

官方 changelog 描述：“persists each Durable Object SQLite database in the bucket and uses conditional writes to choose one leader for each object, with no consensus service.”（[workerd changelog]）源码与文档细节如下：

| 环节 | 做法 | 为什么能扛网络存储 |
|---|---|---|
| 权威存储 | 本地仍保留 DB+WAL；对象日志写到 bucket，位于 `do/<namespace>/<object>/log/<session>/<end>` | 本地盘只承担 SQLite 的随机页写；网络只收追加式日志 |
| 提交捕获 | VFS 观察 `-wal` 的每次写入（`WalObserver` / `on_disk_observed`），一个 commit 的脏页帧被抓成一条记录 | 只传“本次提交写过的页”，不是整库 |
| 批与合并 | 每次 commit 的页帧先攒批，**组提交**：“Commits upload as a group … one at a time uploads everything captured so far on behalf of all, so a hot object pays an upload per group, not per transaction”；同一页在一个 run 内多次写，只保留最新版本 | 把一次对象上传的 RTT 摊到多条事务上 |
| 压缩与格式 | 每个文件 gzip，gzip 尾部带 CRC32 与长度，损坏/截断会在重放时失败而不是写出坏数据 | 减少网络字节数；重放可校验 |
| 确认规则 | 上传之后**重新读取 `leader.json`**，确认自己仍是该 object 的 leader 且 epoch 未变，才确认；文档原话：“each write takes at least one upload to the bucket” | 把“写已持久化”和“我仍是合法写者”合并成一次条件化证明 |
| 快照/压缩 | 后台 `tier/compact`：把 `snapshot` 与后续 batches 重放合并成新的 `snapshot/<session>/<frame>`，删除被覆盖的旧文件；**重放的是日志，不是活库**，跑在事件循环之外 | 控制恢复时读的文件数（“so a takeover's restore reads one file, not one per upload”） |
| 恢复 | 新 leader 读 `leader.json`（CAS 接管）→ 取该 session 的最近快照 + 之后 batches，逐帧回放（并行下载以掩盖桶延迟） | 恢复只依赖 bucket，不依赖旧节点的本地盘 |
| Fencing | 每 object 一个 leader 记录（CAS 抢占）；每个 epoch 有独立前缀；旧 leader 的晚到写入只能落到旧前缀，没人读 | 用条件写代替分布式锁；无需共识服务 |
| 租约与自我隔离 | 节点租约 20 秒、每几秒续约、每 3 秒 list 其他租约；租约将过期/时钟偏>2s/记录不一致/事件循环卡 60s → 自杀退出 | 网络分区时宁可退出，不让旧 leader 继续确认写 |
| 驱逐 | 对象空闲可被驱逐出内存/本地状态；再次访问时从日志恢复 | 高密度部署下的资源控制 |

K8s 部署文档（`site/docs-site/content/docs/kubernetes.md`）也明确了这一模式的部署形状：一组无状态 workerd 实例共享一个 S3/R2/GCS/Azure Blob bucket，实例间私网 7000 端口互连（不加密，需 NetworkPolicy），每实例有 `do-storage` 本地可写磁盘服务；需要 NTP 时钟同步（与 bucket 时钟差>2s 直接退出）。坏掉一个实例后，其对象要等租约过期（约 20 秒）才能被别的实例接管。

### 2.3 把 workerd 翻译成“非本地 PVC”语言

- **workerd 的做法本质上是“本地热 + 远端追加日志”**：如果 K8s 里只能拿到网络 PVC，正确的映射不是“把 DO 状态目录放到 NFS PVC 上”，而是：
  - PVC/S3 承担 `log/`、`snapshot/` 的角色（不可变对象，顺序读为主，条件写/rename 做提交点）；
  - SQLite 文件与 WAL 留在节点本地盘（emptyDir/hostPath/local PV）；
  - 如果要复用现有 PVC 而不是 S3：把“对象上传 + 条件写`leader.json`”换成“PVC 上写临时文件 + fsync + 原子 rename + manifest CAS/文件锁服务”，语义等价但需要自己实现（参见第 7 节与 Rivet 文档）。
- **不要照搬的部分**：`synchronous=OFF` 只用于测试；普通单节点 workerd 的本地 WAL 是正常 fsync 语义；集群模式的对象级组提交和压缩是为大量小 DO 设计的，普通单库服务未必需要这么大的工程。

---

## 3. celld（Deno）：LTX 日志 + peer 落盘确认

celld 是 Deno 团队 2026-08 开源的“单二进制自托管 Workers/DO”守护进程，仓库 `denoland/celld`。当前 README 已声明不再发布新版本、团队并入 Cloudflare 并将工作合入 workerd（[celld README]），但它的存储路径很值得看：

- 每个 Durable Object 是一个 cell，拥有自己的 SQLite 数据库；fleet 共享一个 bucket；节点用 bucket 里的条件写声明 cell 所有权，并携带 **ownership epoch** fence 掉失去所有权的节点（与 workerd 同构）。
- 捕获 SQLite 提交使用 **LTX 复制格式**（和 LiteFS/Litestream 同一系），“captures each committed SQLite write in the LTX replication format”。
- **单节点 fleet**：写入在被上传到 bucket 之后才确认（ack）。
- **≥2 节点 fleet**：写在被 owner 的一个或两个 follower peer **落本地盘**之后即确认，之后 celld 再异步上传到 bucket（[OpenReplay: Self-Hosting DO with celld]）。
- 接管时先恢复前 owner 未关闭的 open log，再 restore。

I/O 要点：

1. **把确认点从远端存储挪到 peer 节点本地 NVMe**：与 workerd 的“每次确认至少一次 bucket 上传”相比，peer 落盘确认把提交 RTT 从对象存储/网络文件系统降到机房间一次同步复制；bucket 变成异步冷层。
2. **LTX 是“页级事务日志”而不是 SQLite 文件复制**：只传脏页（带校验和），可以压缩/合并/快照；恢复按 TXID 连续重放。
3. 它的代价是 fleet 需要至少两台节点、且需要正确的成员发现与 peer 鉴权。

---

## 4. Rivet OpenOrange：自适应 VFS 页协议 + 3 副本日志 + S3 冷层

本仓库的《Rivet OpenOrange 存储一致性拆解》已经拆过源码（`engine/packages/sqlite-embedded-filesystem`、`sqlite-embedded/src/vfs/transport.rs` 等），这里只提炼对“非本地 PVC 上的 SQLite I/O”有迁移价值的部分：

- **每个 Actor 一个 SQLite**，通过自定义 VFS 把 4 KiB 页读写重定向到 depot volume；SQLite 文件在 volume 里是 `/actor/sqlite/main.db`，文件内容不存 SQLite BLOB。
- **页协议**：每次提交带 `expected_head_txid`，与当前 head 不一致直接 `HeadFenceMismatch`；大事务分 shard **staged commit**（每段 SHA-256，`CommitStageBegin/Segment/Finalize`），最后一次性可见。
- **日志与多数派**：volume log 3 副本，shard 落盘后返回，客户端收到 2/3 ack 才确认；S3 只是后台冷层（SlateDB on S3），不在写路径上。
- **限额与缓存**：有 `MAX_COMMIT_DIRTY_PAGES * PAGE`/`max_transaction_bytes` 的事务上限、进程级 page cache 预算（避免每连接各占一份 cache_size）。
- **设备抽象建议**：live SQLite 不放 NFS/CephFS；iSCSI 这类块设备只提供块语义，不能多挂同一个 ext4/xfs；要么单挂+租约，要么 3 副本日志（或带 SCSI-3 PR 的单写者）。

I/O 要点：**“页级日志”比“SQLite 文件级复制”更适合网络存储**——因为只追加、可批、可压缩、可校验；同时明确把“热层（SSD/内存）”与“冷层（S3/PVC）”分开。

---

## 5. 单机复制/备份系：Litestream、LiteFS、Turso/libSQL

### 5.1 Litestream：本地库 + WAL→LTX 异步复制

来自 Litestream 官方 “How it works”：

- 它接管 checkpoint：开一个长读事务阻止别的进程 checkpoint/重置 WAL，自己读取新增的 WAL 页，打包为 **LTX** 文件（单调递增 TXID，带校验和），默认 `max-sync-wal-bytes` 64 MiB；LTX 先 staging 在库旁的隐藏目录（如 `.db-litestream`），再上传。
- **多层压缩**：L0 每次 sync 的小批；L1/L2/L3 默认每 30 秒/5 分钟/1 小时合并；Snapshots 默认每 24 小时全量一份。
- **恢复**：取不越过目标点的最新 snapshot，再按 TXID 顺序回放 LTX；有缺号就拒绝恢复，避免“看起来恢复成功但少了事务”。

I/O 要点：源库完全在本地文件系统上，复制是异步顺序写；读/写延迟与网络存储解耦。**K8s 典型落地**就是“DB 放 emptyDir/本地 PV + Litestream sidecar 把 LTX 写到 NFS PVC/S3”。scrap 项目 2026-11 的 ADR 就是真实案例：集群只有 NFS 动态存储，作者明确写“数据库不能放 NFS，所以把 DB 放 emptyDir，Litestream sidecar 复制到 NFS 上的路径”（[scrap ADR 0046]）。

### 5.2 LiteFS：FUSE 拦截 SQLite 事务，按节点全量本地副本

来自 Fly.io 的 “How LiteFS Works”：

- LiteFS 是一个 FUSE 直通文件系统，拦截 SQLite 的文件 I/O：rollback journal 模式下在 journal 失效时把脏页集合拷出；WAL 模式下读取 WAL 尾部新增帧，生成 **LTX** 事务文件。
- 每个节点保存**完整的本地 SQLite 副本**，读走本地；只有一个 primary 接受写，写经 Consul 租约选出 primary 并异步复制到其他节点（不是同步确认）。
- 每个库维护 TXID + rolling checksum；如果旧 primary 出现了未复制的写，新 primary 接管后能靠校验和发现分裂并自动从新 primary 快照重建，避免静默双写。
- 风险边界：异步复制意味着丢已确认写的可能性；Consul 租约 + 校验和是最后防线。它同样假设每节点本地有库。

### 5.3 Turso / libSQL embedded replica：本地读，写走远端主库

Turso 文档描述：

- 本地配置一个 SQLite 文件作为 `url`（读本地），远端主库作为 `syncUrl`；默认**写发送到远端主库**，本地不先写；写成功后本地副本再自动应用变化（read-your-writes）；也可开 `offline` 模式本地写。
- 同步以 4KB 页帧为单位；一次导致 B-tree 分裂的写可能产生很多新帧；本地 WAL 脏状态重启可能触发重放全量日志；同步过程中不要用别的连接打开本地库（会损坏）。
- 读性能来自本地副本；写延迟=到主库的 RTT。

I/O 要点：**读多写少**场景适用；它不让写路径碰非本地 PVC，只是把读副本放本地。对于 OpenClaw 这种“一个 Gateway 进程、以写为主/读写混合”的场景，更多是启发（把只读查询/报表/会话读取从主库分流），不是直接解法。

---

## 6. 共识复制系：rqlite、dqlite

### 6.1 rqlite：每节点本地 SQLite + Raft 日志

rqlite 设计文档与性能文档：

- 每个节点有自己的 SQLite 文件（WAL 模式），所有写命令先走 Raft 日志（leader 收到后复制给多数派并 `fsync` Raft 日志），再应用到本地 SQLite；读可本地（取决于一致性级别）。
- SQLite 侧配置为 `journal_mode=WAL` + `synchronous=OFF`，周期性切到 `synchronous=FULL` 把整库 fsync 一次；重启从最后一次已 fsync 的 SQLite 开始，若有疑问就从 Raft 日志重建（Raft 日志才是权威记录）。
- 性能文档直言磁盘性能是低延迟网络下最大瓶颈（每次 Raft 写都要 fsync）；批量/事务提交“often by two orders of magnitude”提升吞吐；`Queued Writes` 用耐久性换数量级写性能；内存盘可带来约 100x（但整集群掉电全丢）。
- 快照会**阻塞写**；`VACUUM` 也会阻塞写并暂时占用双倍空间。

I/O 要点：**不要双写两份持久状态**（Raft 日志一份，SQLite 文件再来一份全同步），用“日志权威 + SQLite 可重建”的方式降低 fsync 负担；批处理是第一性能杠杆。

### 6.2 dqlite：内存 VFS + Raft 日志是唯一持久化

Canonical dqlite 的复制文档：

- dqlite 配置 SQLite 使用自定义 VFS，SQLite 看到的文件都在**进程内存**里（不落盘）；WAL 索引的锁也用内存标志而不是 POSIX 锁。
- 写事务提交时，dqlite 收集本事务产生的页面，编码成一条 Raft 日志条目，复制到多数派；quorum 持久化后，才更新内存 WAL 镜像、释放写锁并回复客户端。
- 写锁在复制期间保持“已占有”，阻止并发写；事务若复制超时失去领导权则返回错误让客户端重试。
- 所有节点独立定期 checkpoint（把 WAL 应用到数据库镜像）。

I/O 要点：**内存 VFS + 只持久化一份共识日志**彻底消除了“SQLite 页写 + 复制日志”两份 I/O 的放大；代价是实现复杂度与对共识延迟的强依赖。

---

## 7. 直接把 VFS 架到对象存储：Ceph libcephsqlite

Ceph 提供的 `libcephsqlite.so` 是一个 SQLite VFS，把数据库条纹化（striper）存到 RADOS 对象池；文档给了非常具体的网络存储调优清单，也给了“损坏模式”的边界，是少有的“把 SQLite 直接放到远端存储上”的官方工程样本：

**参数与效果（Ceph 文档原话/数字）：**

| 项 | 建议 | 理由/效果 |
|---|---|---|
| `PRAGMA page_size = 65536` | 新建库设 64K（SQLite 上限） | 减少 OSD 读写次数，“improve throughput and latency”；只能在建库前/rollback 模式下改 |
| `PRAGMA cache_size = 4096` | 增大页缓存（64K 页时 4096 页=256MB） | VFS 自己不做读缓存/写缓冲，全交给 SQLite page cache |
| `PRAGMA journal_mode = PERSIST` | rollback 模式下持久 journal | 避免每个事务都删除/重建 journal 对象；代价是 journal 占高水位空间 |
| `PRAGMA locking_mode = EXCLUSIVE` | 单客户端时使用 | 连接期内只锁一次；“more than halve the time taken per transaction” |
| `PRAGMA journal_mode = WAL` | **只在 EXCLUSIVE 下可用** | 文档明确说 WAL 需要共享内存通信，只在独占锁模式下开放；比 PERSIST journal 再快逾 50%；量级约 150–250 txn/s |
| `PRAGMA temp_store = memory` | 必须（或挂本地/内存库） | Ceph VFS 不支持临时表 |
| 备份 | 用 SQLite backup API，不要直接拷 striper 文件 | 直接拷可能在事务中拿到不一致的 journal |

**性能量级**：小事务默认最多 30ms；`EXCLUSIVE` 约 15ms；`EXCLUSIVE + WAL` 约 2–5ms（接近一次 RADOS 写的下限）；整体比本地 SSD 慢 3–10 倍；读是同步的、没有 readahead。

**一致性与损坏边界**：

- 同一时刻只允许一个 SQLite 客户端连接；多客户端只能在 RADOS 锁保护下串行使用；不支持并发读。
- 客户端失联/被分区时，它持有的独占 RADOS 锁会过期；新的锁持有者会 **blocklist** 旧客户端（默认 true），否则旧客户端恢复后可能继续写坏数据；锁续约时间/间隔可调；锁过期后由 SQLite 回滚未完成事务。
- 文档专门有一节 “How to Corrupt Your Database”，核心风险就是“旧写者在不知道锁已丢的情况下继续写”。

I/O 要点：它证明了“直接让 SQLite 走远端存储”可行，但前提是：**单写者独占锁 + 租约/blocklist fencing + 一系列针对高 RTT 的 pragma**，而且性能上限受一次网络往返约束（2–5ms/事务）。对普通 NFS PVC，这套 VFS 并不存在，SQLite 自己也无法提供这些保证。

---

## 8. 其他工程参考：Kine、crab、liustack/sqlite

- **K3s 的 Kine（etcd-compatible，SQLite 后端）**：默认 DSN 为 `_journal_mode=WAL&_busy_timeout=30000&_synchronous=NORMAL&_txlock=immediate&_stmt_cache_size=20&cache=shared`；在压缩（compact）后做 `PRAGMA wal_checkpoint(FULL)`，启动做 `PRAGMA wal_checkpoint(TRUNCATE)`；为了与 Litestream 兼容提供开关关闭 WAL auto-checkpoint 与 compact checkpoint（`_kine_disable_wal_autocheckpoint`、`_kine_disable_compact_wal_checkpoint`、`_kine_disable_startup_vacuum`）。这说明生产里“WAL + NORMAL + immediate 事务 + 显式 checkpoint”已是常见组合，但 Kine 的默认设计仍然假设本地盘（或至少支持 POSIX 锁与共享内存的盘）。
- **crab**：每服务一个 SQLite，用 `max_page_count` 做容量上限、超限返回 `SQLITE_FULL`（见本仓库 FUSE 工作区文档）。
- **liustack/sqlite**：Go SQLite 驱动的组提交——多个 goroutine 的 autocommit 写合并到一个事务（最多 256 条），组失败时其他语句返回 `SQLITE_ABORT_ROLLBACK` 由调用方重试（见本仓库 FUSE 工作区文档）。

---

## 9. 手法横向对比

| 手法 | workerd(cluster) | celld | Rivet OpenOrange | Litestream | LiteFS | Turso replica | rqlite | dqlite | Ceph VFS |
|---|---|---|---|---|---|---|---|---|---|
| SQLite 热库位置 | 节点本地 | 节点本地 | 本地 SSD | 节点本地 | 节点本地 | 节点本地（读） | 节点本地 | 进程内存 | 直接 RADOS |
| 权威持久化 | bucket 页帧日志+快照 | peer 本地盘→bucket | 3 副本 volume log（S3 冷层） | S3/NFS 上 LTX+快照 | primary 本地→其他节点 | 远端主库 | Raft 日志+SqLite | Raft 日志（唯一） | RADOS 对象 + 独占锁 |
| 提交确认条件 | 上传+重读 leader.json | 单节点:上传；多节点:peer 落盘 | 2/3 副本 ack | 异步（不阻塞写） | primary 本地 | 远端主库成功 | quorum fsync | quorum fsync | RADOS 写完成 |
| 单写者/fencing | leader.json CAS + epoch | ownership epoch | expected_head_txid + claim | 本地独占 | Consul 租约 + checksum | 主库 | Raft term | Raft term | 独占锁 + blocklist |
| 批处理/组提交 | turn 内合并 + 组上传 | LTX 批 | staged commit | sync 间隔批 | 帧采集后 LTX | 帧同步 | bulk/事务批 | Raft 批量自然形成 | EXCLUSIVE 降锁次数 |
| 压缩/快照 | gzip + snapshot 合并 | LTX 压缩 | 分段 staged | L0-L3 + 24h snapshot | LTX + snapshot | 本地 DB | snapshot 会阻塞写 | checkpoint | journal PERSIST |
| 参数调优杠杆 | VFS options | — | dirty pages 上限/page cache 预算 | — | — | — | 批量/queued writes/memfs | — | 64K 页、大 cache、EXCLUSIVE、PERSIST/WAL |
| 对非本地 PVC 的启示 | 日志放 PVC，热库必须本地 | 用 peer 本地盘做落盘点 | 页级日志 + fencing 必不可少 | emptyDir+sidecar 到 NFS/S3 | 每节点全量本地副本 | 读本地、写远端 | 别双写，批处理 | 少写一份持久化 | 直接上远端要付 RTT 与条目级调优 |

---

## 10. 原型现状：OpenClaw 新版本的 SQLite 模式

（参考原型：OpenClaw 2026 年新版本，2.0 起把会话与运行时状态迁入 SQLite。）

**数据布局（来自 OpenClaw 文档 `reference/database-schemas`）：**

- 控制面状态在**一个共享 state 数据库**；每个 agent 一个**独立的 SQLite 数据库**；SQLite 是默认引擎（也支持 PostgreSQL 16+，客户端私有凭证始终放本地 SQLite）。
- Gateway 独占数据库；CLI/Doctor/cron/插件必须通过 Gateway 写或停机后独占持有；禁止外部 SQL 并发编辑。
- 迁移只向前；`openclaw doctor --fix` 离线迁移并先备份；启动只做 schema 检查，不做全库 integrity 扫描；`openclaw doctor --full-integrity-check` 才做全量。
- 有 SQLite 快照/恢复、会话迁移、free page 回收等运维路径（`openclaw doctor --session-sqlite`、快照 DB 用 `journal_mode=DELETE` + `query_only` 之类）。

**文件系统与 journal 策略（`src/infra/sqlite-wal-filesystem.ts`）：**

| 检测到的情况 | 策略 |
|---|---|
| 本地文件系统（ext4/xfs 等） | `wal` |
| Linux statfs magic 为 NFS / SMB / CIFS / SMB2 / 9p | `rollback`（回退 rollback journal，即 `DELETE`） |
| `mountinfo` 类型为 `nfs*`/`cifs*`/`smb*`、`virtiofs`/`9p*` | `rollback` |
| SSHFS（`fuse.sshfs` 等） | `unsupported`，拒绝打开数据库 |
| Windows UNC 路径 | `rollback` |
| Btrfs | 打开前对 DB 所在目录尝试 `chattr +C`（NOCOW） |

**打开路径（`src/infra/sqlite-wal.ts`）：**

- 若解析结果是 `rollback`：执行 `PRAGMA journal_mode = DELETE` 并校验；如果 SQLite 没切到 `delete`，直接报错拒绝：“is on a network-backed volume but SQLite kept journal_mode=…; refusing to continue with WAL on network storage.”
- 若结果是 `wal`：`PRAGMA journal_mode=WAL`（遇到 lock 错误按间隔重试）；设置 `journal_size_limit=64MiB`；配置 WAL 维护器——`synchronous=NORMAL`、按周期 `PASSIVE` checkpoint、关闭时 `TRUNCATE` checkpoint、`wal_autocheckpoint` 默认值或由 worker 接管；如果检测到 `-wal/-shm` 旁文件与主库不一致有 tripwire 检查。
- 性能 pragma：按内存大小 `cache_size=-16384`（16MiB）或 `-65536`（64MiB KiB）；`mmap_size` 256MiB/2GiB **仅在本地 POSIX + WAL** 时设置；`auto_vacuum=INCREMENTAL`；macOS 额外设 `checkpoint_fullfsync=1`。
- 其他：`busy_timeout` 由 `OPENCLAW_SQLITE_BUSY_TIMEOUT_MS` 等环境变量控制；快照库用 `journal_mode=DELETE`。

**这条现状意味着什么：**

1. 在 NFS 端点上，OpenClaw 会走 **rollback（DELETE）路径**，没有 WAL 的追加写与低 fsync 优势；每次事务要建/删 journal，网络盘上代价更高。
2. 它已经具备“单 Gateway 写者 + 自动 journal 策略 + 退避重试 + checkpoint 维护器”的正确性骨架；要优化的是 I/O 形态与参数，而不是正确性模型。
3. 它还**没有**“本地热库 + 复制/快照到 NFS”这一层（Litestream/LTX 式）,也没有页帧日志式远端提交。这正是后续可验证的两个大方向。
4. OpenClaw issue #177287 提议增加 `OPENCLAW_SQLITE_JOURNAL_MODE`（`wal`/`delete`）覆盖自动策略，方便运维在测试/特殊挂载下强制策略；可作为后续实验的开关设计参考（当前 main 上未见该实现）。

---

## 11. 后续验证计划：用 NFS 端点验证各优化方向

> 原型的待优化项目是 **OpenClaw 新版本的 SQLite 模式**（共享 state 库 + 每 agent 库），在真实 NFS PVC 上跑；每个方向都要有可复现脚本与可量化指标，通过才进入下一阶段。

### 11.1 测试环境与基线

- **存储端点**：一个真实 NFS 导出（建议 NFSv4.1/4.2，模拟集群实际挂载参数：`hard`、合理的 `timeo/retrans`；另测 `actimeo=0`/`noac` 的影响）；对照组为节点本地 NVMe（ext4/xfs）与（若有）一块 RWO 网络块设备（Ceph RBD/Longhorn）。
- **部署形状**：单 Pod 单 Gateway（单写者）；用 OpenClaw 的 `doctor` 准备干净的 state 库 + 若干 agent 库；写负载用真实行为回放（会话/转录写入、消息追加、小事务为主）加人工微基准（固定 schema 的单行 insert/update/事务批）。
- **基线项**：
  - B0：NFS 上 OpenClaw 默认策略（应观察到 `journal_mode=delete`）的 commit p50/p95/p99、TPS、每事务 NFS RPC 次数与字节数、CPU。
  - B1：本地 NVMe 上同负载同配置（`wal` + `synchronous=NORMAL`）作上限参照。
  - B2：NFS 上只读/读多写少负载（确认读路径与 page cache 影响）。
- **采集手段**：`nfsiostat`/`nfsstat`/`mountstats`/`/proc/net/rpc/nfs`（RPC 次数、延迟）；`bpftrace` 或 `strace -c`（fsync/`open`/`unlink`/`rename` 次数）；SQLite `PRAGMA` 查询实际生效值；应用侧计时；`PRAGMA integrity_check` 与 `openclaw doctor` 检查结果；故障注入后的恢复时间。
- **每个用例都要记录**：写入放大（NFS 收到字节 / 应用写入字节）、fsync 次数/事务、commit 延迟分布、WAL/journal 峰值大小、checkpoint 暂停时间、错误/重试计数。

### 11.2 待验证方向（按假设编号；每个都是“改一个变量 + 对照基线 + 崩溃注入”）

| 编号 | 方向 | 具体做法（尽量不改 OpenClaw 主代码，先用开关/临时补丁/外部包装） | 观察指标 | 通过标准（建议） |
|---|---|---|---|---|
| H1 | NFS 基线 & 策略确认 | 在 NFS 上启动 OpenClaw，确认 `journal_mode=delete`；记录 B0；检查是否出现过 WAL/`-shm` 残留或 `openclaw doctor` 告警 | 延迟/TPS、RPC 次数、完整性 | 基线可重复；`integrity_check` 通过；确认不会误开 WAL |
| H2 | NFS 上强制 WAL 的风险-收益边界（**仅单客户端实验**） | 用临时补丁/环境变量（参考 issue #177287 的 `OPENCLAW_SQLITE_JOURNAL_MODE` 设计）在单 Pod、单挂载、无其他写者下强制 WAL；禁止多 Pod/多节点同时打开 | 与 H1 对比延迟/吞吐；`-shm` 是否能正常 mmap；kill -9、断电模拟后恢复 | 只在单客户端场景可量化收益；任何多客户端/重连场景出现锁错误或损坏即判定“不可用于生产” |
| H3 | `synchronous` 档位 | 在 rollback 和 WAL 两种模式下比较 `NORMAL`/`FULL`（及 `OFF` + 周期 FULL fsync 的 rqlite 式玩法） | 每次 commit 的 fsync 次数与延迟；掉电/崩溃注入后的可恢复性 | 明确记录耐久性-性能曲线；若 `NORMAL` 下崩溃丢最近事务可接受则选定 |
| H4 | 事务批处理 / 组提交 | 应用侧把多条写入合进一个事务（例如消息批量落库）；对照逐条提交；进一步测试“应用层队列 + 组提交”（workerd turn 合并 / liustack group commit 思路） | TPS、p99、每次 commit RPC 数、冲突重试次数 | TPS 显著提升（参考 rqlite 文档的量级）；不引入业务可见回滚 |
| H5 | checkpoint / journal 策略 | 测 `journal_mode=PERSIST`（rollback 下避免删/建 journal）；调 `wal_autocheckpoint`、`journal_size_limit`；用 OpenClaw 已有的周期 `PASSIVE` checkpoint / 关闭时 `TRUNCATE`，对比换到低频/大批次；测 WAL 增长与 checkpoint 抖动 | journal 创建/删除次数、checkpoint 时长与阻塞写时长、WAL 峰值大小、恢复时间 | checkpoint 不落在热路径；journal 对象不复用导致 RPC 放大消失；恢复时间在可接受范围 |
| H6 | `locking_mode=EXCLUSIVE` | 单进程单连接独占场景，打开 EXCLUSIVE（注意 OpenClaw 是多连接/worker 线程，需要评估能否收敛为单连接或分区库） | 每事务锁 RPC 次数、延迟（对比 Ceph 文档的“>50% 提升”是否在 NFS 上复现） | 无并发连接冲突；延迟明显下降；若必须多连接则记录为“不适用” |
| H7 | `page_size` 调整 | 新建测试库用 16K/64K 页（`VACUUM` 不能改 WAL 库页大小；需在 rollback 模式新建后迁移）；对比 4K | 读写放大、RPC 次数、小事务延迟、库大小 | 64K 在高 RTT 下减少 I/O 次数；同时记录写放大和对现有 4K 库的迁移成本 |
| H8 | `cache_size` / `mmap_size` / `temp_store` | 增大 per-connection 缓存；测试 rollback 模式下 `mmap_size>0` 对 NFS 的影响（注意跨主机 mmap 一致性不保证）；`temp_store=MEMORY` 清理临时文件 I/O | 读延迟、page cache 命中、内存占用、是否触发重试/卡顿 | 读多场景收益可量化；NFS 上的 mmap 若出现不一致/tripwire 误报则禁用 |
| H9 | `busy_timeout`、事务模式与并发写者 | 打开 `_txlock=immediate` 类语义（提前拿写锁）、调整 `busy_timeout`；测单写者 vs 竞争写者的 busy 错误率 | busy 错误、重试、尾延迟 | 写冲突可预期、无长尾阻塞；多写者场景要么串行化要么禁止 |
| H10 | 本地热库 + 快照/LTX 复制到 NFS | 把 OpenClaw 的 DB 目录移到 emptyDir/本地 PV；用 Litestream sidecar（LTX 写到 NFS 子目录）或定时快照（`VACUUM INTO`/SQLite backup API→临时文件+fsync+rename→NFS）同步出来；测日常写入、恢复演练 | 写吞吐/延迟（应接近 B1）、复制滞后（RPO）、NFS 写入字节/天、恢复耗时与数据完整性、Pod 重建后恢复 | 本地写性能回到本地盘量级；RPO 明确可接受；多次 kill -9/节点重建演练恢复通过 |
| H11 | 页帧日志式远端提交（workerd/LTX 风格）是否值得自研 | 先做小原型：VFS/包装器把每个 commit 的脏页帧攒批 gzip 写 NFS（临时文件 + fsync + rename），按周期合成 snapshot；恢复时 snapshot+日志重放；对照 H10 的 Litestream 现成方案 | 批量上传延迟、日志/快照大小、恢复时间、实现复杂度 | 只有 H10 不满足（如需要跨节点接管/亚秒级 RPO/多写者）才推进；否则直接采用 Litestream/LTX 现成实现 |
| H12 | OpenClaw 自身运维路径在 NFS 上的表现 | `openclaw doctor --session-sqlite`、快照备份/恢复、free-page 回收、迁移（`doctor --fix`）；观察 NFS 上 rename/fsync 是否可靠、快照 DB 是否是单文件无 `-wal/-shm` | 备份/恢复正确性、耗时、失败重试 | 备份可恢复且校验通过；迁移在 NFS 上可重入 |
| H13 | 多 Pod / 共享挂载的失败模式与防护 | 故意用两个 Pod（不同节点）挂同一 NFS 目录并写；验证 OpenClaw 是否拒绝/是否损坏；再测 SSHFS 拒绝路径；检查滚动更新 `Recreate` 约束 | 是否出现锁协议错误/损坏；检测时延 | 明确“禁止多写者”的部署约束；能自动检测并拒绝 |
| H14 | NFS 挂载参数影响 | 对比 `actimeo=0`/`noac`、`nfsvers=4.1` vs `4.2`、`hard`、`rsize/wsize`、`nolock` 等（注意 `nolock` 等于放弃锁语义） | RPC 延迟、锁正确性、缓存一致性、吞吐 | 找到满足正确性的最低成本组合；`nolock` 直接判否 |

### 11.3 实验顺序与退出条件

1. **先跑 H1、H13、H14**：把基线、失败边界与挂载参数钉死；如果 NFS 上锁/缓存行为不可接受，后续只做“本地库 + 复制”路线（H10/H12），不做直接写 NFS 的尝试。
2. **再跑 H4、H5、H2、H3、H6**：这几个最可能在 OpenClaw 现有代码上以低成本拿到收益（批处理、checkpoint、PERSIST journal、EXCLUSIVE、synchronous 档位）。
3. **然后跑 H7、H8、H9**：参数级微调，注意迁移成本与内存预算。
4. **最后跑 H10、H12，视结果决定 H11**：H10 通过则作为推荐生产形态；只有需要更强 HA/RPO 才考虑自研页日志。

**统一退出/回滚规则**：

- 任何用例只要在崩溃注入或并发访问后 `PRAGMA integrity_check` 不通过，或出现 SQLite 锁协议错误/损坏，立即判定该方向不可用于 NFS 生产路径。
- 所有强制 WAL/改页大小的实验只在临时副本与单客户端环境做，不碰生产目录，不使用 `nolock`。
- 每个方向实验前后各留一份快照（`VACUUM INTO` 或 SQLite backup），保证可回滚。

---

## 12. 给 workd/自研服务在非本地 PVC 上的落地建议

### 12.1 决策树

```
PVC 是 RWX（NFS/CephFS/Longhorn RWX/9p/virtiofs）？
├─ 是 → 禁止把 live SQLite 放在 PVC 上
│      ├─ 节点上有本地盘（emptyDir/NVMe/local PV）？
│      │   ├─ 是 → SQLite 放本地盘；Litestream/自研 LTX 批上传到 PVC/S3；或按阶段快照 VACUUM INTO→PVC
│      │   └─ 否 → 选 client/server DB，或只把 PVC 当快照仓库，进程内存/重建
│      └─ 需要多节点 HA → 共识复制（rqlite/dqlite）或 actor 日志式（workerd cluster 类）
└─ 否 → RWO 网络块设备（Ceph RBD/Longhorn/iSCSI/云盘）
       ├─ 单写者 → 可直接跑 SQLite，按 12.3 调参 + 压测 fsync p99
       └─ 多节点/高密度 → 本地 NVMe 热库 + 页日志复制（Rivet/ workerd / celld 风格）
```

### 12.2 推荐参数模板（按场景）

**A. 直接跑在 RWO 块设备上（单进程单写者）；或本地盘热库**

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;          -- WAL 下防损坏但不保证掉电不丢最近提交
PRAGMA busy_timeout = 30000;
PRAGMA journal_size_limit = 67108864; -- 64 MiB，控制 WAL 回缩后的体积
PRAGMA wal_autocheckpoint = 1000;     -- 或关闭后用维护器按周期 PASSIVE checkpoint
PRAGMA cache_size = -65536;           -- 64 MiB（按进程内存预算分配，不是每连接都 64MiB）
PRAGMA temp_store = MEMORY;
PRAGMA foreign_keys = ON;
-- 仅单连接独占时：
PRAGMA locking_mode = EXCLUSIVE;
-- 新库可考虑 page_size=16384/65536（先测写放大）
-- 本地 POSIX 才考虑 mmap_size；网络文件系统上不要开
```

**B. 不得已直接在 rollback-only 网络文件系统上（仅单写者、且接受性能损失）**

```sql
PRAGMA journal_mode = DELETE;    -- 或 PERSIST（需测 journal 高水位空间）
PRAGMA synchronous = NORMAL;
PRAGMA locking_mode = EXCLUSIVE; -- 单连接；减少每事务锁往返
PRAGMA temp_store = MEMORY;
PRAGMA cache_size = -65536;
PRAGMA busy_timeout = 30000;
```

并把“批处理 + 不频繁 checkpoint + 不跑 VACUUM”作为业务约束；任何多写者/多挂载都不允许。

**C. 本地盘热库 + 异步复制（推荐的非本地持久化形态）**

- DB 与 WAL 放 emptyDir/local PV（节点本地 NVMe）；
- 用 Litestream sidecar（LTX → NFS 目录或 S3）或应用层在阶段边界 `VACUUM INTO`/`sqlite3_backup` 到临时文件 → `fsync` → 原子 `rename` → manifest（带校验和）→ 才暴露为可恢复点；
- 恢复时只认 manifest 指向的已 fsync 快照 + 连续 TXID 日志；缺号/校验失败拒绝恢复（参照 Litestream 逻辑）；
- 对多节点切换：lease + epoch/fencing（K8s Lease/etcd 或 bucket 条件写），确保旧节点不能再写新 epoch 的路径。

### 12.3 反模式清单

- 把 WAL 模式或 `-shm` 放到 NFS/CephFS/多节点共享 PVC（SQLite 官方明确不支持；真实事故见 Garage S3 元数据库 NFS 损坏事件）。
- 在 RWX PVC 上跑多个 Pod 共写一个 SQLite 文件；或依赖 `ReadWriteOnce` 但用 `RollingUpdate` 让新旧 Pod 同时挂同一卷。
- 每条语句 autocommit（每次一个 fsync/RTT）；在 NFS 上每次事务重建/删除 journal 文件。
- 在热路径上跑 `VACUUM`、大事务或频繁 checkpoint 造成长尾阻塞。
- 在 NFS 上开 `mmap_size` 依赖页缓存一致性。
- 把大 BLOB 放进 SQLite（尤其网络盘上；工作区文件应走 chunk/pack/S3）。
- 把对象存储（S3/MinIO）当 POSIX 文件系统给 SQLite 用（历史事故：OpenClaw 已把 `.openclaw/matrix/**` 从 MinIO 同步中排除，原因即“对象存储无 POSIX 文件锁”）。

---

## 13. 参考来源

- SQLite: [SQLite Over a Network, Caveats and Considerations](https://www.sqlite.org/useovernet.html)、[Write-Ahead Logging](https://www.sqlite.org/wal.html)、[PRAGMA statements](https://www.sqlite.org/pragma.html#pragma_synchronous)、[How To Corrupt An SQLite Database File](https://www.sqlite.org/howtocorrupt.html)
- workerd: changelog [Self-host Workers and Durable Objects with workerd clustering (2026-12-03)](https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects/)；仓库 [cloudflare/workerd](https://github.com/cloudflare/workerd) 中 `site/docs-site/content/docs/{cluster,guarantees,kubernetes}.md`、`src/workerd/server/cluster/{leader,log,bucket,keeper,logic/cache}.rs`、`src/workerd/io/actor-sqlite.h`、`src/workerd/util/sqlite.c++`、`src/rust/sqlite-rs/vfs.rs`
- celld: [denoland/celld](https://github.com/denoland/celld)；[Self-Hosting Cloudflare Durable Objects With celld](https://blog.openreplay.com/self-host-cloudflare-durable-objects-celld/)
- Rivet: [rivet-dev/open-orange](https://github.com/rivet-dev/open-orange)、[rivet-dev/rivet](https://github.com/rivet-dev/rivet)；本仓库 [Rivet OpenOrange 存储一致性拆解](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)
- Litestream: [How it works](https://litestream.io/how-it-works/)；K8s emptyDir+sidecar 案例：[scrap ADR 0046](https://gilesknap.github.io/scrap/1.10.0/explanations/decisions/0046-database-on-an-emptydir-replicated-with-litestream.html)
- LiteFS: [How LiteFS Works](https://docs.fly.io/litefs/how-it-works)
- Turso/libSQL: [Embedded Replicas](https://docs.turso.tech/features/embedded-replicas/introduction)
- rqlite: [Design](https://rqlite.io/docs/design/)、[Performance](https://rqlite.io/docs/guides/performance/)
- dqlite: [Replication](https://canonical.com/dqlite/docs/explanation/replication)
- Ceph: [Ceph SQLite VFS (libcephsqlite)](https://docs.ceph.com/en/reef/rados/api/libcephsqlite/)
- Kine: [k3s-io/kine](https://github.com/k3s-io/kine) `pkg/drivers/sqlite/sqlite.go`
- NFS 事故复盘: [SQLite over NFS: Why WAL Corrupted My Garage S3 Metadata](https://woitzik.dev/blog/nfs-vs-local-path-sqlite-trap/)
- OpenClaw: [Database schemas](https://docs.openclaw.ai/reference/database-schemas)、[issue #177287](https://github.com/openclaw/openclaw/issues/177287)、源码 `src/infra/sqlite-wal-filesystem.ts` 与 `src/infra/sqlite-wal.ts`（main 分支，2026-12-21 查阅）
