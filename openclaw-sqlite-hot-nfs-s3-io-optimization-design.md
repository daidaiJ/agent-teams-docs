# OpenClaw SQLite 在 NFS PVC / S3 上的本地热层 IO 优化方案与实测结果

> 文档版本: v1.0
> 日期: 2026-12-21
> 状态: 已完成真实 NFSv4.2 实验验证（原型 + 压测 + 崩溃/生命周期 + 功能矩阵 + 规模/内存/策略闭环）；WebDAV、S3、L3 DaemonSet 为设计路线，尚未实测
> 范围: 以 OpenClaw 新版本（2026.11.x 的 SQLite 状态层）为原型对象，回答三件事：1）NFS PVC 上的真实性能热点是什么；2）哪些优化方向值得做，实测收益与代价各多少；3）不同部署场景下推荐哪条技术组合路线，长期数据增长与高密度节点如何控制成本
> 证据: OpenClaw 源码与社区 issue（`D:\tmp\research\openclaw_*.ts`、`issue-*.md`）、liustack 文档（`liustack_docs_*.md`）、DuckDB 文档（`duckdb_*.md`）、WSL 真实 NFS 实验证据（`D:\tmp\research\*.json` / `*.log`）、原型源码（`D:\tmp\nfslab\hotstore\*.mjs`、`D:\tmp\nfslab\hotstore_ext.c`、`D:\tmp\nfslab\run_in_lab.sh`）
> 关联: [OpenClaw 2026.9.9 在 NFS PVC 上的性能瓶颈与 sqlite-netvfs 优化可行性调研](./openclaw-2026.9.9-nfs-pvc-bottleneck-and-sqlite-netvfs-evaluation.md)、[workerd 及同类开源项目 SQLite 非本地 PVC I/O 优化调研](./workerd-and-similar-oss-sqlite-nonlocal-pvc-io-optimization.md)、[高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)、[Rivet OpenOrange 存储一致性拆解](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)、[Agent 沙箱持久化方案原型与 LayerFS 评估](./agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md)

---

## 0. 结论摘要

### 0.1 热点确认与定向修复

OpenClaw 新版本在 NFS PVC 上的首要热点是 **SQLite 提交路径的同步网络 I/O 与锁语义**：新版本检测到网络文件系统后会强制从 WAL 回退到 rollback journal（`#91247`，源码 `sqlite-wal.ts` 中“refusing to continue with WAL on network storage”），每次提交都落在 NFS 上做 journal 创建/写/fsync/删除与锁往返。实测（真实 NFSv4.2，tmpfs 导出）单行 autocommit p50 **5.853 ms**、混合读写 **354 tps**；同一台机器 / 同一 SQLite 版本在本地 tmpfs 为 **0.011 ms**、**160,531 tps**（约 530× / 450× 差距）。第二梯队热点依次是：大 BLOB/长事务写入（`view_image` base64 让 1.3% 事件占 80% 字节，单事务 10+ MB，`#143973`）、读命令/CLI 以读写方式打开并触发 auto-migration 与 Gateway 争锁（`#119583`）、启动/恢复/迁移路径的 O(库大小) 快照拷贝、文件身份校验与 NFS `.nfsXXXX` silly-rename 清理失败（`#195396`、`#203143`、`#212085`、`#212086`）、数据规模增长后的大库迁移/FTS 重建/完整性检查线性放大（10.45 GiB agent DB、doctor 迁移 423 s，`#205506`）。

针对这些热点，验证通过的定向修复组合为：**容器本地热库（VFS 路径重写）+ 异步 WAL 段复制 + 本地暂存的异步快照 + 单写者 epoch 租约/fencing + 保留代际 GC + 按需元数据快照/冷会话 gzip 分片/统计表驱动的冷热预加载**。核心收益：本地提交回到 **0.011 ms**、混合吞吐 **143,417 tps**（hotstore_wal）；快照经容器本地暂存后不再需要 SQLite 对 NFS 文件加锁；SIGTERM 优雅关闭在压测中 **0 条已确认写入丢失**，SIGKILL 突发写入下丢失窗口约 **84–91 ms**；17 MB 历史库全量恢复 20.8 ms，元数据快照（16 KB）恢复 0.72 ms，冷会话按需首开 1.9 ms（gzip 解码含校验），统计表驱动的热分片预取让热会话首开 p50 降到 **0.001 ms**。

### 0.2 收益对比总矩阵（实测口径）

| 方向 | 关键实测（真实 NFS Lab） | 收益 | 代价 / 边界 | 结论 |
|---|---|---|---|---|
| 本地热库 + VFS 重写（L2） | 单行 commit p50 5.853 → 0.011 ms；混合 354 → 143,417 tps；warm 查询仍 ~0.05–0.13 ms | 提交/吞吐数量级提升，SQLite 语义不变 | 需要容器本地盘/emptyDir；恢复需从远端快照+WAL；单写者租约 | **推荐主线** |
| 异步 WAL 段复制（HSWAL1，1 MiB） | 写入在本地完成，worker 后台采集 WAL 帧上传；SIGTERM 0 丢失；SIGKILL 丢失时间窗 83.7 / 90.5 ms | 把 NFS 延迟移出提交路径；RPO 毫秒级 | 峰值写入超过上传吞吐时窗口会拉大；原型未自动 checkpoint（需写闸门） | **推荐（配合背压）** |
| 本地暂存 + 原子发布快照 | 17 MB 快照生成 103.7 ms、恢复 20.8 ms；6 MB 库恢复 22.2 ms；小库快照 3.3–6.9 ms | 快照路径不再触发 NFS SQLite 锁；避免 `.nfsXXXX` 目录清理问题 | 本地暂存瞬时占用 ≈ 一份快照大小；全量快照仍 O(库大小) | **推荐** |
| 列式会话分片 + gzip | 17 MB → 680 KB（4.0%）；恢复 20.8 → 2.31 ms（约 9×）；tail100 p50 0.118 → 0.151 ms；单条追加 0.017 → 0.17 ms；20 条批量 0.111 → 4.43 ms | 远端字节减少 ~96%；冷恢复/传输快 ~9× | 写路径变慢（重写分片 + gzip CPU）；仅适合冷历史 | **仅冷层使用** |
| 元数据快照 + 按需拉取 | 元数据 16–24 KB，恢复 0.72–2.22 ms（vs 全量 16.6–20.8 ms，7.5–29×）；冷会话首开 1.28–1.90 ms，缓存命中 ~0.001 ms | 启动只随“会话数”增长，不随事件数；大库启动收益随规模放大 | 增加元数据/分片两层一致性；分片 SHA-256 校验；按需请求抖动 | **大库/长历史推荐** |
| 统计表 + 冷热预加载 + 策略闭环 | 懒加载命中率 0.35、p50 1.28 ms；按统计预取 16 个热会话（19.2 ms）后命中率 0.75、p50 0.001 ms；热集漂移后策略自动缩预算并从 16 个旧热会话重选 16 个新热会话，命中率 0.60 → 0.90 | 让热门会话首开接近 0；策略可随负载/漂移自调；记录开销 ~731 ns/op，窗口落盘 1.0 ms | 同步预取有启动成本；需热度统计表有界缓存；漂移检测窗口 | **推荐（预算化/异步）** |
| 保留代际 GC（pruneDurable） | 8 代快照后保留 2 代：清掉 6 manifest、6 snapshot、14 seg（7.58 MB）；最终 durable 1.12 MB；恢复校验 1200 行一致 | 阻止 manifest/snapshot/WAL 段无限堆积 | 需保留 ≥2 代给并发恢复留窗口 | **长期运行必选** |
| 内存有界性 | 30 轮写+快照：heapUsed 5.78 → 6.22 MB（+0.44 MB），RSS 69.13 → 98.67 MB，arrayBuffers 0.14 MB，pendingUploads 最大 0 | 无明显 JS 堆泄漏，队列有界 | RSS 仍受 Node/SQLite 缓存与分配器影响；大库场景建议后续 Rust 数据面 | **通过本次 soak；持续观测** |
| SIGKILL 恢复 | 两轮分别 7556→5087、7681→5318 行，丢失 2469/2363 条均为尾部 84–91 ms 窗口；前缀完整、integrity ok | 可证明前缀一致 + 时间窗 RPO | 不提供“逐条已确认零丢失”（除非同步 ack 模式）；突发流量需背压 | **接受窗口；按场景调参** |
| L3 DaemonSet 聚合 | 仅设计 | 高密度节点可合并上传/快照、共享缓存、减少 NFS 元数据 ops | 单点/租户隔离/升级成本；跨进程转发延迟 | **>20–30 pod/节点再考虑** |
| WebDAV / S3 基线 | 仅设计；无实测 | 适配无锁/对象语义，复用本地热层与清单提交 | 对象存储无目录 rename/锁；条件写/分片/成本模型需单独验证 | **P2/P3 路线** |

### 0.3 场景路线一句话版

| 场景 | 主路线 | 备选 | 不推荐 |
|---|---|---|---|
| 小库（<4 MB）、低写入、单 Gateway | R0：OpenClaw 原生 NFS rollback；如可单写者可加 PERSIST+EXCLUSIVE（单行 0.816 ms / 5,472 tps） | Litestream 连续备份（本地写优，恢复 97.7 ms） | 上分层热库/分片（启动恢复反而增加 20 ms 级成本） |
| 常规单 Gateway、写入密集（agent 事件/工具调用） | R1：本地热库 + VFS 重写 + 异步 WAL（1 MiB 段）+ 本地暂存快照 + 租约 fencing + GC | PERSIST+EXCLUSIVE 直连 NFS（低写压） | 列分片走热写路径 |
| 长历史大库、启动慢、会话多 | R2：R1 + 元数据快照 + 冷会话 gzip 分片 + 按需拉取 + 统计表驱动热分片预取 + 归档/裁剪 | R1 + 完整快照（库 ≤ 数十 MB 且启动预算宽裕） | 全量快照/全量 chunk 拷贝随事件数线性增长 |
| 高密度节点（>20–30 pod/节点，NFS 元数据压力大） | R3：L3 DaemonSet 聚合 + 每 pod 轻量本地热层/有界缓存 | R1 + 每 pod 限流/错峰快照 | 每 pod 独立整库快照 + 多线程 gzip 同时打 NFS |
| 对象存储（S3 桶）或 WebDAV | R4：本地热层 + WAL 段/快照对象 + 条件写 manifest（S3 If-Match / WebDAV ETag）+ 对象生命周期策略 | Litestream 到 S3/WebDAV（内置复制） | live SQLite 直接放对象存储 |
| 崩溃/升级/迁移窗口 | R5：R1/R2 + preStop 优雅 flush + 旧快照首次本地恢复迁移 + 快照本地暂存 + 保留 2 代 GC | 升级前停写 + doctor 离线迁移 | 在 NFS 上直接做整库文件身份 + 写入中的快照 |

---

## 1. OpenClaw 新版本在 NFS PVC 上的性能热点确认

### 1.1 新版本 SQLite 状态层事实（源码与 issue）

- 状态分为 `state/openclaw.sqlite`（共享状态/配置/凭据）与 `agents/<agent>/agent/openclaw-agent.sqlite`（会话/transcript/FTS 等，社区报告单库可达 1.08 GB 到 10.45 GiB）。
- 使用 Node 内置 `node:sqlite`（`DatabaseSync`），本地卷启用 WAL 与专用 checkpoint maintenance worker：`wal_autocheckpoint`、checkpoint tick（10 s）、checkpoint interval（默认 30 min）、`journal_size_limit` 64 MiB、`EMERGENCY_SQLITE_WAL_BYTES = 256 MiB`，并开启 `auto_vacuum=INCREMENTAL`、`mmap_size`、`cache_size`、WAL 拆分检测等（`openclaw_sqlite-wal.ts`）。
- **网络卷自动回退**：`#91247`（merged）与 `sqlite-wal-filesystem.ts` 检测 NFS/网络文件系统后，强制 `journal_mode=DELETE` 并拒绝在网络存储上继续 WAL；原因包括 WAL 的 `-shm` 跨主机不可用、NFS 锁/fsync 语义差异与 Azure Container Apps 上的持久化损坏案例。
- 文件身份与快照：读路径/维护路径会用 `statSync(..., {bigint:true})` 捕获 dev+ino 作为数据库物理身份，再执行 SQLite 快照/发布/清理；对 64 位 inode 被 Node 报告为负数的 EFS/NFS 场景有 `SQLite snapshot requires a captured physical file identity` 拒绝（`#203143`、`#212085`），以及 NFS silly-rename（删除仍打开的 `.nfsXXXX`）导致 staging/publish 目录 `ENOTEMPTY/EBUSY` 清理失败（`#195396`、`#212086`）。
- Gateway 单写者通过 state lease（`leaseMs/3` 心跳，worker 侧 owner 校验，`openclaw-state-lease*.ts`）协调；CLI 读命令（`channels status`、`health`、`doctor --lint`）默认走读写 open 并触发 auto-migration（`#119583`）。
- 迁移与完整性：升级/doctor 会做预迁移快照、`quick_check`/FTS5 完整性分类、表级 scoped 备份；大库 + malformed FTS5 会造成迁移路径与恢复路径互相等待（`#205506`）。

### 1.2 热点清单（H1–H6）

| 编号 | 热点（OpenClaw 新版本 + NFS PVC） | 证据 | 影响面 | 实测权重（本 Lab） |
|---|---|---|---|---|
| H1 | **SQLite 提交路径的同步网络 I/O + 锁往返**（NFS 上禁用 WAL，回退 rollback journal；每次提交多条 RPC/fsync） | `#91247`、`openclaw_sqlite-wal.ts`（网络卷拒 WAL）、社区长尾延迟 | 每次写入/工具事件/状态更新；gateway 主线程事件循环 | 单行 p50 5.853 ms、混合 354 tps，对比本地 0.011 ms / 160,531 tps（~530× / ~450×） |
| H2 | **大 BLOB/长事务写入**（`view_image` base64 内联 transcript_events；1.3% 事件占 80% 字节；单事务 10+ MB，DB 1.08 GB） | `#143973` | 单次事务大小、写放大、checkpoint/快照体积、主线程停顿 | 机制明确；本 Lab 未复现 10 MB 事务，验证了分片 gzip 把 17 MB 降到 0.68 MB（4%）及写路径代价 |
| H3 | **读命令/CLI 与 Gateway 争写锁 + auto-migration**（`busy_timeout=5000` 多秒级停顿） | `#119583`、`openclaw-state-db-readonly.ts` 已存在只读路径 | 监控/探活/CLI 高频调用时的写锁争用 | 机制确认；本 Lab 验证了异步 WAL 与单写者租约/fencing、`busy_timeout` 用例通过 |
| H4 | **启动/恢复/迁移的 O(库大小) 操作与 NFS 文件语义问题**（只读 worker 快照、预迁移快照、文件身份校验、`quick_check`、`.nfsXXXX` 清理失败、64 位负数 inode） | `#195396`、`#203143`、`#205506`、`#212085`、`#212086` | 启动耗时、升级/doctor 可用性、NFS 上功能直接阻断 | 17 MB 全量恢复 20.8 ms；10 万+事件外推 1 GB 全量拷贝 ~1.83 s、10 GB ~18.3 s；元数据方案 16–65 KB 级恢复 0.7–4.0 ms；NFS 重启后首个 fcntl 锁在 WSL Lab 实测等待 59.4 s |
| H5 | **数据规模增长后的线性退化**（agent DB 10.45 GiB、doctor 迁移 423 s、FTS5 malformed 导致 copy/snapshot/quick_check 全量失败循环） | `#205506`、`#143973` | 长期使用后的启动、迁移、维护、备份、恢复 | 规模实验：10k/40k/160k 事件，规范化 DB 3.16/12.61/50.39 MB，全量恢复 8.03/23.11/85.77 ms（~0.52 ms/1000 事件）；元数据仅 12–66 KB（~205 B/会话），冷首开 0.67–1.06 ms，tail 查询稳定 0.10 ms |
| H6 | **网络文件系统锁语义与多写者风险**（WAL 不可跨主机；NFS 锁可能长时间阻塞；silly rename；同一节点滚动更新双 Pod） | SQLite 官方 `useovernet`/WAL 文档、`#91247`、本 Lab NFS 锁探测 | 一致性/损坏风险、升级卡死 | Lab：nfs-server 重启后首次 `fcntl(F_SETLK)` 阻塞 59.378 s（进程 D 状态），第二次 0.0 ms；SQLite 对 NFS 目标文件执行 PRAGMA 时同样卡住，直到环境 warm |

**确认的非热点 / 低收益方向**（避免过度投入）：

- 本地热库上的点查/SQL 调优：sidebar p50 0.05 ms、tail100 p50 0.10–0.13 ms，优化空间只有几十微秒；真正的毫秒级损失在 NFS 提交和恢复路径。
- 热写路径上的列分块/压缩：每次追加需要重写分片 + gzip，单条追加慢 5.9–10×（0.017 → 0.10/0.17 ms）、20 条批量慢 13–40×（0.111 → 1.49/4.43 ms），只在冷历史层有收益。
- 小库做复杂分层：6 MB 库从快照恢复 22.2 ms，而直连 NFS 打开只需 1.17 ms；元数据化后恢复到 0.72 ms 才扭转，因此需要规模阈值（本方案默认 4 MB，可按实测调）。
- 低 pod 密度上 DaemonSet/共享缓存：收益抵不过单点与升级复杂度。

### 1.3 热点 → 定向修复映射

| 热点 | 定向修复项 | 验证结果 | 证据/实现 |
|---|---|---|---|
| H1 提交延迟 | L2 本地热库（VFS 路径重写，业务仍使用逻辑 PVC 路径）+ 异步 WAL 段上传（HSWAL1、1 MiB 段、SHA-256） | 单行 0.011 ms；混合 143,417 tps；warm 查询不变 | `hotstore_ext.c`（`hs_open`/`rewrite_path`）、`hotstore.mjs`、`hotstore_worker.mjs`、`wal.mjs`、`bench-hotstore-results.json` |
| H1/H6 写放大与并发 | 单写者 epoch 租约 + fencing（token/epoch/expiry，`ERR_FENCED`）；worker 写前校验 owner；写闸门/背压阈值（`wal_backpressure_bytes=16 MiB`） | 旧 writer 被 fence（epoch 1 → 3），`selftest`/`feature_matrix` 通过 | `durable.mjs`（`acquireLease`/`verifyFence`/`renewLease`）、`hotstore_worker.mjs` |
| H2 大 BLOB | 应用层治理：限制单事件/单事务大小；图片/二进制入对象/冷分片并引用哈希；提交批量上限；冷历史 gzip 分片 | 17 MB → 0.68 MB（4%）；恢复快 9×；写路径代价已量化 → 仅冷层 | `experiments_extra.mjs`、`extra-optimizations-results.json` |
| H3 读命令争锁 | 只读连接不触发迁移（沿用 OpenClaw `openclaw-state-db-readonly.ts`）；SDK 连接统一 `busy_timeout`、`wal_autocheckpoint=0`；写操作经单写者/租约 | 功能矩阵 `busy_timeout_single_writer` 通过；worker/lease fencing 通过 | `hotstore.mjs`（`configure`）、`feature_matrix.mjs` |
| H4 启动/迁移阻塞 | 容器本地暂存快照（SQLite backup 只在本地，再 `copyFileVerified` 到 NFS）+ 本地原子 rename 发布 + manifest/SHA 校验；旧快照首次恢复在本地做迁移，不写旧文件；metadata 快照/分片按需 | 恢复/迁移/幂等重启通过；silly rename 类问题绕开（NFS 上只做关闭后的临时文件原子发布） | `durable.mjs`（`snapshotToDurable`/`copyFileVerified`/`publishManifest`）、`hotstore.mjs`（legacy 分支） |
| H5 规模退化 | 元数据快照 + 冷会话 gzip 分片 + 按需拉取 + 统计表冷热预取 + 归档/裁剪 + 保留代际 GC + 维护窗口 | 规模 160k 事件：全量恢复 85.8 ms vs 元数据 65 KB/3.98 ms；GC 保留 2 代；内存 soak 通过 | `experiments_scale.mjs`、`experiments_policy.mjs`、`metrics.mjs`、`soak_memory.mjs` |
| H6 NFS 锁/清理 | 快照目的文件先写容器本地，NFS 上只做已关闭文件的 fsync+rename；fencing 替代 NFS 锁；避免在 NFS 上删除仍打开的文件 | Lab 复现 59.4 s 首次 NFS 锁阻塞并验证本地暂存后快照不触发 SQLite 锁 | `durable.mjs`、`run_in_lab.sh`（warmup 探测） |

---

## 2. 实验环境与基线实测

### 2.1 环境与安全边界

- WSL2 Ubuntu 22.04（内核 `6.18.40.1-microsoft-standard-WSL2`），root 下用 `tmpfs` 做 NFSv4.2 导出（`/srv/nfslab/export`，大小 1 GiB），经 veth（10.200.0.1 ↔ 10.200.0.2）挂载到 `/mnt/nfslab`，挂载参数 `vers=4.2,hard,timeo=600,retrans=2,rsize/wsize=1 MiB`；所有数据写入显式位于 tmpfs 导出上的目录（不落宿主 ext4 盘，避免“盘读写坏了”）。`run_in_lab.sh` 每次启动自检 `/mnt/nfslab` 必须是 `nfs4`、导出必须是 `tmpfs`，否则 `FATAL` 退出。
- Node `v24.24.0`（`/opt/node24/bin/node`，`node:sqlite` 内置 SQLite 3.54.1），SQLite 3.54.1 头文件在 `/root/nfslab/sqlite-src`，Litestream 0.5.21（`/root/nfslab/bin/litestream`）作对比基线；扩展 `hotstore.so` 由 `gcc -O2 -fPIC -shared -I/root/nfslab/sqlite-src hotstore_ext.c -o hotstore.so -lpthread -ldl -lm` 构建。
- **NFS 锁停顿发现（Lab 环境）**：WSL 中 nfs-server 重启后，客户端首次对 NFS 文件执行 `fcntl(F_SETLK)` 实测阻塞 **59.378 s**（进程 D 状态，`strace` 停在 `fcntl(20, F_SETLK, F_RDLCK)`），第二次及以后 0.0 ms；SQLite 对 NFS 目标文件执行 `PRAGMA` 时同样卡住。`run_in_lab.sh` 增加一次性 warmup lock 后实验稳定；更重要的是这验证了原型的设计选择——**SQLite 的锁/临时文件不应落在 NFS 上**，快照改为本地暂存（见 §3.4）。
- 说明：WSL 的 ext4 探针出现 93.978 ms 的异常（宿主/虚拟化层 fsync 抖动），不能与物理机 ext4 数字直接比较；整体数字用于同一 Lab 内的相对比较与机制验证，生产环境的 NFS 延迟通常高于本 loopback veth + tmpfs 导出，本地热层收益会更明显。

### 2.2 存储探针与引擎基线（`hotstore-bench-results.json`）

存储探针 p50（15 次，4 KB 级同步写+fsync 循环）：本地 tmpfs **0.049 ms**，NFS tmpfs 导出 **1.952 ms**（均值 2.001 ms），WSL ext4 93.978 ms（异常值，仅记录）。

| 引擎 | 单行 commit p50 | batch50 tx p50 | 混合 80/20 tps | 快照 ms / bytes | 恢复 ms | 历史启动 ms | 追加 single p50 | 追加 batch20 p50 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| local_tmpfs_wal | 0.011 ms | 0.073 ms | 160,531 | 1.54 / 372,736 | 1.35 | 0.760 | 0.016 ms | 0.084 ms |
| local_ext4_wal | 0.013 ms | 0.078 ms | 139,472 | 161.2 / 159,744 | 0.42 | 0.780 | 0.018 ms | 0.095 ms |
| nfs_direct_rollback（OpenClaw NFS 默认） | 5.853 ms | 6.213 ms | 354 | 7.93 / 372,736 | 0.83 | 1.174 | 2.709 ms | 2.871 ms |
| nfs_direct_persist_excl | 0.816 ms | 1.346 ms | 5,472 | 6.53 / 372,736 | 1.18 | 2.798 | 1.178 ms | 1.522 ms |
| nfs_direct_wal_forced | 0.926 ms | 1.113 ms | 4,657 | 10.57 / 372,736 | 0.92 | 5.099 | 1.028 ms | 1.084 ms |
| litestream_nfs（本地写+复制） | 0.011 ms | 0.087 ms | 155,284 | 后台连续复制 | 95.95 | 97.734 | 0.013 ms | 0.073 ms |
| hotstore_snapshot（L2，snapshot 模式） | 0.011 ms | 0.084 ms | 134,630 | 6.90 / 372,736 | 4.90 | 21.986 | 0.017 ms | 0.087 ms |
| hotstore_wal（L2，WAL 模式） | 0.011 ms | 0.075 ms | 143,417 | 6.93 / 372,736 | 3.67 | 22.824 | 0.016 ms | 0.147 ms |

补充：`hotstore_wal` 4 线程并发（4 workers × 8 tx × 4 rows）128 行全部成功、0 错误、wall 48.6 ms；warm 查询（本地热库）sidebar p50 0.052 ms、tail100 p50 0.107 ms，与本地引擎持平。小库历史启动中 hotstore 需恢复 6.1 MB 本地热库（22.2 ms），比直连 NFS 打开（1.17 ms）慢，这是后来引入“元数据快照 + 按需/预加载”的直接原因。

---

## 3. 架构与验证原型

### 3.1 分层

| 层 | 数据路径 | 状态 | 说明 |
|---|---|---|---|
| L0 | SQLite 直接读写 NFS/S3 上的库文件 | 反例基线（OpenClaw 当前 NFS 路径 = rollback + 本地 WAL 关闭） | 实测慢 2–3 个数量级；WAL 跨主机不安全 |
| L1 | 容器本地库 + 周期性整库复制/快照到远端（无 VFS） | 概念层，`hotstore_snapshot` 引擎模拟 | 需要应用改路径；快照间隔决定 RPO |
| L2 | 进程内 SDK/wrapper：VFS 路径重写 + 后台 worker 异步 WAL/快照 + 租约 fencing | **本原型实现并验证** | 业务可继续使用逻辑 PVC 路径；单写者 |
| L3 | 节点 DaemonSet 聚合：每 pod 本地热层 → Unix socket/RPC → 节点守护进程合并上传/快照/缓存 | **仅设计** | 面向高密度节点与 NFS 元数据瓶颈 |

### 3.2 L2 实现清单（关键文件与依赖）

- `D:\tmp\nfslab\hotstore_ext.c` → `/root/nfslab/bin/hotstore.so`：SQLite 可加载扩展。注册名为 `"hotstore"` 的默认 VFS，把 `HOTSTORE_REMOTE_ROOT`（逻辑 PVC 路径）重写到 `HOTSTORE_LOCAL_ROOT`（容器本地盘/`/dev/shm`），拦截 `xOpen/xDelete/xAccess/xFullPathname`；提供 SQL 函数 `hotstore_info()`、`hotstore_path(path)`、`hotstore_snapshot(dest)`（`sqlite3_backup_*` 到临时文件、fsync、原子 rename、目录 fsync）。关键约束：保持加载扩展的连接存活，避免关闭最后一个连接时卸载 `.so` 导致后续连接 VFS 函数指针悬空（`hotstore.mjs` 中 `gBoot`/`gBootExt`）。
- `D:\tmp\nfslab\hotstore\hotstore.mjs`：JS SDK。`HotStore.open()` 校验逻辑路径位于 `remoteRoot` 下，注册 VFS，取得本地路径（`hotstore_path`），获取/接管租约（`acquireLease`），按 `bootstrap` 策略恢复（`restoreDurable` / legacy 快照首次恢复迁移 / 本地新建），启动 worker；`connect()` 用逻辑 PVC 路径打开连接并配置 `busy_timeout=5000`、`journal_mode=WAL`、`synchronous=NORMAL`、`wal_autocheckpoint=0`、`foreign_keys=ON`、`temp_store=MEMORY`、`cache_size=-16384`、`journal_size_limit=64 MiB`。
- `D:\tmp\nfslab\hotstore\hotstore_worker.mjs`：后台 worker（`worker_threads`）。定时 tick（`walIntervalMs`，默认 100 ms）：续租（`maybeRenewLease`）、采集本地 `-wal` 完整 commit 帧（`captureChunk`/`captureAll`，逐帧校验 WAL checksum，遇到 commit 帧才切片，未完整帧留待下次）、编码 `HSWAL1` 段并上传到 `durable/wal/epoch-<epoch>/`（临时文件 + fsync + rename + 目录 fsync）；定时快照（`snapshotIntervalMs`，默认 2000 ms，可命令触发）经 `snapshotToDurable` 本地暂存后发布 manifest 与 `LATEST`，随后 `pruneDurable` 做保留代际 GC；支持 `flush`、`snapshot`、`checkpoint`、`status`、`stop` 命令。
- `D:\tmp\nfslab\hotstore\durable.mjs`：持久化原语：`atomicWriteFile`、`fsyncDir`、`sha256File`、`copyFileVerified`（读时算 SHA-256、fsync、原子 rename、清理旧侧车）、`snapshotDatabase`、`snapshotToDurable`（本地 backup → 校验复制到远端 → 清理暂存）、租约（`leases/claim-<epoch>` 用 `O_EXCL` 争用、`owner.json` 记录 token/epoch/expiry，`verifyFence`/`renewLease`/`releaseLease`）、manifest（`manifests/manifest-<gen>-epoch-<epoch>.json`、`LATEST` 指针为提交点）、`collectSegments`/`replayWalGroups`/`restoreDurable`、`pruneDurable`、`exportDatabaseFile`。
- `D:\tmp\nfslab\hotstore\wal.mjs`：SQLite WAL 头/帧解析与校验（含 little-endian `Uint32Array` 快速路径）、HSWAL1 段编码/解码（`"HSWAL1 " + meta JSON + "\n" + raw frames + sha256`）、段文件名 `seg-<seq>-<salt>-<start>.hsg`、按链（epoch/magic/pageSize/salt）分组、重建可重放 WAL（从头重算累积 checksum，兼容大端/小端 magic）。
- `D:\tmp\nfslab\hotstore\metrics.mjs`：轻量统计表与策略闭环（见 §4.4）：`hotstore_metrics_window`、`hotstore_session_hotness`、`hotstore_policy`，`HotMetrics`、`selectPreloadSessions`、`recommendPolicy`。
- 验证脚本：`selftest.mjs`、`feature_matrix.mjs`、`bench_hotstore.mjs`、`crash_test.mjs` + `crash_writer.mjs`、`experiments_extra.mjs`、`experiments_policy.mjs`、`soak_memory.mjs`、`experiments_scale.mjs`、`debug_*.mjs`、`run_in_lab.sh`。

### 3.3 一致性与恢复协议

1. **单写者 + epoch 租约/fencing**：每个 writer 通过 `leases/claim-<epoch>` 互斥创建获得 epoch，`owner.json` 存 token/epoch/expiry；worker 在上传段、发布 manifest 前 `verifyFence`/`renewLease`；失去/过期租约立即抛 `ERR_FENCED` 并停止写入。旧 writer 的晚到写入落在旧 epoch 前缀，新 writer 不会引用。
2. **WAL 段**：worker 逐帧验证 `salt`/checksum，只在 commit 帧处切片，段元数据记录 `epoch/page_size/magic/ckpt_seq/salt/start_offset/end_offset/frames/commits/first_frame/last_db_size/token`；每段独立 SHA-256 校验；段序号在 epoch 内单调递增，上传是“本地暂存 → 远端临时文件 → fsync → rename”。
3. **快照**：`snapshotToDurable` 在容器本地用 `sqlite3_backup` 生成一致镜像（源为当前活动本地库，后台备份不阻塞业务写），fsync/rename 到本地，再 `copyFileVerified` 到 NFS 远端（校验 SHA-256、fsync、rename、目录 fsync）；manifest 记录 generation、epoch、snapshot 文件/SHA/bytes、WAL `base_seq`、`prev`、writer、sqlite 版本；**`LATEST` 的原子 rename 是提交点**。
4. **恢复**：读 `LATEST` → 校验 manifest SHA 与 pointer 的 generation/epoch → 校验并复制快照到本地（`copyFileVerified`，清 `-wal/-shm/-journal`）→ 按 `manifest.wal.base_seq` 收集 `wal/epoch-<epoch>/` 段（缺段则停在最后连续前缀并给出 warning）→ 按链分组、用新 WAL 头重算 checksum 重建 `-wal` → `PRAGMA wal_checkpoint(PASSIVE/TRUNCATE)` 应用并校验 `log === frames` → `PRAGMA integrity_check`。
5. **Checkpoint / WAL 链重置**：SDK 提供 `checkpointQuiesced()`（调用方保证应用写暂停），worker `captureAll()` + checkpoint TRUNCATE 后重置本地采集链状态（`state.valid=false`，新 salt 链）；恢复端按 chain 分组重放多个 WAL 链。`selftest` 的 `walreset` 用例验证跨两段链恢复一致。
6. **首次迁移**：`bootstrap` 支持 `legacyPath`/`migrate` 回调：先把旧快照验证复制到本地（不修改旧文件，`legacyUnchanged=true`），本地 `integrity_check`，应用迁移函数，再发布初始快照/清单；`selftest` 验证 `migrationCalls: 1`、`reopenCalls: 0`、`restoredSchemaVersion: "2.1"`。
7. **保留代际 GC**：`pruneDurable(durableDir, {keepGenerations: 2})` 保留最新 N 代 manifest 及其快照，并只保留这些 manifest 所需的 WAL 段（同 epoch 下 `seq > min(base_seq)`）；删除旧 manifest/snapshot/段。给并发恢复留出至少一代缓冲。

### 3.4 关键修复：本地暂存快照与 NFS 锁隔离

- 现象：早期 `hotstore_snapshot(dest)` 直接以 NFS 路径作为 `sqlite3_backup` 目标（`/mnt/nfslab/durable/...`），在 NFS 锁恢复/重启窗口会卡在 `PRAGMA journal_mode=OFF`（内部触发 NFS `fcntl` 锁）；`experiments_extra` 中 normalized 快照出现 56.7 s 异常，根因即此（等待锁约 56–59 s），与代码逻辑无关。
- 修复：新增 `snapshotToDurable(localPath, destPath, extPath, stageDir)`——SQLite 只在容器本地暂存路径上写快照，远端只做已关闭文件的校验复制与原子发布；worker 与 SDK 初始快照均改用该函数。修复后 `experiments_extra` 的 normalized 快照从 56,679 ms 降到 **103.7 ms**（17 MB 本地备份 + NFS fsync 复制），恢复 20.8 ms；`selftest` 全部通过。
- 运维含义：NFS 上的锁/恢复可能长时间阻塞（Lab 观测 ~59 s），生产上要把 NFS 锁从 SQLite 热路径移除；快照/段上传只使用临时文件 + fsync + rename，并避免删除仍打开的文件（防止 `.nfsXXXX` 与 `ENOTEMPTY`）。

### 3.5 生命周期与崩溃验证（`crash-lifecycle-results.json`）

| 场景 | 发送信号 | ACK 行数 | 恢复行数 | 丢失行数 | 丢失时间窗 | 段数 / 恢复 ms | 完整性/前缀 |
|---|---|---:|---:|---:|---:|---:|---|
| SIGKILL（模拟 Pod 被驱逐/节点崩溃）1 | SIGKILL | 7,556 | 5,087 | 2,469 | 83.7 ms | 22 / 175.5 | prefix 完整、integrity ok、meta ok |
| SIGKILL 2 | SIGKILL | 7,681 | 5,318 | 2,363 | 90.5 ms | 23 / 159.1 | prefix 完整、integrity ok、meta ok |
| SIGTERM（preStop / 优雅关闭） | SIGTERM | 5,985 | 5,985 | **0** | — | 29 / 124.3 | `CLOSED 5985 SIGTERM`，退出码 0 |

说明：写入子进程在高速突发（每秒万级 autocommit）时，worker 异步上传存在吞吐差，SIGKILL 下最近约 84–91 ms 的已确认提交会丢失，表现为“前缀完整 + 时间窗 RPO”；SIGTERM 经 SDK `flush` + `stop` 后 0 丢失。生产对 RPO 更敏感时可启用“同步 ACK 模式”（每次提交后等待对应 WAL 段上传确认，或在 `wal_interval_ms` 与批量大小上做权衡），并用统计表的 `wal_lag_bytes` 触发背压降低写入速度。

### 3.6 功能矩阵（与 liustack 关注的 SQLite 特性对齐）

`feature_matrix.mjs` 在真实 NFS Lab 上覆盖 19 项 SQLite 常用特性/功能测试，跑 5 个引擎：

- 19 项：`journal_mode_capability`、`ddl_dml_types`、`strict_table`、`without_rowid`、`upsert_returning`、`cte_window_json`、`transactions_savepoints`、`constraints_fk_check`、`isolation_single_writer`、`busy_timeout_single_writer`、`triggers_views_generated`、`fts5_search`、`blob_unicode_collation`、`attach_temp_inmemory`、`vacuum_integrity`、`hotstore_vfs_rewrite`、`backup_snapshot_restore`、`page_size_64k`、`final_restore_consistency`。
- 结果（`sqlite-feature-matrix.json`）：`local_wal` 18 pass + 1 N/A；`nfs_rollback` 18 pass + 1 N/A；`litestream_nfs` 17 pass + 2 N/A；`hotstore_snapshot` **19/19 pass**；`hotstore_wal` **19/19 pass**；全部引擎 **0 fail**。热路径上 `busy_timeout_single_writer`、`fts5_search`、`page_size_64k`、`final_restore_consistency` 均通过。
- 与 liustack 文档（`liustack_docs_guides_wal-growth.md`、`liustack_docs_how-it-works_group-commit.md`、`liustack_docs_backup_replication.md` 等）的对齐点：WAL 持续增长与 checkpoint/重置语义、`journal_size_limit`/WAL 上限、group commit（批量事务合并）、备份复制与恢复一致性；本原型对应实现了 WAL 采集/段校验/跨链重新分组、checkpoint 重置、批量事务功能测试与快照+WAL 恢复；尚未覆盖：WAL 上限驱动的自动 RESTART checkpoint、跨进程同库多连接争用压测、加密/压缩页、增量 blob 接口、S3/WebDAV 吞吐（列入后续）。

### 3.7 L3 / WebDAV / S3 的边界

- **L3（仅设计）**：每节点 DaemonSet 承接本节点所有 pod 的 WAL 段上传、快照、清单发布与分片缓存，pod 内只保留薄客户端/小缓冲；优点是合并组上传（group commit 效果）、共享缓存、集中限流/配额/GC、减少 NFS 客户端与元数据压力；代价是单点与噪音邻居、跨租户安全隔离、进程间协议与版本升级。建议按节点 pod 数（>20–30）或 NFS 元数据 ops 压力触发，复用 L2 的文件/段格式与 fencing 协议，通过 Unix Domain Socket 暴露。
- **WebDAV（第二基线，仅设计）**：语义接近 NFS（HTTP PUT/GET/MOVE/PROPFIND），但没有原子 rename/POSIX 锁保证；路线 = 本地热库 + 本地暂存快照 + 分片/段以 PUT 上传 + 用 ETag/If-Match 或条件 MOVE 提交 `LATEST` 指针；禁止 live SQLite 直接落 WebDAV；需验证服务器对同目录并发 PUT 与 MOVE 原子性。
- **S3 桶（第三基线，仅设计）**：对象存储无目录/rename/锁语义。路线 = 本地热库 + WAL 段对象（key 含 epoch/seq）+ 快照对象 + manifest 对象；用条件写（`If-None-Match` 抢 leader/租约对象、`If-Match` 更新 `LATEST` 指针）实现 fencing 与提交点；分片/元数据对象复用 gzip/SHA-256；可参考 Litestream 的 LTX 与 workspace 的 bucket 页日志思路，以及 DuckDB 对远端 I/O 的“异步线程池 + 有界预读 + 内存治理”（`duckdb_io.md`、`duckdb_async_io_blog.md`）来设计预取预算与背压；需单独验证请求成本（每 PUT/GET 计费）、multipart、重试/限流与一致性。

---

## 4. 优化方向逐项验证

### 4.1 本地热层 + 异步 WAL/快照（已验证）

- 本地提交 0.011 ms、混合 143,417 tps；NFS 直连 rollback 5.853 ms / 354 tps；相对提升约 400× 以上，且业务 SQL/事务语义保持不变（功能矩阵 19/19）。
- 快照/恢复：小库（372 KB 快照）worker 快照 6.9 ms、恢复 3.7–4.9 ms；17 MB 库快照 103.7 ms、恢复 20.8 ms（本地暂存 + fsync 复制）；6 MB 历史库启动恢复 22.2 ms。
- 约束：容器本地存储需要 `emptyDir`（内存 tmpfs 或本地盘）且容量 ≥ 热库 + 快照暂存 + 分片缓存；单写者租约；worker 不自动 checkpoint（业务连接 `wal_autocheckpoint=0`），需要按 §5 的写闸门 checkpoint 控制本地 WAL 规模。soak 中本地 WAL 达到 6.05 MB 而主库仍 4 KB，说明 reset 机制必须排期。

### 4.2 列式会话分片 + gzip（仅冷层有效）

`experiments_extra.mjs`（80 会话 × 500 事件 = 40k 事件，真实 NFS）：

| 方案 | DB/存储字节 | 相对 normalized | 快照 ms | 恢复 ms | tail100 p50 | 单条追加 p50 | 20 条批量 p50 |
|---|---:|---:|---:|---:|---:|---:|---:|
| normalized 行存储 | 16,986,112 B | 100% | 103.7 | 20.77 | 0.118 ms | 0.017 ms | 0.111 ms |
| chunked raw | 16,408,576 B | 96.6% | 86.9 | 20.87 | 0.117 ms（含解码） | 0.100 ms | 1.490 ms |
| chunked gzip | 679,936 B | 4.0% | 10.4 | 2.31 | 0.151 ms（含解码） | 0.170 ms | 4.426 ms |
| metadata-only + NFS 分片 | 16 KB 元数据 + 471 KB 分片 | ~2.9% | 3.48 | 0.72（元数据） | 0.054 ms（侧栏） | — | — |

结论：gzip 分片把远端字节压到 4%，冷恢复快约 9×（20.8 → 2.3 ms）；热读 tail 只多 ~0.03 ms（可接受），但写路径重写分片 + gzip 的代价是单条 5.9–10×、20 条批量 13–40×，因此**只用于冷历史归档/按会话分片存储**，最近活跃会话保留在本地规范化热表；原始（不压缩）分片几乎没有体积收益且同样有重写代价，不推荐。

### 4.3 元数据分离 + 按需拉取（大库启动收益大）

- 80 会话 40k 事件：元数据快照 16,384 B、恢复 0.72 ms（`experiments_extra`，重启后一次）到 24,576 B / 2.22 ms（`experiments_policy`，含 copy+open+integrity）；同数据集全量规范化恢复 16.61–20.77 ms，元数据恢复快 7.5–29×。
- 懒加载冷会话（500 事件 gzip 分片）：首次打开 p50 1.90 ms（含 NFS 读取 + SHA-256 校验 + gunzip + JSON 解析），缓存命中重开 ~0.001 ms（max 0.014 ms）。
- 规模实验（§5）：10k/40k/160k 事件下，元数据仅 12/25/66 KB，恢复 1.96/2.44/3.98 ms；冷会话首开 0.67/0.70/1.06 ms，基本不随总库大小恶化；而全量恢复随事件数线性增长（8.0/23.1/85.8 ms）。
- 代价与边界：元数据与分片是两层存储，提交点必须由元数据快照 + 分片 SHA-256 清单保证；分片写入需原子 rename + 校验；孤儿分片需要引用计数/GC；冷会话首次打开有 ~1–2 ms 抖动，可配合预取缓解。

### 4.4 轻量统计表 + 冷热预加载 + 正向反馈闭环（已验证）

**表结构**（`metrics.mjs`，落在独立的轻量 `metrics.sqlite`，本地批量刷盘后随快照复制到 durable）：

- `hotstore_metrics_window(window_start_ms PK, window_ms, commits, commit_p50_us, commit_p95_us, commit_max_us, reads, read_p95_us, session_opens, session_hits, session_misses, open_p50_ms, open_p95_ms, cold_load_p50_ms, wal_lag_ms_max, wal_lag_bytes_max, pending_uploads_max, snapshot_ms, snapshot_bytes, upload_ms, restore_ms, restore_bytes, db_bytes, rss_bytes, preloaded_sessions, preloaded_bytes, preload_wasted, preload_used)`：每窗口一行，窗口统计只保留固定容量 `Float64Array` 延迟环（2048 样本）后在 `rollWindow()` 清空，内存 O(1)。
- `hotstore_session_hotness(session_id PK, opens, hits, misses, last_access_ms, bytes, total_open_ms, preload_count, preloaded_at_ms, preloaded_used, recent_opens)`：会话热度与预取使用记录；`HotMetrics` 内 Map 设 `maxSessions=4096` 上限并按 LRU 淘汰。
- `hotstore_policy(id=1, version, updated_at_ms, reason, config_json)`：当前策略 + 变更原因；开发者可通过配置/直接改表覆盖，`recommendPolicy` 只在窗口结束时给出有界调整。

**策略规则（`recommendPolicy`）**：
- 库大于 `lazy_threshold_bytes`（默认 4 MiB）→ 推荐 `metadata+lazy+hot_preload` 分层；小于阈值 → `full_local_restore`，关闭预取。
- 会话打开压力大（`open_p95_ms > 1.5` 或 `hitRate < 0.8`）且预取浪费率 ≤ 0.35 → 预取预算与最大会话数翻倍（上限 `cache_high_water_bytes/4`、256 会话）；预取浪费率 > 0.5 → 预算/会话数减半，直到关闭。
- WAL 背压：`wal_lag_bytes_max > wal_backpressure_bytes`（默认 16 MiB）或 `pending_uploads_max > 2` → `max_segment_bytes` 减半（下限 256 KiB）、`wal_interval_ms` 减半（下限 25 ms）。
- 恢复/重放压力：`restore_ms > 150` 或 `wal_lag_ms_max > 500` → 快照间隔减半（下限 500 ms）；`snapshot_ms > 100` 且远大于恢复耗时 → 间隔放宽（×1.5，上限 30 s）。
- 内存预算：`rss_bytes > rss_limit_bytes`（默认 256 MiB）→ 缩小 `cache_high_water_bytes`（×0.75）并封顶预取预算。
- 压缩：快照/库字节超过 `chunk_gzip_min_bytes`（默认 4 MiB）→ 开启冷层 gzip。

**预取选择（`selectPreloadSessions`）**：对持久化热度表按 `score = (recent_opens×4 + opens×0.25 + 0.1) × 0.5^(age/6h)` 排序，按 `preload_budget_bytes` 与 `preload_max_sessions` 做背包式截断；启动时只恢复元数据快照，再按预算预取热分片（同步或后台异步均可，预算决定启动成本上限）。

**实测闭环**（`policy-metrics-results.json`，80 会话 / 40k 事件 / 12.6 MB 规范化库 / 24 KB 元数据 / 371 KB 分片）：

| 阶段 | 策略/动作 | 命中率 | 打开 p50 | 打开 p95 | 冷加载 p50 | 备注 |
|---|---|---:|---:|---:|---:|---|
| 全量恢复基线 | 直接恢复 12.6 MB 规范化库 | — | — | — | — | 16.61 ms |
| 元数据 + 懒加载，默认策略 | 不预取 | 0.35 | 1.279 ms | 2.544 ms | 1.612 ms | 元数据恢复 2.22 ms（7.47× 快） |
| 反馈后策略 1 | 预取预算 256 KB / 16 会话，实际选 16 个热会话（73.7 KB，耗时 19.18 ms） | 0.75 | 0.001 ms | 1.179 ms | 0.925 ms | 规则：`open_p95=2.544ms hitRate=0.35` |
| 热集漂移（旧预取失效） | 旧 16 个热会话不再被访问，窗口检测到预取浪费（12/16 未使用） | 0.60 | 0.001 ms | 0.829 ms | 0.753 ms | 先扩张到 512 KB/32，随后因浪费减半回 256 KB/16 并重选 16 个新热会话 |
| 反馈后策略 2 | 重选 16 个新热会话预取 | **0.90** | 0.001 ms | 1.528 ms（尾部为冷会话首次加载） | — | 命中率相对漂移前 +0.30；热访问接近 0 延迟 |

额外实测：`recordSessionOpen` 记录开销 ~731 ns/op；窗口落盘 1.02 ms/窗口；4 个窗口 + 80 行热度 + 1 行策略；metrics DB 复制到 durable 4.82 ms。说明：同步预取 16 个会话耗时 ~19 ms，是启动预算的一部分；生产建议后台异步预取（按热度顺序）并与请求路径并行，或先预取 Top 4–8 个高频会话，预算与并发从统计表读取。此闭环把“统计表元数据 → 冷热分片策略 → 预加载/淘汰 → 新窗口观测”连成正向循环。

### 4.5 保留代际 GC、WAL 增长治理与本地磁盘边界

- `pruneDurable` 已在 worker 每次成功发布 manifest 后执行：soak 运行 8 代快照后 durable 只保留 2 个 snapshot + 2 个 manifest（1.12 MB），累计清理 6 manifests / 6 snapshots / 14 segments / 7,581,357 B；最终恢复 1200 行完整、integrity ok。没有 GC 时 manifest/snapshot/WAL 段会随运行时间线性堆积，恢复端扫描目录与磁盘占用都会恶化。
- 本地 WAL 治理：业务连接设置 `wal_autocheckpoint=0` 是为了让 worker 能完整采集每次提交的帧；代价是本地 `-wal` 持续增长（soak 末尾 6.05 MB，而主库 4 KB）。生产一揽子方案必须包含：按 `max_local_wal_bytes`（例如 64–256 MiB）或时间窗触发**写闸门 + `checkpointQuiesced()`**（暂停应用到连接层的写 → worker 采集残余 WAL → `PRAGMA wal_checkpoint(TRUNCATE)` → 重置采集链 → 恢复写入）；selftest 的 `wal_reset` 已验证跨链恢复正确。闸门时间控制在几十 ms 内，并由统计表监控 `checkpointCount`、闸门耗时与 WAL 字节。
- 本地磁盘预算 = 热库文件 + WAL + 快照暂存（瞬时一份快照）+ 分片缓存（`cache_high_water_bytes`）。超过预算按 LRU 淘汰冷分片并触发写闸门 checkpoint；`/dev/shm` 做热盘时需给 Pod 设置 `emptyDir`/tmpfs 的 `sizeLimit`，避免挤占节点内存。

### 4.6 内存与泄漏检查（`soak-memory-results.json`）

- 30 轮 × 40 行 autocommit + 每 5 轮 `flush`/`snapshotNow` + 额外最终快照（共 8 代）：commit p50 0.012 ms / p95 0.048 ms；JS `heapUsed` 5.78 → 6.22 MB（**+0.44 MB**），`heapTotal` 8.06 → 10.81 MB，`arrayBuffers` 0.14 MB，`max_pending_uploads=0`，worker 队列不积压，最终 RSS 69.13 → 98.67 MB（+29.54 MB，主要来自快照/上传期间的 SQLite 页缓存与分配器保留，未随快照次数线性增长）。`bounded=true`。
- 设计上的内存约束：段上传队列 `pending` 在上传后立即释放；快照在 C 扩展内部流式写入本地暂存文件，不把整库读入 JS 堆；分片缓存、热度表（4096）、延迟样本环（2048）均设硬上限；worker 日志按需开关；SDK 保持单个 bootstrap 连接避免卸载/重复加载。
- 后续若数据面常驻化（L3 DaemonSet 或多租户高密度），推荐 **Rust 实现路线**：`sqlite3_vfs` loadable extension（保持与 C ABI 兼容，导出 `sqlite3_extension_init`）+ 有界通道（`crossbeam-channel`/`tokio`）+ 零拷贝缓冲 + `sha2`/`flate2`/`zstd`；先移植 metrics/worker 的编码与上传，再移植 VFS 重写与快照协议，最后做 DaemonSet 聚合。Rust 收益是更低且可预测的 RSS、无 GC 抖动、便于 `io_uring`（Linux 5.1+，比 5.4 基线可用，需验证目标内核与文件系统支持）；当前 Node 原型内存已通过 soak，暂不阻塞落地。

### 4.7 不推荐/收益小的项（明确记录）

- 对热路径引入 SQLite 列存/分片重写、每写一次 gzip：见 §4.2 数据（写慢 6–40×）。
- 在 NFS 目标上直接跑 `sqlite3_backup`/`PRAGMA`：触发 NFS 锁等待（Lab 56–59 s 级），已用本地暂存替代。
- 小库（<4 MB）启用多层恢复与预取：恢复成本高于直接打开（22 ms vs 1.17 ms），策略规则自动关闭。
- 只做“查询优化/索引微调”而不动提交与恢复路径：本地查询已 0.05–0.13 ms，收益远小于 H1/H4/H5。
- 在单机单 Gateway 上先上 L3 DaemonSet：增加转发与单点成本，收益要在高密度/元数据瓶颈出现后才成立。

---

## 5. 长期运行、数据上规模后的一揽子方案

### 5.1 规模退化实测（`scale-degradation-results.json`）

真实 NFS Lab，3 个规模档（每会话 500 事件，gzip JSON 每会话一分片）：

| 会话 / 事件 | 规范化 DB | 全量恢复 ms | 元数据 DB | 元数据恢复 ms | gzip 分片总字节 | 冷会话首开 p50 | tail100 p50 | 16 热会话预取字节 / 耗时 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 / 10,000 | 3,162,112 B | 8.026 | 12,288 B | 1.961 | 92,199 B | 0.667 ms | 0.10 ms | 73,609 B / 12.95 ms |
| 80 / 40,000 | 12,607,488 B | 23.105 | 24,576 B | 2.438 | 371,018 B | 0.703 ms | 0.10 ms | 73,609 B / 11.79 ms |
| 320 / 160,000 | 50,393,088 B | 85.765 | 65,536 B | 3.977 | 1,485,455 B | 1.057 ms | 0.10 ms | 73,609 B / 11.24 ms |

拟合与外推：规范化恢复 ≈ **0.519 ms / 1000 事件**（约 315 B/事件），按此吞吐线性外推 1 GB 库全量拷贝 ≈ **1.83 s**、10 GB ≈ **18.3 s**（未计 fsync 排队与真实网络抖动；生产集群 NFS 延迟更高，全量恢复会进一步放大）；gzip 分片 ≈ 9.28 B/事件（约为规范化字节的 2.9%）；元数据 ≈ 204.8 B/会话，只随会话数增长；冷会话首开与 tail 查询在 16 倍数据增长下基本持平（0.67 → 1.06 ms、0.10 ms）。这与 OpenClaw 社区看到的 10.45 GiB 库 / 423 s 迁移互相印证：**规模上量后，主导成本从“单次提交延迟”转成“O(库大小) 的恢复、迁移、快照拷贝、完整性检查与 FTS 重建”**。

### 5.2 分层的一揽子方案（把已测项组合成长期形态）

| 层 | 数据 | 存储位置 | 生命周期策略 |
|---|---|---|---|
| 热写层 | 最近活跃会话、规范化的 `sessions`/`events`/工具事件行（保持与 OpenClaw 表结构兼容） | 容器本地 tmpfs/NVMe；异步 WAL 段 + 定时快照到 NFS durable | 本地 WAL 达阈值写闸门 checkpoint；快照间隔 2 s 级（可调）；保留代际 GC 2 代 |
| 元数据索引层 | 会话列表、分片清单（session_id、文件、字节、事件数、codec、SHA-256）、策略/热度/统计表 | 元数据 SQLite（几 KB–几十 KB 级）快照到 NFS durable | 启动只恢复此层；每次变更后随快照发布；定期压缩/清理已删除会话 |
| 冷历史层 | 旧会话事件（整会话或按事件块分片，gzip） | NFS durable（或 S3 对象） | 不可变分片（按内容哈希命名）；可归档到低频/对象存储；引用计数/清单 GC 清理孤儿；按需读 + 预算预取 + LRU 缓存 |
| 本地缓存层 | 热分片/热会话缓存、分片解码缓存 | 容器内存/tmpfs | 字节预算 `cache_high_water_bytes`、LRU 淘汰；预取预算受统计表控制 |
| 策略/观测层 | 窗口统计表、会话热度表、`hotstore_policy` | 本地 `metrics.sqlite`，随快照复制到 durable；可导出 Prometheus | 固定窗口聚合、有界内存；策略规则按 §4.4 调整；开发者可通过 ConfigMap/表覆盖 |

**写入路径**：新事件写入热写层规范化表（保持 0.01 ms 级提交）；当会话“冷化”（超过活跃窗口 / TTL / 行数阈值）由后台维护任务把它序列化成分片（gzip）上传到冷层、更新元数据索引、再从热表删除；热库大小因此被活跃窗口限定，快照体积与恢复时间不再随总历史线性增长。

**启动路径**：恢复元数据快照（0.7–4 ms 级）→ 按统计表热度与预算异步预取热分片 → 服务即可用；冷会话首次访问按需读取 + SHA-256 校验 + 解压（~0.7–1.9 ms）；若冷分片缺失/损坏，返回明确错误并可从上一代快照/备份重建，不阻塞整个启动。

**快照路径**：热库快照由本地暂存 + 校验复制 + 原子 manifest 发布；冷分片不可变，只新增不重写（相同内容按 SHA 去重）；定期压缩元数据快照，避免 `prev` 链/历史 manifest 无限增长（GC 保留 2 代）；快照频率与恢复耗时由统计表反馈调节。

**维护窗口**：在低峰或 drain 窗口执行：写闸门 checkpoint/TRUNCATE；归档冷会话；元数据 `PRAGMA optimize`/索引重建；FTS5 `optimize`/重建（只针对受影响表）；`PRAGMA quick_check`/`integrity_check` 放在离线恢复副本或冷备上做，避免在大库/热门写路径上全量扫描；如使用 `auto_vacuum=INCREMENTAL`，按预算分批 `PRAGMA incremental_vacuum`，避免单次长事务；不要对 10 GB 级库做整库文件复制式迁移，改用元数据/分片增量方案。

**写入载荷治理（H2）**：对 `view_image` 等工具结果，base64/大二进制入对象或冷分片（内容哈希引用），transcript 只存元数据与引用；单事件/单事务设上限（例如 1 MiB 级阈值告警、超过即外置）；批量提交合并小写入、拆分超大事务；在统计表中记录 `snapshot_bytes`、`db_bytes`、`events_bytes` 与 `commit_p95_us`，当单事务耗时或 DB 增长斜率超阈值时触发归档与外置。

### 5.3 自适应阈值与观测项（正向循环）

| 观测（窗口统计表） | 默认阈值/规则 | 触发动作 | 数据来源 |
|---|---|---|---|
| `open_p95_ms` / `hitRate` / `preload_wasted` | p95 >1.5 ms 或命中率 <0.8 且浪费 ≤0.35 → 扩容预取；浪费 >0.5 → 缩容/关闭 | 调整 `preload_budget_bytes`、`preload_max_sessions`、重选热集 | `experiments_policy` 闭环实测 |
| `wal_lag_bytes_max` / `pending_uploads_max` | >16 MiB 或 pending >2 | 缩小段（最小 256 KiB）、缩短 `wal_interval_ms`（最小 25 ms），必要时写背压 | worker 状态 + 统计表 |
| `wal_lag_ms_max` / `restore_ms` | >500 ms / >150 ms | 缩短快照间隔（最小 500 ms）、检查段积压 | 统计表 |
| `snapshot_ms` 相对 `restore_ms` | 快照明显昂贵（>100 ms 且 >2×恢复） | 放宽快照间隔（×1.5，上限 30 s）、启用 gzip 冷分片 | 统计表 + 规模实验 |
| `rss_bytes` | > `rss_limit_bytes`（默认 256 MiB） | 压缩缓存/预取预算，检查泄漏/长事务 | soak 实测 RSS 基线 ~69–99 MB |
| `db_bytes` / 增长斜率 | > `lazy_threshold_bytes`（4 MiB）或持续上升 | 启用/保持元数据+冷分片、触发归档裁剪、检查 H2 大事件 | 规模实验与策略实验 |
| `pruned*` / `lastGcError` | GC 报错或保留数 > 设定代际 | 告警，暂停归档，检查 NFS 权限/目录 | soak 验证 |

---

## 6. 高密度节点成本矩阵

节点上跑 N 个 OpenClaw/agent pod 时，成本要按“每 pod 常驻 + 随写入/快照放大 + 共享节点资源”计算。下表的“实测锚点”来自本 Lab（单进程）；结构性成本按机制推算，均需在目标集群复核。

| 方案 | 每 pod 常驻内存 | 每 pod 本地盘 | 远端写放大 / NFS 元数据 ops | CPU 开销 | 节点级共享/隔离 | 适用密度 |
|---|---|---|---|---|---|---|
| L0 NFS 直连 rollback | Node 进程基线（无额外 worker/扩展） | 无本地库 | 每次提交：journal 创建/写/fsync/删除 + 目录 fsync + 锁；约 6 ms/次（实测 5.85 ms） | 低（CPU 主要等 NFS） | NFS 客户端/服务端并发压力大；故障/重启后锁恢复风险 | 低写入、小库 |
| L1 snapshot-only（无 WAL） | Node 基线 + 少量快照缓冲 | 热库 + 暂存快照（瞬时 ~1×库） | 每次快照整库拷贝（O(库)）；RPO=快照间隔；NFS ops 较少 | 快照备份 CPU（17 MB ~104 ms 含复制） | 多 pod 同时快照会打满 NFS 带宽 → 需错峰/jitter | 写少、可接受分钟级 RPO |
| L2 每 pod SDK + worker（WAL+快照） | 实测 soak 进程 RSS 69→98.7 MB（含 Node + SQLite 页缓存 + worker），JS 堆仅 ~6 MB；worker 线程与双缓冲另计 | 热库（活跃数据）+ 本地 WAL + 快照暂存 + 分片缓存预算（默认 64 MB/可调） | 每 `wal_interval_ms` 段上传：写临时文件 + fsync + rename + 目录 fsync；1 MiB 段显著减少 ops；快照每间隔整库拷贝 | WAL 校验/SHA-256 + gzip 分片构建（17 MB / 40k 事件 gzip 构建 149 ms；原始 104 ms） | 每 pod 独立 worker/恢复；100 pod × 70 MB ≈ 7 GB RSS 仅常驻，需压 worker 数量或上 L3 | 中低密度（每节点十几到二十 pod） |
| L2 + 元数据 + 冷分片 + 预取 | 同 L2，另加缓存预算（需显式限额，默认 64 MB 上限按节点内存调小，如 8–16 MB） | 分片缓存受预算约束；本地 WAL 同 L2 | 冷分片按需读取（每次会话 ~0.7–1.9 ms、6 KB 级 gzip）；冷写入只追加不可变分片；快照只含热库+元数据（小） | 预取/gzip 解码 CPU；可用统计表限预算 | 冷分片共享只读（L3 可共享缓存）；每 pod 缓存需限额防止内存超卖 | 大历史库、高密度首选 |
| L3 DaemonSet 聚合 | 节点 1 个共享 daemon（建议 Rust）+ 每 pod 薄客户端 | 每 pod 热库；daemon 可共享分片缓存/合并缓冲 | 合并上传（group commit 式）与集中快照调度，减少 NFS 客户端连接/元数据 ops；daemon 统一限流 | 集中压缩/校验；可批量/并行受控 | 单点（需 DaemonSet 重启恢复、每 pod 队列配额与隔离）；节点 drain 时协调 flush | >20–30 pod/节点或 NFS 元数据瓶颈 |
| WebDAV | 同 L2 | 同 L2 | PUT/GET/MOVE 语义；无 POSIX 锁，需 ETag 条件写提交；请求开销与 NFS 同级或更高 | 同 L2 + HTTP 客户端 | 依赖 WebDAV 服务端并发与原子性验证 | 设计路线 |
| S3 对象存储 | 同 L2 | 同 L2 | 对象 PUT/GET 计费与延迟；用 multipart、生命周期/归档层；条件写做租约与 LATEST；小文件请求成本需控制 | 压缩/校验同 L2；可参考 DuckDB 异步池 + 有界预读设计 | 无共享锁；多 pod 靠条件写 fencing；出口流量成本 | 设计路线 |

**高密度下的关键成本结论**：

1. **每 pod 常驻内存是硬约束**：实测单进程 Node + SQLite + worker RSS 约 69 MB 起步、峰值 ~99 MB（1200 行 soak，包含 Node 运行时）；50 个 pod 仅常驻就约 3.5 GB，100 个约 7 GB。Node 运行时本身占大头，worker/SQLite 通过有界缓存把增量压到 MB 级；密度再高需要共享 daemon（L3）或 Rust 数据面。
2. **快照是 O(库大小) 的同步/复制成本**：库越大、快照越频繁，NFS 带宽与 fsync 压力越大。用元数据快照 + 热库上限把每个 pod 的快照体积限定在活跃窗口；对快照做稳定 jitter、限制并发，高密度下由 daemon/调度器错峰。
3. **NFS 元数据 ops 比字节更贵**：每次段上传（临时文件写 + rename + 目录 fsync）是多个元数据操作；1 MiB 段比小段减少 ops，`wal_interval_ms` 不要过小（25–100 ms 区间根据背压自适应）；高密度用 L3 合并上传最有效。
4. **CPU**：gzip 冷分片构建实测 149 ms（17 MB 数据，一次性归档任务），不应放在写热路径；预取/gzip 解码（0.7–1.9 ms/500 事件会话）可按需触发或后台预算内执行；快照备份 17 MB 约 104 ms CPU+复制。
5. **内存/磁盘隔离**：容器需给 `emptyDir`（tmpfs）设 `sizeLimit`、给缓存/预取设字节预算（统计表 `cache_high_water_bytes`、`rss_limit_bytes`），避免单 pod 打满节点内存；`/dev/shm` 使用过半会触发节点级问题。
6. **成本随密度变化的拐点**：粗算每节点 pod 数 × 每 pod 远端 ops/秒 ≈ N × (1/`wal_interval_ms` × 上传 ops + 快照 ops)；当 N × ops 接近 NFS 服务端能力或节点内存预算时，迁移到 L3/共享缓存或将热层移到本地 NVMe（`local-path`）更划算；具体阈值用目标集群 NFS 指标与压测确定。

---

## 7. 不同场景推荐路线矩阵

| 场景（可观测特征） | 推荐主路线 | 关键参数/配置 | 预期收益（实测/推算） | 主要成本与风险 | 备选路线 | 不推荐 |
|---|---|---|---|---|---|---|
| S1 小库（<4 MB）、低写入、单 Gateway、简单优先 | **R0** OpenClaw 原生（NFS rollback）；可选 `PERSIST+EXCLUSIVE`（确认单写者） | 默认 rollback；`PERSIST+EXCLUSIVE` 单行 0.816 ms / 5,472 tps | 零新增组件；较默认 5.85 ms 明显改善（可选） | 高写压时仍慢；无跨节点保护；PERSIST+EXCLUSIVE 限制并发 | Litestream 本地写+连续备份（恢复 97.7 ms） | 引入冷热分片/预取（恢复成本高于直接打开） |
| S2 常规单 Gateway、事件/工具调用写入多 | **R1** 本地热库 + VFS 重写 + 异步 WAL（1 MiB HSWAL1）+ 本地暂存快照 + 租约 fencing + 2 代 GC | `wal_interval_ms=100`（背压降到 25–50），`snapshot_interval_ms=2000`，`retainGenerations=2`，`wal_backpressure_bytes=16 MiB`，`cache_size=-16384` | 单行 0.011 ms、混合 ~143k tps；SIGTERM 0 丢失；SIGKILL 窗口 ~84–91 ms；小库恢复 3–7 ms | 需要容器本地盘/emptyDir 容量与写闸门 checkpoint；单写者；worker 上传吞吐边界 | snapshot-only 模式（RPO=快照间隔）；Litestream（恢复 ~100 ms） | NFS 上直接做频繁整库 backup；热路径 gzip 分片 |
| S3 长历史大库、启动慢、会话多（DB 数十 MB–GB） | **R2** R1 + 元数据快照 + 冷会话 gzip 分片 + 按需拉取 + 统计表驱动热分片预取（后台异步）+ 归档裁剪 | `lazy_threshold_bytes=4 MiB`、`preload_budget_bytes` 由策略从 256 KiB 起调、`cache_high_water_bytes` 按 pod 内存限额（建议 8–64 MiB）、`rss_limit_bytes`、`chunk_gzip_min_bytes=4 MiB` | 元数据恢复 0.7–4 ms vs 全量 16.6–85.8 ms；冷首开 0.7–1.9 ms；热分片命中 p50 0.001 ms；160k 事件下启动仍为十几 ms 级 | 两层一致性、分片清单/孤儿 GC、冷读抖动、gzip CPU（归档离线）；写路径若误用分片会慢 6–40× | R1 + 完整快照（库较小/启动预算宽裕，如 <32 MB 且可接受 20–100 ms）；冷数据归档到对象存储（设计） | 把活跃会话也放到 gzip 分片重写；启动同步预取全部历史 |
| S4 高密度节点（>20–30 pod/节点，NFS 元数据/带宽压力大） | **R3** L3 DaemonSet 聚合（设计）+ 每 pod 轻量热层/有界缓存 | daemon 统一限流/配额/合并上传；每 pod `cache_high_water_bytes` 调小；错峰快照；Unix socket 转发 | 合并上传/共享缓存可显著降低 NFS ops 与每 pod 内存；具体倍数待实测 | 单点/多租户隔离/升级与 drain 协调；实现成本 | R2 + 每 pod 限流与调度错峰（可先落地）；热层放本地 NVMe | 每 pod 独立高频整库快照/gzip 并发打 NFS；无配额共享缓存 |
| S5 对象存储（S3 桶）或 WebDAV | **R4** 本地热层 + 段/快照对象 + 条件写 manifest（S3 `If-Match`/`If-None-Match`；WebDAV ETag/条件 MOVE）+ 生命周期/归档策略 | 段大小 1 MiB 起，multipart/重试/限流，压缩冷分片；manifest 提交点；lease 对象 CAS | 与 R1/R2 同构的本地提交优势；对象存储只承载顺序日志/快照/冷分片 | 无锁/无目录语义；请求计费与延迟；并发一致性需实测 | Litestream 到 S3/WebDAV（成熟复制）；DuckDB 式异步预读+内存治理（设计参考） | live SQLite 文件放对象存储；依赖 rename/锁的协议 |
| S6 崩溃/升级/迁移/运维 | **R5** R1/R2 + preStop 优雅 flush + 旧快照首次本地恢复迁移 + 保留 2 代 GC + 只读命令不写 | `preStop` 触发 SDK flush/stop；`terminationGracePeriodSeconds` ≥ 段+快照上传预算（建议 30 s 量级起，按库大小压测）；启动 probe 校验恢复；旧快照只读校验后本地迁移 | SIGTERM 0 丢失；fencing 阻止旧 writer；迁移不修改旧文件 | SIGKILL 仍丢尾部时间窗；NFS/网络故障时恢复时长；大库迁移需离线/分片 | snapshot-only + 离线 doctor 迁移；只读副本做 integrity_check | CLI 读命令触发 auto-migration；NFS 上删除仍打开的文件 |

---

## 8. Kubernetes / 云原生落地与 Linux 5.4 特性

### 8.1 Pod 生命周期与配置

- **单写者**：每个数据库同一时间一个 Gateway 写者。Deployment 用 `strategy: Recreate`，或滚动更新依赖 state lease/fencing（新 Pod 接管 epoch，旧 Pod 被 fence 后停止写）；ReadWriteOnce 卷在同节点滚动更新也可能出现新旧 Pod 并存，应用层 fencing 必须保留。
- **preStop / SIGTERM**：`preStop` 调 SDK `flush()` + `stop()`（等 worker 上传完当前段与待发布快照、释放租约），再退出进程；`terminationGracePeriodSeconds` 覆盖“WAL 段上传 + 最坏快照上传/GC”，小库 10–15 s、中大库建议 30 s+ 并用统计表 `snapshot_ms`/上传耗时校准；不把 flush 放在 `SIGKILL` 路径上。
- **探针**：`startupProbe` 覆盖恢复 + integrity check + 预取预算（建议 30–60 s，给大库留余量），`readinessProbe` 等 worker 首轮 tick/租约与恢复完成，`livenessProbe` 避免在长快照/恢复中误杀（宽限 + 只查进程/HTTP 状态，不查重 SQLite 锁）。
- **存储**：NFS PVC 挂载为数据卷（`/mnt/openclaw` 逻辑路径 + durable 目录，可用同一 RWX PVC 下不同前缀或独立 PVC）；热层用 `emptyDir.medium=Memory`（tmpfs，设 `sizeLimit` 计入 Pod 内存）或 `local-path`/本地 NVMe（更大热库、吞吐更稳）；`/dev/shm` 仅用于 tmpfs 热盘，建议显式用 emptyDir 而不是依赖节点 `/dev/shm` 默认大小。
- **ConfigMap / Secret**：策略与阈值放 ConfigMap（JSON/YAML 映射到 `hotstore_policy` 表或 SDK 配置），支持热更新（watch ConfigMap 或定期读文件，经 `recommendPolicy` 合并后写入，记录 `reason` 便于审计）；S3/WebDAV 凭据放 Secret（volume 挂载或 env，避免打进镜像/日志）；`metrics.sqlite` 可作为 sidecar 或进程内 exporter 暴露 Prometheus 指标。
- **InitContainer（可选）**：用于首次 legacy 快照迁移预热、或预恢复/预取元数据（需与主容器共享 emptyDir 热层；注意 InitContainer 与主容器生命周期、写者租约归属——最简单是让 SDK 在主容器启动时完成，InitContainer 只做只读校验/解压）。
- **维护任务**：CronJob 做归档裁剪、孤儿分片 GC、FTS `optimize`、`incremental_vacuum`、离线 `integrity_check`；与 Gateway 写者协调（通过租约或维护窗口），避免并发写同一库。
- **节点 drain/升级**：先驱逐前让 `preStop` 完成 flush；剩余 grace 不足时宁可延长驱逐超时；节点重启后新 Pod 从 durable 恢复，旧节点晚到写被 epoch fence。

### 8.2 NFS 特定注意（与 OpenClaw 社区 issue 对齐）

- 不要在 NFS 上删除/重命名仍被打开的文件（`.nfsXXXX` 导致目录 `ENOTEMPTY`）：快照/段上传都在本地关闭后复制；NFS 上只保留已关闭临时文件的 rename；GC 前确保无读者持有该代文件（保留 ≥2 代）。
- 文件身份：NFS/EFS 可能出现 64 位/负数 inode；本方案用 SHA-256/manifest 内容校验与路径协议，不依赖 64 位有符号 inode 的字符串解析；若保留 OpenClaw 文件身份检查，应接受有符号 bigint（对应 `#212085`）。
- 避免 live SQLite 锁/PRAGMA 落在 NFS：本原型通过 VFS 重写把 SQLite 的锁、WAL、`-shm` 全部留在本地；NFS 上只做文件级双向校验复制。Lab 已复现 nfs-server 重启后首次 NFS 锁等待 59 s，生产需监控 NFS 健康并在挂载故障时阻止写入（fencing/租约失败即停止确认）。
- NFS 服务端/网络规划：高密度时关注 NFS 元数据 ops、并发连接与带宽；快照错峰；大文件顺序复制优于小文件；必要时把冷分片归档到对象存储或使用 L3 聚合。

### 8.3 Linux 5.4 可用特性清单（标注实测/推断）

| 特性 | 内核版本 | 在本方案中的用途 | 状态 |
|---|---|---|---|
| NFSv4.2 客户端/服务端、`statfs` 识别、veth/tmpfs | 长期支持 | Lab 真实 NFS 导出与检测；OpenClaw 网络卷回退 | 已实测（WSL 6.18 内核；目标 5.4 兼容接口） |
| `statx`、`renameat2`、`O_TMPFILE` | 4.11 / 3.15 / 3.11 | 文件身份/原子发布/临时文件；原型用 `fs.renameSync`、`open(O_CREAT|O_EXCL)` 等价能力 | 原型逻辑已验证，未单独测 5.4 syscall 路径 |
| `copy_file_range`、`fallocate` | 4.5 / 2.6.17 | 未来 Rust 数据面做本地-远端/分片复制与预分配 | 设计参考 |
| cgroup v2 `memory.high`/`memory.min`、PSI | 4.20 / cgroup v2 | Pod 级内存背压与缓存限额；避免 tmpfs/缓存挤爆节点 | 设计建议（未在 5.4 实测） |
| `io_uring` | 5.1+ | 未来 Rust worker/daemon 的异步文件与上传 I/O（需验证 NFS/tmpfs 支持） | 设计参考（Node 原型未用） |
| `pidfd` | 5.3+ | 进程/worker 监督、优雅退出（替代 pid 复用风险） | 设计参考 |
| `sync_file_range`、`fdatasync` | 旧版本即有 | 本地 WAL/快照落盘控制；原型用 `fsync`（更保守） | 已用 fsync 验证 |
| `memfd_create`、`madvise` | 3.17 / 旧版本 | 共享缓冲、热分片缓存回收 | 设计参考 |

结论：方案依赖的接口全部在 Linux 5.4 之上可用，当前原型不依赖 5.4 之后的新内核特性；`io_uring`/PSI/cgroup v2 是后续部署优化项，需在目标发行版 5.4 内核与容器运行时逐项验证。

---

## 9. 内网落地清单、依赖与引用

### 9.1 原型文件与复现

- 原型源码：`D:\tmp\nfslab\hotstore\`（`hotstore_ext.c` 在 `D:\tmp\nfslab\hotstore_ext.c`），WSL 内副本在 `/root/nfslab/hotstore/`；实验运行器 `D:\tmp\nfslab\run_in_lab.sh`（自检 NFS/tmpfs、warmup、自动清理；命令需以 `MSYS_NO_PATHCONV=1 wsl -d Ubuntu-22.04 -u root -- bash /mnt/d/tmp/nfslab/run_in_lab.sh bash <script.sh>` 方式调用）。
- 构建命令（WSL 内）：
  ```bash
  gcc -O2 -fPIC -shared -I/root/nfslab/sqlite-src /mnt/d/tmp/nfslab/hotstore_ext.c \
      -o /root/nfslab/bin/hotstore.so -lpthread -ldl -lm
  ```
- 运行关键脚本：`selftest.mjs`、`feature_matrix.mjs`、`bench_hotstore.mjs`、`crash_test.mjs`、`experiments_extra.mjs`、`experiments_policy.mjs`、`soak_memory.mjs`、`experiments_scale.mjs`；环境变量：`HOTSTORE_REMOTE_ROOT`（逻辑 PVC 根，默认 `/mnt/nfslab/data`）、`HOTSTORE_LOCAL_ROOT`（容器本地根，默认 `/root/nfslab/data/local/hot`，Lab 用 `/dev/shm/hotstore`）、`HOTSTORE_DEBUG`/`HOTSTORE_TRACE_FILE`（可选调试）。
- 证据文件（`D:\tmp\research\`）：`hotstore-bench-results.json`、`bench_realnfs.log`、`sqlite-feature-matrix.json`、`feature_run_realnfs.log`、`selftest_realnfs.log`、`extra-optimizations-results.json`、`extra_run.log`、`crash-lifecycle-results.json`、`crash_run.log`、`policy-metrics-results.json`、`policy_run.log`、`soak-memory-results.json`、`soak_run.log`、`scale-degradation-results.json`、`scale_run.log`；调研材料 `openclaw_*.ts`、`issue-*.md`、`liustack_docs_*.md`、`duckdb_*.md` 等。

### 9.2 策略配置示例（ConfigMap → `hotstore_policy.config_json`）

```json
{
  "version": 1,
  "mode": "wal",
  "wal_interval_ms": 100,
  "snapshot_interval_ms": 2000,
  "max_segment_bytes": 1048576,
  "lazy_threshold_bytes": 4194304,
  "preload_budget_bytes": 262144,
  "preload_max_sessions": 16,
  "cache_high_water_bytes": 67108864,
  "rss_limit_bytes": 268435456,
  "wal_backpressure_bytes": 16777216,
  "archive_gzip": 1,
  "chunk_gzip_min_bytes": 4194304
}
```

落地顺序建议：先在单 Gateway/预发环境启用 R1（本地热层 + WAL + 暂存快照 + GC + 统计表基础指标），验证恢复与崩溃窗口；库或历史规模超过 4 MiB/启动预算时启用 R2（元数据 + 冷分片 + 预取），用统计表观察 1–2 周窗口后让策略自动调参；高密度节点评估 R3；S3/WebDAV 单独立项按 R4 做协议验证。回滚路径：停止写者、等待 flush、释放租约，切回 OpenClaw 原生 NFS rollback（durable 目录中的文件可保留作备份）。

### 9.3 依赖与版本（实测环境）

| 依赖 | 版本/说明 |
|---|---|
| Node.js | v24.24.0（`node:sqlite` 内置 SQLite 3.54.1，`worker_threads`，ESM/CJS 互操作 `createRequire`） |
| SQLite | 3.54.1（头文件 `/root/nfslab/sqlite-src`；`sqlite3_vfs`、`sqlite3_backup_*`、WAL 格式与 checksum 规则按官方实现） |
| 编译器/工具 | gcc（WSL Ubuntu 22.04）、`gcc -O2 -fPIC -shared ... -lpthread -ldl -lm`；Python3 仅用于 Lab warmup lock 探针 |
| Litestream | 0.5.21（对比基线：本地写 + 连续复制，历史启动 97.7 ms） |
| 内核/存储 | WSL2 内核 6.18.40.1-microsoft-standard-WSL2（Lab）；目标生产 Linux 5.4+；NFSv4.2（mount 选项见 §2.1）；本地 tmpfs `/dev/shm`（生产用 emptyDir/local NVMe） |
| 代码内依赖 | 仅 Node 内置模块（`node:fs`、`node:path`、`node:crypto`、`node:os`、`node:worker_threads`、`node:sqlite`、`node:zlib`）；无 npm 第三方依赖 |
| 后续 Rust（候选，未落地） | `sqlite3_vfs` loadable extension（C ABI 导出 `sqlite3_extension_init`）、`libsqlite3-sys`/手写 FFI、`crossbeam-channel` 或 `tokio`、`sha2`、`flate2`/`zstd`、`serde`/`serde_json`、`bytes`、`nix`/`libc`、`parking_lot`；目标是 L3 daemon 与常驻数据面的有界内存/零拷贝实现 |

### 9.4 风险、未验证项与后续

- **未实测（设计路线）**：L3 DaemonSet 实现与性能；WebDAV 与 S3 端到端（含条件写、multipart、限流、成本）；真实 Kubernetes 集群（含 5.4 内核、RWX NFS 供应商实现、cgroup v2/PSI）；跨节点多 Pod fencing 实测；大库（GB 级）增量快照/分片归档端到端；FTS5 迁移修复集成到 OpenClaw 代码。
- **原型已知边界**：`wal_autocheckpoint=0` 下本地 WAL 持续增长，需应用写闸门定期 `checkpointQuiesced`（selftest 已验证跨链恢复，但 worker 未自动暂停业务）；快照为全量（O(热库大小)），超大热库需改为增量/分块快照；SIGKILL 存在约 84–91 ms 尾部丢失窗口（突发写入），未实现同步 ACK 模式；分片一致性/孤儿 GC 在实验脚本中实现清单校验，尚未做成后台任务；OpenClaw 本身未直接改源代码集成（通过逻辑路径 + VFS 扩展/SDK 包装验证）。
- **后续优先**：1) 把 SDK 的 metrics 窗口/策略接入 worker 与 ConfigMap/Secret，补写闸门自动 checkpoint；2) 补 OpenClaw 实际表结构（transcript/FTS5）上的冷热归档与查询验证；3) 在真实 K8s + NFS 供应商上压测与故障注入（节点重启、NFS 抖动、双 Pod 滚动）；4) S3/WebDAV 基线实现与成本评估；5) 视密度与内存预算推进 Rust 数据面/L3 DaemonSet。

---

## 10. 参考资料索引

- OpenClaw 源码/issue（本地调研快照，`D:\tmp\research\`）：`openclaw_sqlite-wal.ts`、`openclaw_sqlite-wal-filesystem.ts`、`openclaw_sqlite-worker-identity.ts`、`openclaw_openclaw-state-lease.ts`、`issue-91247.md`（NFS 禁用 WAL）、`issue-119583.md`（CLI 读写争锁）、`issue-143973.md`（`view_image` base64 膨胀）、`issue-195396.md`（NFS silly rename 清理失败）、`issue-203143.md`/`issue-212085.md`（64 位/负数 inode）、`issue-205506.md`（10.45 GiB DB + FTS5 迁移死锁）、`issue-212086.md`（NFS 迁移 staging 清理）。
- liustack：`liustack_docs_guides_wal-growth.md`、`liustack_docs_how-it-works_group-commit.md`、`liustack_docs_backup_replication.md`、`liustack_docs_how-it-works_architecture.md`、`liustack_docs_performance_benchmarks.md`。
- DuckDB 远端 I/O 参考：`duckdb_io.md`、`duckdb_async_io_blog.md`、`duckdb_s3api.md`、`duckdb_pragmas.md`。
- 同类开源项目参考：`hermes_*`、`zeroclaw_*`、`ironclaw_*`、`nanoclaw_*`、`picoclaw_*`、`librefang_*`（会话/状态持久化实现对照）。
- 本仓库关联文档：[workerd 及同类开源项目 SQLite 非本地 PVC I/O 优化调研](./workerd-and-similar-oss-sqlite-nonlocal-pvc-io-optimization.md)、[高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)、[Rivet OpenOrange 存储一致性拆解](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)、[Agent 沙箱持久化方案原型与 LayerFS 评估](./agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md)。
