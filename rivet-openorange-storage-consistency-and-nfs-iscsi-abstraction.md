# Rivet OpenOrange 存储一致性拆解：SQLite 页协议、S3 冷层与 NFS/iSCSI 抽象

> 文档版本: v1.0
> 日期: 2026-12-10
> 状态: 调研稿 + 设计建议
> 范围: 拆解 Rivet OpenOrange 如何用 SQLite 承载 Durable Object 状态、如何把页提交落到 3 副本日志并异步下沉 S3，以及把同一套不变量抽象到 NFS PVC / iSCSI 共享块设备的方案
> 证据: 阅读 `rivet-dev/rivet`、`rivet-dev/open-orange` 源码与官方文档；代码路径基于 2026-12-10 的 `main` 分支；未做性能实测
> 关联: [rivet-dev/open-orange](https://github.com/rivet-dev/open-orange)、[rivet-dev/rivet](https://github.com/rivet-dev/rivet)、[Rivet 3.0 / WarpDrive](https://rivet.dev/changelog/2026-10-26-introducing-rivet-3-0-preview/)、[OpenOrange 架构](https://openorange.dev/docs/architecture/)、[高密度 Agent 沙箱工作区 FUSE 存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)

---

## 0. 结论

1. **OpenOrange 的执行层是 Node.js**。每个 Cloudflare Durable Object 映射成一个 Rivet Actor；Actor 的 SQLite 数据库就是 DO 的 storage。SQL API 和 KV API 都映射到同一个 SQLite，保证两个视图看到同一个有序状态。
2. **一致性不靠 S3，靠存储引擎的四条不变量**：单写者 lease/epoch、单调 `head_txid` 版本栅栏、3 副本 volume log 的多数派提交、`cold` 位置只作为日志前缀。S3 只是后台冷层，不在写路径上。
3. **大文件写默认不直接穿透 S3**。SQLite 的页/事务先进入 volume log 和 SSD；大事务走分段 staged commit，仍然先落日志。真正直接写 S3 的是 R2/S3 binding，或显式把不可变大对象上传后再发布 manifest 的路径。
4. **NFS PVC / iSCSI 共享块设备可以抽象**，但抽象点在 `lease + log + checkpoint/manifest + versioned cache`，不在“目录”或“块设备”本身。iSCSI 只提供块语义；要当权威存储，必须再加 SCSI-3 PR 或 lease + 节点隔离。
5. **对单节点高密度 Agent 沙箱，推荐“每节点 iSCSI LUN + 本地文件系统 + 单写者 lease + 阶段 checkpoint”**。短任务直接重建比跨节点迁移更划算；需要亚秒级 live migration 时，单块 iSCSI LUN 不够，需要 3 副本日志或带 PR 的共享块设备。

---

## 1. 真实分层：SQLite 是 Actor 的库，页 I/O 走 volume

先对齐术语。OpenOrange 里 Worker 代码跑在 Node.js；每个 Durable Object 是一个 Rivet Actor；Actor 的 SQLite 就是 DO 的 storage。真正“SQLite 作为运行时存储对象”发生在 Rivet Actor 的 volume 上：SQLite 数据库文件是 volume 里的 `/actor/sqlite/main.db`，SQLite 的 4 KiB 页读写通过自定义 VFS 落到 Rivet 的 depot 文件系统。

```
Worker JS (Node.js)
  └─ Durable Object API
       └─ Rivet Actor（单写者）
            └─ SQLite（/actor/sqlite/main.db）
                 └─ 自定义 VFS（4 KiB 页）
                      └─ page protocol（expected_head_txid、staged commit）
                           └─ depot filesystem volume
                                ├─ volume log（3 副本，多数派 ack）
                                └─ cold store（SlateDB on S3）
```

这里有一个容易混淆的点：SQLite 没有把文件内容存进表里；数据库文件本身在 volume 里，页级 I/O 被重定向到 depot。文件系统、SQLite 页、日志是三层不同的东西。

对应代码：

- `engine/packages/sqlite-embedded-filesystem/src/page_protocol/`：页协议、staged commit、head fence
- `engine/packages/sqlite-embedded/src/vfs/transport.rs`：客户端 VFS、页缓存、提交状态
- `engine/packages/depot-volume/src/volume_client_machine/`：单写者、claim、quorum
- `engine/packages/depot-worker/src/tablet_maintainer_machine/executor/cold_store.rs`：SlateDB 冷层
- `docs-internal/specs/open-orange.md`：OpenOrange 的 storage and scheduling model

---

## 2. 写路径：一次 SQLite 提交如何变 durable

### 2.1 提交流程

1. SQLite pager 把脏页交给 VFS。
2. VFS 带上 `expected_head_txid` 发起提交。服务端 `check_write_head()` 用它和当前 inode 的 `change_seq` 比较；不一致直接返回 `HeadFenceMismatch`。
3. 大事务走 staged commit：
   - `CommitStageBegin` 开一个 epoch 绑定的 FS 事务；
   - `CommitStageSegment` 按 shard 分段写入，每段算 SHA-256；重试同一段必须 digest 相同；
   - `CommitFinalize` 一次性让所有段可见。
4. 提交写入 volume log。一个 loaded volume 有 3 个 log 副本；shard 返回前先把接受状态落盘，客户端拿到多数派（3 个中的 2 个）确认后 ack。
5. 提交成功返回新的 `head_txid`（inode 的 `change_seq`），VFS 更新本地 head。

### 2.2 为什么大事务不是直接写 S3

staged commit 的目的是把一个大提交拆成多个可重试、可校验的段，降低单次请求的内存和超时压力；它仍然写入 volume log 和 SSD，不会绕过日志直接写 S3。

SQLite 事务有明确上限：超过 `MAX_COMMIT_DIRTY_PAGES * PAGE` 或 depot 的 `max_transaction_bytes` 会返回 `SqliteTransactionTooLargeError`，而不是自动下沉 S3。真正的 S3 下沉是后台 maintainer 把 memtable 刷成 SlateDB SST，和前台事务不在一个路径上。

直接写 S3 的情况是另一条路径：Worker 使用 R2/S3 binding 写对象时，请求直接到 S3 兼容存储；这不经过 Actor 的 SQLite volume。

---

## 3. 冷层与恢复：cold 是日志前缀，checkpoint 是 cut

### 3.1 cold store

后台由 maintainer 把 memtable 刷成 SlateDB 的 SST 上传到 S3（代码里 `ColdStore` 直接打开 `slatedb::Db`）。关键不变量：

- volume log 保留 `cold` 之后的所有 entry；
- `cold` 只推进到“已经被日志证明提交”的位置；
- 新副本 catch-up 时，从 in-memory 成员持有的 `cold` 位置开始复制后缀，不要求 `cold` 先更新；日志保证 `cold` 以上不丢。

恢复模型：

```
最新状态 = cold 位置的持久镜像（S3/SlateDB）
         + (cold, head] 的 volume log 重放
```

`cold` 永远不会超过日志的持久前缀，因此不会出现“S3 比日志新”或“S3 有日志没有的数据”的裂缝。

### 3.2 checkpoint 不是全量拷贝

checkpoint 记录的是一个 **cut**：`VolumeLogPosition`（`volume_seq + client_epoch`）。数据仍由 cold store + log 提供；fork/restore 时按这个 cut 做 copy-on-write/materialize。它不会把整个库再复制一份到 S3。

### 3.3 TailUnproven

如果成员的 tail 还没有被证明提交，checkpoint 请求会被拒绝（`CheckpointError::TailUnproven`）。调用方必须先让 holder 再写一次，或者走 recovery 证明 tail 后再重试。这保证 checkpoint 不会钉住一个可能消失的未提交尾部。

对应 `depot-worker/src/tablet_maintainer_machine/state/checkpoints.rs`。

### 3.4 跨节点恢复

新节点打开 volume 时，open 会 fence 掉旧 owner；它读 inode head，预取 cold 快照里的页，然后从 head 继续。旧节点的 lease/epoch 已经失效，不会和新节点同时写。

---

## 4. 缓存一致性：缓存只存权威页，并用 head 校验

VFS 的页缓存有一条明确规则（`sqlite-embedded/src/vfs/transport.rs` 注释）：

> each buffered page is a copy depot already holds: fetched from it, or written by a commit it acknowledged.

也就是说：

- 缓存页只来自 depot 读取，或来自已经 ack 的提交；
- 每次读/写都带 `expected_head_txid`，服务端校验当前 head；
- head 变化时，`Database::refresh()` 会丢弃 scan windows 和 prefetch 状态；
- 提交回包丢失时不会“猜”，而是标记为 indeterminate，后续失败关闭，避免用旧状态继续写。

跨节点恢复时，新节点本来就没有旧缓存；它打开 volume、读 head、预取 cold 快照，然后从 head 继续。旧节点的缓存因为 lease/epoch 已经失效，不会和新节点同时写。

OpenOrange 的 facet 克隆还用了另一种一致性技巧：它在一次同步 JS 调用里读完整个逻辑数据库（schema + 所有表的行），因为 Node.js 单线程在一个 turn 内不会插入其他写，所以得到一致的逻辑快照。这是行级快照，不是页级快照，适合克隆，不适合替代存储引擎。

---

## 5. 大文件写的四条路径

| 路径 | 是否直接到 S3 | 一致性要点 |
|---|---|---|
| SQLite 页/事务 | 否 | 先写 3 副本 volume log，2/3 ack；S3 后台冷层 |
| 工作区文件（FUSE/自定义数据面） | 通常否 | 本地 journal/pack 先落盘，后台复制；manifest 是提交点 |
| R2/S3 binding | 是 | 对象存储自身的一致性；多对象提交需要额外 manifest |
| 显式 artifact 上传 | 是 | 先完成对象/多段上传并校验，再发布 manifest；manifest 不能指向未完成对象 |

如果确实要让大文件“直接穿透”到 S3，安全顺序是：

1. 先写对象（或完成 multipart upload），拿到 ETag/checksum；
2. 确认对象已持久化；
3. 再原子发布 manifest（S3 条件写，或 NFS 临时文件 + `rename`）；
4. 缓存只在 manifest 发布后读取；
5. 孤儿对象由 lifecycle/GC 清理。

这个模式适合不可变的大 artifact；它不适合 SQLite 的随机页写，因为多文件/多对象无法作为一个原子事务提交。

---

## 6. NFS / iSCSI 抽象

### 6.1 iSCSI 的语义边界

iSCSI 只提供块设备：块读写、多路径、ALUA、LUN masking、可从一个节点重挂到另一个节点、SAN 侧快照。

它不提供：文件锁、原子 rename、缓存一致性、复制、fencing。这些要靠文件系统、lease 服务或 SCSI PR。

一个关键禁忌：**同一个 ext4/xfs LUN 不能同时挂到两个节点**。ext4/xfs 不是集群文件系统，双挂会直接损坏。多节点共享只有三条路：

| 方式 | 文件系统 | 写者 | 适用 |
|---|---|---|---|
| 单挂 + 单写 | ext4/xfs | 1 个节点 | 单节点高密度，节点故障时重挂 |
| 多挂 + 集群 FS | GFS2/OCFS2 | 多节点（分布式锁） | 共享 artifact / segment，不适合 live SQLite |
| 多挂 + SCSI PR | ext4/xfs 或 raw | 1 个节点（PR 抢占） | 快速 failover |

### 6.2 抽象接口

把后端抽象成“带 fencing 的块卷”，上层协议不关心是 iSCSI、本地盘还是云盘：

```
BlockVolume
  attach(volume, node, fence_token) -> device
  detach(volume, node)
  snapshot(volume) -> snapshot_id
  resize(volume, bytes)

Fence
  acquire(volume, node, ttl) -> epoch
  renew(volume, epoch)
  release(volume, epoch)
  # 实现可以是 SCSI PR、K8s Lease + 节点终止、或 SAN 的 LUN masking

LogStore
  append(volume, epoch, records) -> lsn
  read(volume, from_lsn, to_lsn)
  truncate(volume, through_lsn)

SnapshotStore
  put(volume, lsn, bytes)
  get(volume, lsn)

ManifestStore
  read(volume) -> {epoch, base_lsn, log_start, head_lsn}
  cas(volume, expected, next)
```

关键规则：

1. `attach` 必须和 `Fence.acquire` 绑定；没有 fence 的 attach 不允许写。
2. 每次写带 `epoch`；存储侧或上层拒绝旧 epoch。
3. 提交顺序永远是“先写 segment 文件并 fsync，再原子切换 manifest”；manifest 的 rename 是提交点。
4. 恢复只认 manifest 里的 `base_lsn + log_start + head_lsn`；尾部不确定时截断到最后一条校验通过的 record。
5. 缓存按 `(volume, version, page)` 标记；epoch 变化直接失效。

### 6.3 提交、checkpoint、恢复

提交：

1. `lease = acquire(volume, ttl)`，拿到 epoch。
2. 读 manifest，打开 `base_lsn` 的快照，重放 log 到 `head_lsn`。
3. 每个事务把脏页写成一个 log record：`{lsn, prev_lsn, crc, payload}`；写到新的 segment 文件，`fsync` 文件和目录，然后 ack。
4. 后台 checkpoint：暂停写入，`snapshot(head_lsn)` 写临时文件，`fsync`，原子 rename 成 `snap-<lsn>.db`；然后 `manifest.cas({base_lsn: head_lsn, log_start: head_lsn + 1})`；最后才 truncate 旧 log。

恢复：

1. 读 manifest（NFS 上用 `noac`/`actimeo=0`，或从 lease 服务读）。
2. 用更大的 epoch 抢 lease，旧 writer 被 fence。
3. 打开 `base_lsn` 快照。
4. 从 `log_start` 读到 `head_lsn`，逐条校验 `prev_lsn` 和 CRC，幂等重放。
5. 如果尾部不确定（writer 在 ack 前死了），只恢复到最后一个完整、校验通过的 record；不要把 checkpoint 推到不确定的尾部。
6. 打开 SQLite，必要时跑 `PRAGMA integrity_check`。

### 6.4 fencing 的三条实现路径

1. **SCSI-3 persistent reservation**：新 owner 用 `mpathpersist --register --exclusive` 注册自己的 key，旧 owner 的写被设备拒绝；抢占用 preempt。需要 SAN、multipathd、内核都支持 PR；很多云盘/虚拟 iSCSI 目标不支持。
2. **Lease + 节点隔离**：K8s Lease/etcd 持有 `(volume, node, epoch)`；节点故障时先终止旧 pod/节点或做网络隔离，再 iSCSI logout、重挂。lease 本身不能阻止一个被分区但仍在运行的节点继续写，所以必须配合节点 fence。
3. **集群文件系统锁**：GFS2/OCFS2 提供分布式锁和一致的 rename；适合共享目录，但 live SQLite 仍不推荐放上去。

### 6.5 高密度单节点的实现建议

- **每节点一块（或一组）LUN**，不要一个 sandbox 一个 LUN。几千个 LUN 的会话数、设备数、管理开销都不现实。
- **目录分片**：用 `hash(sandbox_id)` 做两级目录，避免单目录过大和 `fsck` 过慢。
- **fsync 是瓶颈**：高密度下每个 SQLite 提交一次 `fsync`，LUN 的队列深度会变成尾延迟瓶颈。做法：应用层 group commit、WAL + `synchronous=NORMAL`（接受小 RPO）、或者热库放本地 NVMe、checkpoint 写 iSCSI。
- **页缓存要有全局预算**：几千个连接各自 `cache_size` 会吃光内存；参考 Rivet 的进程级 page cache 预算，或给每个连接设很小的 cache。
- **故障域是节点 + LUN**：iSCSI 本身不复制；如果 SAN 没有 RAID/双活，一个 LUN 就是一个故障域。需要跨节点可用性时，要么 SAN 侧复制，要么在上层做日志复制。

### 6.6 失败矩阵

| 故障 | 有 log + checkpoint | 只有 NFS/iSCSI 上的 SQLite |
|---|---|---|
| 进程崩溃 | 重放 log，已 ack 不丢 | SQLite 恢复，可能需要 `integrity_check` |
| 节点宕机 | 新节点读 manifest + log，重挂 LUN | 等 lease 过期、LUN 重挂，RTO 更高 |
| NFS/SAN 抖动 | 写失败/重试；读缓存需版本校验 | I/O 错误，可能损坏 |
| 脑裂 | lease epoch 拒绝旧写；PR 做块级 fence | NFS 锁可能失效，双写风险 |
| 误删/回滚 | checkpoint + 旧 log 可恢复 | 依赖存储快照/备份 |

---

## 7. 对 OpenSandbox 的建议

1. **单节点高密度主路径**：每节点一块 iSCSI LUN + ext4/xfs，sandbox 的 SQLite 放本地目录；控制面用 K8s Lease/etcd 管 `(sandbox, node, epoch)`；节点故障时重挂 LUN、恢复 checkpoint。不要多挂同一个 ext4。
2. **短任务优先重建**：pooled、短 TTL 的场景，直接重建 sandbox 通常比跨节点迁移更快；只把 artifact 写共享存储，不持久化 live SQLite。
3. **跨阶段恢复**：阶段边界做 checkpoint（`VACUUM INTO` 或 `sqlite3_backup`），写 manifest 并原子 rename；下一阶段读 manifest 恢复。串行阶段不需要复杂并发控制；并行/重试阶段用 epoch + manifest CAS。
4. **需要共享 artifact**：用一块（或一组）iSCSI LUN + GFS2/OCFS2，放不可变 segment/snapshot 和 manifest；live SQLite 仍留本地。
5. **需要快速 failover**：确认 SAN 支持 SCSI-3 PR；用 PR 做块级 fencing，否则只能靠“lease 过期 + 终止旧节点 + iSCSI logout”，RTO 会更高。
6. **需要强于单 LUN 的持久性**：iSCSI 本身不复制；要么 SAN 侧做 RAID/复制，要么在上层做 3 副本日志（Rivet 的做法）。单块 iSCSI LUN 不能同时给你低延迟、跨节点和强一致。

FUSE 工作区、pack 提交、冷热预取的细节见 [高密度 Agent 沙箱工作区 FUSE 存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)；本文补齐其第 2.2 节 open-orange 的机制细节，以及 iSCSI 共享块设备的抽象。

---

## 8. 证据与代码路径

- Rivet 3.0 / WarpDrive 官方说明：<https://rivet.dev/changelog/2026-10-26-introducing-rivet-3-0-preview/>
- OpenOrange 架构：<https://openorange.dev/docs/architecture/>
- Rivet 架构文档（3AZ + S3 分层的官方描述）：`docs/general/content/architecture.mdx`
- SQLite 页协议与 staged commit：`engine/packages/sqlite-embedded-filesystem/src/page_protocol/{stage,database,mod}.rs`
- VFS 缓存与 head fence：`engine/packages/sqlite-embedded/src/vfs/transport.rs`
- volume 多数派提交：`engine/packages/depot-volume/src/volume_client_machine/`
- cold store / SlateDB：`engine/packages/depot-worker/src/tablet_maintainer_machine/executor/cold_store.rs`
- checkpoint cut 与 `TailUnproven`：`engine/packages/depot-worker/src/tablet_maintainer_machine/state/checkpoints.rs`
- OpenOrange storage model：`docs-internal/specs/open-orange.md`
- SQLite over network 的官方警告：<https://www.sqlite.org/useovernet.html>

---

## 9. 未验证与限制

- 未做性能实测；文中延迟、密度、RTO 均为机制推导或量级判断，不是 benchmark 结果。
- SCSI-3 PR 的可用性取决于 SAN、multipathd 和内核；虚拟化/云盘 iSCSI 目标经常不支持，落地前必须验证。
- NFS 的 `fsync` 持久性取决于 export 配置（`sync`/`async`）；`noac`/`actimeo=0` 会影响性能。
- 代码路径基于 2026-12-10 的 `main` 分支；Rivet 仍在快速迭代，接口和实现可能变化。
