# OpenClaw 2026.9.9 在 NFS PVC 上的性能瓶颈与 sqlite-netvfs 优化可行性调研

> 文档版本: v1.0
> 日期: 2026-12-25
> 状态: 已完成 OpenClaw v2026.9.9 源码核实、sqlite-netvfs 能力与基准数据交叉评估；sqlite-netvfs 数字来自其仓库跨节点 k3s OpenClaw 形态合成负载，真实 OpenClaw 2026.9.9 二进制集成（H12）尚未验证
> 范围: 回答三个问题：1）OpenClaw 2026.9.9 版本在 NFS PVC 场景的核心性能瓶颈是什么；2）高密度部署（一节点几十个 Pod、一 Pod 一 PVC）下瓶颈如何放大；3）`D:\CODE\ai\sqlite-netvfs` 能否优化/缓解该问题，以及 9.9 的接入约束与推荐落地路径
> 证据: OpenClaw v2026.9.9 源码（`D:\tmp\oc999\repo-999`，commit `bcfc88812a35243893585dbeca87ca41b48272ca`）、GitHub issue/PR（#169797、#164624、#177287）、`D:\CODE\ai\sqlite-netvfs` 仓库文档与基准结果（HEAD `30a4a46`，调研时存在未提交的 `durableDbPath` 相关工作区改动）
> 关联: [OpenClaw SQLite 在 NFS PVC / S3 上的本地热层 IO 优化方案与实测结果](./openclaw-sqlite-hot-nfs-s3-io-optimization-design.md)、[workerd 及同类开源项目 SQLite 非本地 PVC I/O 优化调研](./workerd-and-similar-oss-sqlite-nonlocal-pvc-io-optimization.md)、[高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)、[Rivet OpenOrange 存储一致性拆解](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)、[Agent 沙箱持久化方案原型与 LayerFS 评估](./agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md)

---

## 0. 结论摘要

### 0.1 三个问题的直接回答

**Q1：OpenClaw 2026.9.9 在 NFS PVC 场景的核心性能瓶颈是什么？**

核心瓶颈是 **SQLite 同步提交路径在 NFS 上的元数据、锁与 fsync 往返**。9.9 的 `src/infra/sqlite-wal.ts` 检测到 NFS 后返回 `rollback` 策略，强制 `PRAGMA journal_mode=DELETE` 并拒绝 WAL；state/agent 数据库连接使用 `synchronous=NORMAL`、`busy_timeout=5000`。在 rollback 模式下，每个写事务提交都要在 NFS 上创建/写/同步并删除 `-journal`，叠加文件锁与元数据 RPC，吞吐和尾延迟由这条路径决定。9.9 未提供 journal mode 覆盖开关（后续提案 #177287 于 2026-10-19 建立、以 NOT_PLANNED 关闭）。

在这条主瓶颈之外，9.9 还有两个放大因素：

- 数据库访问分散在多个 worker isolate 与子进程（state worker、read worker、session transcript worker、`sqlite-readonly-location.worker` 只读子进程等），同一个库通常存在多条连接；rollback journal 下读写锁竞争和 `busy_timeout` 重试被放大（9.9 未包含 main 上已合并的 rollback 死锁修复 #164624）。
- worker isolate 开销显著：issue #169797 在单 CPU 环境实测 9.9 启动 18 个 worker isolate、峰值内存 1,815 MB、稳态 1,151 MB、ready 44 s、首条回复 33 s（9.4 基线为峰值 706 MB、稳态 474 MB、ready 约 13 s、首条回复约 7 s）。这项属于进程架构开销，与 NFS 存储路径独立。

**Q2：一节点几十个 Pod、一 Pod 一 PVC 时会怎样？**

一 Pod 一 PVC 只隔离了 SQLite 文件锁，节点上共享的 NFS 客户端连接、RPC/元数据吞吐与 NFS 服务端 sync-commit IOPS 仍然被所有 Pod 共享。每个 Pod 内的多个 worker/多库写事务都在这条共享路径上排队，延迟叠加随密度上升。同时，Pod 启动/升级/重启时的冷恢复或迁移读会形成节点级读风暴，进一步占用同一个 NFS 客户端与服务端。

**Q3：`D:\CODE\ai\sqlite-netvfs` 能否优化/缓解这个问题？**

**能，而且其 SnapshotApply 路线正对这条瓶颈。** 做法是把 SQLite 热库放到 Pod 本地盘（`WAL+NORMAL`），提交落在本地文件系统；持久化层用单写者租约 + fencing 把页级 patch 追加/应用到 NFS PVC 上的 `snapshot.db`，NFS 写从“每事务提交一次”降到“每个 flush 周期写一批页”，且零 compaction、幂等崩溃重放。

仓库跨节点 k3s NFSv4.2 的 OpenClaw 形态合成负载实测（详见 §3）：

| 方案形态 | 中位 turns/s | 相对原版基线（80.3） | 核心机制 |
|---|---:|---:|---|
| 原版 DELETE+FULL，同步 `DatabaseSync` | 80.3 | 1× | NFS rollback 提交路径 |
| 直连 NFS：PERSIST+FULL | 51.1 | 约 0.64× | 去掉 journal create/unlink，但每次读/打开探测热 journal，读惩罚抵消收益 |
| 直连 NFS：+ `EXCLUSIVE` + `journal_cache` | 102.2 | 约 1.3× | 单连接消除重复探测；要求每库单连接/单写者 |
| 直连 NFS：TS 驱动组提交 | 465.2 | 约 5.8× | 写入走 `write(tx => ...)` 合并提交，需改调用点 |
| 直连 NFS：组提交 + `EXCLUSIVE` | 687.1 | 约 8.6× | 叠加单连接约束 |
| 直连 NFS：全优化 | 603.5 | 约 7.5× | 组提交启用后 `netvfs.so` 无稳定增量 |
| 本地热库 `WAL+NORMAL` + 250 ms 全量快照 sidecar | 2,102.2 | 约 26× | 提交离开 NFS；快照走 backup API + fsync + rename |
| 1+1+1 全优化叠加（本地热库 + 组提交 `windowMs=0` + `netvfs.so` + 250 ms 快照） | 2,518.2 | 约 31× | 约为仅本地热库的 1.2× |
| 同步 SnapshotApply 门面（单次运行，同次原版 68.4） | 948.1 | 13.9×（同次） | `/hot` WAL+NORMAL + 页级 patch 写入 `/pvc/snapshot.db` |

结论要点：**单独加载 `netvfs.so` 或仅在 NFS 上切 `PERSIST` 的收益有限**；量级收益来自让 SQLite 热库离开 NFS。SnapshotApply 相比全量快照 sidecar 进一步把写放大降到约 1/25、把 Pod 丢失的 RPO 从“250 ms + 单轮全量拷贝”降到“一个 patch flush 窗口（默认 50 ms 级）”，代价是需要接入 9.9 的 worker 架构。

### 0.2 推荐路线

| 阶段 | 做法 | 侵入性 | 预期收益 | 关键约束 |
|---|---|---|---|---|
| 阶段 1（先验证） | Pod 内 hot 目录（emptyDir/local PV）+ initContainer 从 PVC 快照恢复 + sidecar 周期全量快照回 PVC；9.9 数据库路径指向本地 hot | 低（改数据目录 + 加 sidecar/initContainer，不改 9.9 代码） | 合成负载约 26×；消除 NFS 每事务提交路径 | 每个 DB 文件独立快照；RPO ≈ 快照周期 + 单轮拷贝；`replicas:1` + `Recreate` |
| 阶段 2（压 RPO/写放大） | 将 `SnapshotApplySyncDatabase` 接到 9.9 的单一 owner（如 state broker/专用 DB worker），其他 worker 只读打开本地热库 | 中高（需改 9.9 数据访问接入与生命周期） | 合成负载 13.9×–31× 档；48 轮持久写 12.61 MB vs 全量快照 315.41 MB；pod 丢失 RPO = 未 flush patch 窗口 | 每 `durableDir` 单写者；`EXCLUSIVE` 不适用；主线程 timer 每次 `patch_apply` 约 6 ms |
| 阶段 3（高密度与故障演练） | 真实 9.9 二进制 A/B、几十 Pod 并发、Rolling 重启/节点故障/NFS 故障/掉电演练、大库冷启动测试 | 高 | 验证真实收益与容量边界 | 真实 9.9 集成与 H12/H18/H19/H22 尚未验证 |

---

## 1. OpenClaw 2026.9.9 事实核查

### 1.1 版本与 SQLite 存储事实

| 项目 | 9.9 事实 | 证据 |
|---|---|---|
| 版本 | tag `v2026.9.9`，commit `bcfc88812a35243893585dbeca87ca41b48272ca`，2026-10-08；提交信息 `fix: keep 2026.9.9 upgrades on state schema 19 (#166959)` | GitHub tag / `D:\tmp\oc999\repo-999` |
| schema 版本 | state `19`、agent `24` | `src/state/openclaw-state-db-contract.ts:22`、`src/state/openclaw-agent-db-contract.ts:29` |
| 本地文件系统策略 | WAL | `src/infra/sqlite-wal.ts` `resolvePathJournalPolicy` |
| 网络文件系统策略 | rollback：强制 `PRAGMA journal_mode=DELETE`，拒绝 WAL | `src/infra/sqlite-wal.ts:262, 355-361, 387-395` |
| 连接参数 | `synchronous=NORMAL`、`busy_timeout=5000`（`OPENCLAW_SQLITE_BUSY_TIMEOUT_MS = 5_000`） | `src/state/openclaw-state-db-open.ts:191`、`src/state/openclaw-agent-db.ts:255,408`、`src/state/openclaw-state-db-contract.ts:109` |
| journal mode 覆盖开关 | 9.9 不存在 `OPENCLAW_SQLITE_JOURNAL_MODE`；#177287 于 2026-10-19 建立，2026-11-18 以 NOT_PLANNED 关闭 | 源码 grep、issue #177287 |
| worker broker 规模 | `maxWorkers = Math.min(8, Math.max(2, Math.floor(availableParallelism() / 8)))` | `src/infra/sqlite-worker-broker.ts:65` |
| 运行期数据库访问 | 设计上位于 worker：`docs/reference/database-schemas/worker-access.md` 要求运行时数据库访问放到 worker，主线程保留投影/缓存/权限；共享 state 与 agent 库由 write/read worker 分别访问，另有 transcript worker 与 readonly 子进程 | 9.9 tag 内 `docs/reference/database-schemas/worker-access.md`、issue #169797、源码文件 |

### 1.2 NFS 上被迫 rollback（DELETE）的提交路径

`resolvePathJournalPolicy` 的判定覆盖以下情况：

- `statfs` 魔数 `LINUX_NFS_SUPER_MAGIC = 0x6969`；
- `/proc/self/mountinfo` 中 fs type 以 `nfs` 开头，或属于 `cifs/smbfs/smb2/smb3`；
- 跨 VM 文件系统 `virtiofs`、`9p` 等同样返回 rollback。

一旦判定为 rollback，`requireRollbackJournalMode()` 执行：

```sql
PRAGMA journal_mode = DELETE;
```

并校验实际返回值为 `delete`；如果不是则拒绝继续（"refusing to continue with WAL on network storage"）。由于 9.9 没有 journal mode 覆盖开关，运维无法在不改源码/挂载类型的前提下把 NFS 库切到 `PERSIST`。

在 rollback 模式下，每个写事务提交的路径大致为：获取写锁（NFSv3 经 NLM，NFSv4.x 内建锁）→ 写 rollback journal 页 → `fsync` journal（`synchronous=NORMAL` 下提交仍需同步 journal）→ 写数据库页 → 删除 journal。每一步都是 NFS 上的元数据操作、锁往返或 RPC/fsync 往返。仓库已有 NFS Lab（真实 NFSv4.2，tmpfs 导出）对照数据（见 [`openclaw-sqlite-hot-nfs-s3-io-optimization-design.md`](./openclaw-sqlite-hot-nfs-s3-io-optimization-design.md) §0.1）：

- 单行 autocommit p50 **5.853 ms**、混合读写 **354 tps**；
- 同一台机器本地 tmpfs 为 **0.011 ms**、**160,531 tps**（约 530× / 450× 差距）。

该 Lab 数据用于佐证存储路径差异；它不等同于真实 OpenClaw 9.9 进程的端到端数字。

### 1.3 多 worker、多连接访问模型

9.9 的数据库访问并非单连接：

- `src/infra/sqlite-worker-broker.ts` 管理多个 SQLite worker；单 CPU 时 worker 数取 `max(2, ...)`，多核按 `floor(availableParallelism()/8)` 最多 8 个。
- issue #169797 的进程清单显示 9.9 运行期存在 `sqlite-store.worker.js`（2 个）、`openclaw-state-read.worker.js`（2 个）、`session-transcript.worker.js`（3 个）、`prepared-model-catalog.worker.js`，以及两个 helper 子进程：`sqlite-readonly-location.worker.js --openclaw-sqlite-readonly-child session`（RSS 约 76–85 MB）和 `spawn-broker/worker.js`（RSS 约 66 MB）。
- 因此 state 库与 agent 库在 Pod 内通常同时存在多条连接/多个进程。

这对存储方案有两层影响：

1. 在 NFS rollback 模式下，多连接会放大锁竞争（读者共享锁/写者排他锁、`busy_timeout` 重试）。PR #164624 的测试注释明确指出：在 rollback journal 下，一次溢出到磁盘的 publication 在等待 admission 时持有 EXCLUSIVE 锁，任何对 agent 数据库的主机侧读取都会得到 `database is locked`。
2. 任何“每库单写者”的优化（包括 `EXCLUSIVE`、`journal_cache`、`SnapshotApply` 租约）都必须先把写入收敛到单一 owner 或单一连接，不能按现有调用点逐个套用。

### 1.4 worker isolate 开销（issue #169797）

issue #169797 标题为 “[Bug]: Gateway on 2026.9.9 / 2026.10.1 uses ~2.5x the memory of 2026.9.4 on a single-CPU host (10–17 worker isolates), 3–5x slower start and first reply”，在单 CPU 主机、同一配置与三轮对话下实测：

| 指标 | 2026.9.4 | 2026.9.9 |
|---|---:|---:|
| 峰值内存（cgroup） | 706 MB | 1,815 MB |
| 稳态内存（约 250 s） | 474 MB | 1,151 MB |
| ready 耗时 | 约 13 s | 44 s |
| 首条回复耗时 | 约 7 s | 33 s |
| 启动的 worker isolate 数 | — | 18 |

issue 还说明：聊天结束约 230 s 后仍常驻 8 个左右 isolate（两个 `sqlite-store.worker`、两个 `openclaw-state-read.worker`、一个 `prepared-model-catalog.worker`、三个 `session-transcript.worker`）加两个子进程；每个 transcript/state worker 会加载约 970 个模块（大部分是配置与插件索引栈），单 isolate 常驻 30–120 MB。这部分开销来自进程/模块架构，存储层优化无法解决；高密度部署按 Pod 规划内存时需单独计入。

### 1.5 9.9 未包含的 rollback 争用修复（PR #164624）

- PR #164624 标题：`fix(memory): session indexing fails with "database is locked" on rollback-journal agent databases`，2026-10-05 合入 `main`（merge commit `6272c4760b9d0d540514a899f7302e05f4cfcf77`）。
- 该 PR 把 session tombstone 检查从 worker admission 内部的 `assertCurrent` 回调移到 `database.replaceSource(...)` 之前，避免在 rollback journal 持锁窗口内从主机侧发起对 agent 数据库的读取。
- 经 GitHub compare 与 tag 源码核对：merge commit 与 `v2026.9.9` 已分叉，`v2026.9.9` 的 `extensions/memory-core/src/memory/manager-embedding-ops.ts` 仍保持修复前形态（tombstone 检查仍在 `assertCurrent` 内）。因此 9.9 在 NFS rollback 库上仍可能遇到该 `database is locked` 类问题。

### 1.6 瓶颈链条归纳

1. **提交层（主瓶颈）**：NFS → rollback DELETE；每次写事务提交 = 锁 + journal 创建/写入/fsync/删除 + 数据库页写入，全部落在 NFS 上。
2. **并发放大**：9.9 的多 worker、多连接、子进程访问同一库，rollback 模式下读写互斥与 `busy_timeout` 等待放大延迟与失败率。
3. **节点聚合**：同一节点几十个 Pod 共享一个 NFS 客户端与 NFS 服务端，提交次数汇总后打满元数据/sync-commit 能力。
4. **启动/恢复**：worker 启动、schema 检查、迁移、`quick_check` 等与库大小和 worker 数相关；高密度滚动升级时形成读风暴。
5. **非存储瓶颈**：worker isolate 数量与模块加载带来的内存和启动/首响应延迟（§1.4），需通过 worker 治理单独解决。

---

## 2. 高密度部署（一节点几十 Pod、一 Pod 一 PVC）的放大机制

### 2.1 隔离边界

- **Pod 间**：一 Pod 一 PVC 把 SQLite 文件锁、租约和文件句柄隔离在各 Pod 内，避免跨 Pod 多写者；但所有 Pod 的 NFS 请求都经过同一节点的 NFS 客户端，并落到共享的 NFS 服务端。
- **共享资源**：NFS 客户端连接/锁管理、RPC 元数据吞吐、服务端 sync-commit IOPS 以及网络 RTT。提交路径的每次 `fsync`/锁/元数据操作都会竞争这些共享资源。
- **Pod 内**：9.9 的多 worker + 多库结构在同一 Pod 内已经产生多条连接；对每个 Pod 来说，主瓶颈与单 Pod 相同，只是资源是聚合后的。

### 2.2 请求量放大

设单 Pod 每秒产生 `C` 次写事务提交、`R` 次读查询，则节点总提交次数约为 `N_pods × C`（每库/每 agent 分别计入）。在 DELETE 模式下，提交包含多次 NFS 元数据与 fsync 操作；Pod 数从个位数增加到几十时，共享 NFS 服务端与节点 NFS 客户端的排队延迟上升，单 Pod 尾延迟也会被拖慢（`hard` 挂载下重试与 `busy_timeout` 叠加）。

### 2.3 启动与升级风暴

- Pod 重启、RollingUpdate、节点驱逐都会触发新 Pod 启动：worker isolate 启动、数据库打开、迁移/完整性检查、可能的全量快照/拷贝。
- 如果数据库保存在 NFS 上，这些读操作会同时打向 NFS；如果采用本地热库 + 快照恢复，冷恢复的整文件拷贝仍是 O(库大小)，同样在升级/重启集中发生时形成 NFS 读峰值（§5）。
- 9.9 worker 自身启动成本（单 CPU ready 44 s、首条回复 33 s）与数据库恢复耗时叠加，会拉长滚动更新与故障恢复窗口。

### 2.4 与其他方案的定位关系

本仓库既有设计文档 [`openclaw-sqlite-hot-nfs-s3-io-optimization-design.md`](./openclaw-sqlite-hot-nfs-s3-io-optimization-design.md) 在 >20–30 pod/节点时提出 L3 DaemonSet 聚合路线。本次调研的结论与其一致：单 Pod 本地热层是基础；节点密度继续升高后，可按需评估聚合上传/快照与共享缓存，但那属于下一阶段优化，本文聚焦单 Pod 本地热库与 SnapshotApply 在 9.9 上的可行性与约束。

---

## 3. sqlite-netvfs 的能力与实测

### 3.1 能力分层与实测（跨节点 k3s NFSv4.2）

仓库 `D:\CODE\ai\sqlite-netvfs`（HEAD `30a4a46`，`fix(snapshot-apply): skip redundant cold restore after clean close; prepare v0.2.4`）提供四层互相关联的方案：

| 层次 | 方案 | 跨节点 k3s NFSv4.2 中位结果 | 说明 |
|---|---|---:|---|
| L1 适配层 | `openOpenClawDatabaseSync()`：套用 OpenClaw 文件系统策略、`PERSIST+FULL`、可选 `lockingMode=EXCLUSIVE`、内联 `netvfs.so` | `PERSIST+FULL` 51.1（约 0.64×）；`+EXCLUSIVE+journal_cache` 102.2（约 1.3×） | PERSIST 保留清零的 `-journal`，每次读取/打开都探测 journal 头，读路径反而变慢；`EXCLUSIVE` 与 `journal_cache` 要求每库单连接/单写者 |
| L2 定制驱动 | `openOpenClawGroupCommitDatabase()` / `write(tx => ...)` 组提交 | 465.2（约 5.8×）；`+EXCLUSIVE` 687.1（约 8.6×） | 需改写入调用点；每库单进程写者 |
| L3 VFS 扩展 | `netvfs.so`：延迟注入/计数、`group=1`（`syncfs` 组提交）、`journal_cache=1` | 直连 NFS 全优化 603.5（约 7.5×）；组提交启用后 `group=1` 无稳定增量 | `group=1` 真实 NFS 上收益不一致，默认关闭；WAL 下 `journal_cache` 无作用 |
| L4 本地热库 | 本地 `WAL+NORMAL` + 250 ms 快照 sidecar 到 PVC | 2,102.2（约 26×） | SQLite 热库离开 NFS；快照走 backup API → fsync → 原子 rename |
| 1+1+1 叠加 | L1+L2（`windowMs=0`）+L3+L4 | **2,518.2（约 31×）** | 约为仅本地热库的 1.2×；`EXCLUSIVE` 与快照 sidecar 读连接不兼容，组合中未启用 |

实验环境（`validation-report.md` §12）：k3s v1.30.5，Ubuntu 24.04 server 节点提供 NFSv4.2（`itsthenetwork/nfs-server-alpine`，导出 `sync`），CentOS Stream 9 worker 上的 Pod 挂载 PVC；Node 24.14.0 / SQLite 3.51.2；5 库（state + 4 agent）、800 会话 × 20 消息、120 turn、100 次历史读取、15 次删除；连续 8 次运行，基线中位 80.3（范围 34.3–114.6，运行间方差较大），所有场景以 `integrity_check=ok` 与 725 会话 / 14,590 消息结束。基线对照是 OpenClaw 形态的合成负载（同步 `DatabaseSync`、DELETE+FULL），不是真实 OpenClaw 9.9 二进制。

### 3.2 SnapshotApply 协议与 API

持久层布局（`drivers/ts-sqlite/README.zh-CN.md`、`docs/zh-CN/sqlite-netvfs-adoption-validation-v2.md`）：

- `snapshot.db`：单文件物化的 SQLite 快照；
- `patches/patch-NNNNNNNN.dsp`：页 delta（`DSDELTA1` + CRC）；
- `state.json`：`{ seq, db_size, page_size, updated_at }`；
- `policy.json`、`owner.json` + `leases/`：策略与单写者租约/fencing。

写路径：本地热库 `WAL+NORMAL`（`wal_autocheckpoint=0`）→ 捕获已提交 WAL 帧 → 合并为页镜像 patch → 原子写 patch（临时文件 + fsync + rename + 目录 fsync）→ 对 `snapshot.db` 按 `(pgno-1)*page_size` `pwrite` 变更页 + `ftruncate` + `fsync` → 原子推进 `state.json` → 清理已应用 patch（保留最近 1 个）。

崩溃恢复：启动时重放 `seq > state.seq` 的 pending patch（页写入幂等），推进 `state.json`，将单个 `snapshot.db` 拷贝到本地热路径并执行 `PRAGMA quick_check`。

API 形态：

- 异步：`openSnapshotApplyDatabase()` / `SnapshotApplyDatabase`，`await db.write(tx => ...)`；
- 同步（OpenClaw `DatabaseSync` 形态）：`openOpenClawSnapshotApplyDatabaseSync(localPath, durableDir, opts)` / `openSnapshotApplyDatabaseSync()` / `SnapshotApplySyncDatabase`。构造函数内同步完成租约获取、策略加载、pending patch 恢复、冷恢复、`quick_check`；暴露 `prepare/exec/function/aggregate/location/isOpen/isTransaction` 等 `DatabaseSync` 同形接口；后台定时器（默认 20 ms tick、50 ms flush）在主线程捕获 WAL 并应用 patch；`flush()`/`close()` 强制触发；`close()` 先 flush 再释放租约。

关键配置/行为（adoption-v2 §4 A1 示例）：

```ts
const db = openOpenClawSnapshotApplyDatabaseSync(
  "/hot/openclaw/state.db",   // emptyDir 本地热库
  "/pvc/openclaw/state",      // durable：snapshot.db + patches/ + state.json + 租约
  {
    storageKind: "shared_network",
    tickIntervalMs: 20,
    policy: {
      delta_flush_interval_ms: 50,
      max_delta_pages: 256,
      max_delta_bytes: 4 * 1024 * 1024,
      local_storage_limit_bytes: 192 * 1024 * 1024,
    },
    runtimeOps: { dbPath: "/hot/openclaw/runtime-ops.db" },
  },
);
```

- 当 `durableDir` 是本地 POSIX 文件系统时，`resolveSnapshotApplyMode` 默认返回 `direct`（SQLite 直接写 `durableDir/snapshot.db`）；NFS/CephFS 等共享网络目录走 `snapshot-apply`。
- 本地存储受 `local_storage_limit_bytes` 与高低水位约束，压力高时先 flush/checkpoint，仍超限则写路径返回 `ERR_LOCAL_STORAGE_LIMIT`。
- 单写者租约记录 `boot_id`/`pid_ns`：同 host/boot/PID 命名空间的死进程可立即接管；其他 Pod 的租约在 `leaseWaitMs`（默认 `leaseTtlMs + 2000`，`leaseTtlMs` 默认 10000）内等待到期后接管，否则抛 `ERR_LEASE_HELD`；被接管后的旧写者操作抛 `ERR_FENCED`。
- 干净 `close()` 会在本地热库同目录写对齐标记 `.<basename>.netvfs-align.json`；下次打开校验 durable `state.json`、快照 stat、本地文件 stat 一致后跳过整库拷贝与 `quick_check`；本地文件变化、durable 被其他 Pod 发布、存在 pending patch、WAL/journal 非空、fence 或崩溃时回退完整恢复。

### 3.3 跨节点 k3s 实测

#### 3.3.1 同步 SnapshotApply 门面（NFSv4.2，单次运行）

环境：k3s 跨节点 NFSv4.2（Node 24.24.0 / SQLite 3.54.1），`ported_snapshot_apply_sync` 场景；seed 后删除 `/hot`，5 个库全部从 `/pvc` 冷恢复。原始数据：`drivers/ts-sqlite/bench/results/openclaw-snapshot-apply-sync-k3s-crossnode-nfs.json`。

| 指标 | 数值 |
|---|---|
| 吞吐 | **948.1 turns/s**（同次运行原版同步基线 68.4 的 13.9×） |
| turn 延迟 | p50 0.133 ms / p95 0.314 ms |
| 历史读取 p50 | 0.099 ms（warm 本地热库查询亚 0.1 ms） |
| 删除事务 p50 | 0.304 ms |
| 5 库总启动 | 253.69 ms（含 5 次 runtime-ops 统计库建表 + 租约 + 快照拷贝 + `quick_check` + 行数统计） |
| state 库冷恢复 | 23.25 ms（2,011,136 B 快照：`lease_acquire` 3.593 + `policy_load` 0.327 + `recover_patches` 0.994 + `local_copy` 15.715 + `db_open` 0.487 + `quick_check` 4.878） |
| 持久层校验 | 5 个 `snapshot.db` 全部 `integrity_check=ok`；725 会话 / 14,590 消息精确一致；compaction 0 |
| 持久写入（120 turn） | state 库 4 个 patch（journal 205,144 B + apply 204,800 B + state 408 B；50 页；1,089 个 WAL 帧；480 次提交；0 checkpoint）；每个 agent 库 4 个 patch（journal 94,444 B + apply 94,208 B；23 页；127 帧；60 次提交）；最终 state 快照 2,027,520 B + agent 快照合计 360,448 B |

runtime-ops 归因（state 库）：`patch_apply` 4 次，avg 6.069 ms / p95 6.626 ms，主瓶颈 `nfs_write` 50.7% + `local_io` 34.1% + `metadata_rpc` 15.1%；`cold_start` 27.209 ms，主瓶颈 `nfs_read` 60.5% + `metadata_rpc` 18.9% + `verify_cpu` 18.8%（`quick_check`）。

#### 3.3.2 48 轮写放大对比（跨节点 NFSv4.2，`deltastream-nfs-e2e.ts`）

| 场景（48 轮） | 负载持久写入 | 总持久写入 | Compaction | 冷恢复内部耗时 | 完整性 / 行数 |
|---|---:|---:|---:|---:|---|
| 全量快照基线（49 次快照） | 309.51 MB | 315.41 MB | 0 | 90.58 ms | ok / 3704 |
| 内联 Snapshot-apply | 7.33 MB | 12.61 MB | **0** | 40.34 ms | ok / 3704 |
| `SnapshotApplyDatabase` 驱动 | 7.76 MB | 13.66 MB | **0** | 48.41 ms | ok / 3704 |
| 驱动崩溃变体 | 7.84 MB | 13.74 MB | **0** | 78.60 ms（重放 1 patch / 10 页 / 40,960 B） | ok / 3707 |

SnapshotApply 逻辑负载写放大 5.89×（内联）/ 6.24×（驱动），相对全量快照约少 25× 持久字节；剩余写放大来自 patch-ahead 日志 + 原地应用两段页字节（约 2× 变更页）。压缩为空的效果来自去掉不可变 shard + delta 链 + compaction 布局。

#### 3.3.3 NFSv3 对照

- 同一 k3s 跨节点环境启用 NFSv3（`vers=3,local_lock=none`，服务端 `no_auth_nlm,insecure`，`rpcinfo` 可见 NLM）：SnapshotApply 同步门面 **597.7 turns/s**（同次 v3 原版 28.8 的 20.8×），state 冷恢复 28.50 ms，`patch_apply` avg 9.20 ms，5 库 `integrity_check=ok`、compaction 0。
- v3 吞吐约为 v4.2 的 63%（597.7 vs 948.1）；v3 元数据/锁 RPC 延迟更高，启动与冷恢复均更慢。
- NLM 锁验证：同 Pod 双进程 `BEGIN IMMEDIATE` 竞争可达 20 s 持锁 + 第二进程 `database is locked`；跨节点与服务端重启/锁回收尚未验证（H22）。
- 生产 NAS 选择：优先 NFSv4.1/4.2（内建锁、性能更好）；只有 v3 时需确认 `nlockmgr` 动态端口可达，挂载显式 `vers=3,local_lock=none`，禁止使用 `nolock`/`local_lock=all` 绕过锁。

#### 3.3.4 RPO 与数据保证（按形态区分）

| 形态 | 进程崩溃（`kill -9`） | Pod/节点丢失或 `emptyDir` 清空 | 断电/存储故障 |
|---|---|---|---|
| 本地热库 `WAL+NORMAL` + 250 ms 全量快照 sidecar（形态 A / 1+1+1 组合） | 0 ms（已验证 5/5 轮） | 丢最后一份已发布快照之后的写入；RPO ≈ 250 ms + 单轮拷贝（中位上界约 305 ms，最坏观测约 370 ms）；最后快照 `integrity_check=ok` | 未测；`synchronous=NORMAL` 断电可能丢最近提交 |
| 同步 SnapshotApply（本地热库 + 页级 patch 到 PVC） | 本地 WAL+NORMAL 的进程崩溃保证由 SQLite 经典测试覆盖（5/5 轮 0 ms）；SnapshotApply 侧验证的是模拟崩溃（patch-ahead 写入后、apply/state 推进前中断）后的 pending patch 重放与 `integrity_check=ok`；SnapshotApply 真实 `kill -9` 未单独注入 | 丢未写出/未 flush 的 patch 窗口，界为 `delta_flush_interval_ms`（默认 50 ms 级，与写入节奏相关；实测 120 turn 只产生 4 个 patch）；已写 patch 在启动时重放 | 未测 |

通用硬约束（`docs/zh-CN/data-guarantees.md`、README）：

- 必须单写者：`replicas: 1` + `strategy: Recreate`（禁止 RollingUpdate/双 Pod 挂同一 PVC）；两个独立 NFS 客户端并发写同一 DELETE 库已观测 `disk I/O error`（2/200），WAL 库第二客户端在 `PRAGMA journal_mode=WAL` 直接失败。
- `EXCLUSIVE` 要求每库单连接，会阻塞其他连接/进程（含快照 sidecar）。
- `journal_cache` 仅单写者 PERSIST 有效；新进程在缓存生效前仍对每个库做一次真实探测。
- 断电（`dm-flakey`/虚机断电）、NFS 服务端重启、网络分区/跨主机故障切换未验证（H19/H22）。

### 3.4 当前工作区未提交改动（durableDbPath 相关）

> 以下为调研时 `D:\CODE\ai\sqlite-netvfs` 工作区的未提交状态，尚未发布为正式版本（HEAD 仍为 `30a4a46`，准备 v0.2.4）。

未提交改动包含：

- `durableDbPath` 选项：允许 SnapshotApply 把物化快照指向原生库文件（如 `state.db`，相对 `durableDir` 解析或绝对路径），而不是固定 `snapshot.db`；
- 首次部署接管已有裸 SQLite 数据库：当 durable 文件存在而 `state.json` 缺失/无效时，校验 SQLite 头与页大小，恢复或清理原生遗留的 `-wal`/`-shm`/`-journal`，生成 `seq: 0` 状态并走正常冷恢复，避免被 `localPath` 覆盖；存在 pending patch 且缺有效 `state.json` 时拒绝自动接管（`ERR_DURABLE_ORPHAN_PATCHES`）；
- 快照/持久层身份校验（SQLite header change counter、header SHA-256、stat 身份）、durable sidecar 自愈、租约自愈/损坏处理、切回原生写者的 clean handoff 检查（`inspectSnapshotApplyHandoff`/`assertCleanSnapshotApplyHandoff`）、本地对齐标记 schema 2；
- 对应单测（`test/snapshot-apply.test.ts`、`test/snapshot-apply-sync.test.ts`）与中英文 README 更新。

该改动对 9.9 迁移有直接价值：现有 PVC 上已经存在的原生 `state.db` 可以被原位接管，无需先重命名成 `snapshot.db`；切回原生 9.9 写者前也有显式的 handoff 校验。正式采用前需要以 sqlite-netvfs 仓库的提交与测试结果为准。

---

## 4. 对 9.9 的映射：能优化什么、限制在哪

### 4.1 瓶颈 → 方案映射

| 9.9 瓶颈 | sqlite-netvfs 对应机制 | 预期效果 | 当前证据级别 |
|---|---|---|---|
| NFS 上 DELETE rollback 的每事务提交路径 | 本地热库 `WAL+NORMAL` + 页级 patch 持久化；NFS 只接收 patch/snapshot 写入 | 提交离开 NFS；NFS 写次数从每事务降到每 flush 周期 | 合成负载实测 13.9×（同步 SnapshotApply）到 26×/31×（本地热库/sidecar）；9.9 真实二进制未测 |
| 多 worker/多连接导致的 rollback 锁竞争与 `busy_timeout` | 本地 WAL 支持同 Pod 多连接/多进程读写；持久层只保留一个 SnapshotApply 写者 owner | 消除 NFS 文件锁竞争；本地 WAL 读写并发正常 | 本地 WAL 已由经典测试/NFS 回环验证；9.9 多 worker 接入待实现 |
| 写入放大（每次全量快照） | 页级 patch + 原地 pwrite；无 shard/compaction | 48 轮持久写 12.61 MB vs 全量快照 315.41 MB；compaction 0 | 跨节点 k3s 实测 |
| 冷启动全量拷贝与 `quick_check` | 单文件快照拷贝 + 重放 pending patch + `quick_check`；干净 close 可跳过拷贝 | state 2 MB 冷恢复 23.25 ms；大库 O(库大小) 仍是瓶颈 | 跨节点实测；大库未测 |
| 直连 NFS（暂不能改架构时） | `PERSIST+FULL`（约 0.64×）、`+EXCLUSIVE+journal_cache`（约 1.3×）、驱动组提交（约 5.8×）、全优化（约 7.5×） | 组提交是主要收益；`netvfs.so`/`journal_cache` 收益有限且有单写者/单连接限制 | 跨节点 k3s 实测；需改 9.9 写入调用点或策略 |
| worker isolate 内存/启动开销（#169797） | 无对应能力 | 不解决 | issue 实测；需单独做 worker 治理 |

### 4.2 接入 9.9 的关键约束

1. **每库单写者 owner**：每个 `durableDir` 同一时刻只允许一个 `SnapshotApplySyncDatabase` 写者实例（租约 `owner.json`/`leases/`，冲突抛 `ERR_LEASE_HELD`）。9.9 的 state 库与每个 agent 库分别需要一个 owner，且 owner 必须是唯一的写连接持有者。
2. **多 worker 读路径**：read worker、`openclaw-state-read.worker`、`session-transcript.worker`、`sqlite-readonly-location.worker` 只读子进程需要改为打开 Pod 本地热库（同一 `/hot` 路径），或把读请求路由回 owner。让它们直接打开 PVC 上的 `snapshot.db` 会读到滞后页并触发 NFS 锁问题。
3. **读取放置与本地 WAL**：本地 WAL 支持多连接/多进程只读，但 `wal_autocheckpoint=0` 下读连接会阻止 WAL 清理；需要结合 `local_storage_limit_bytes` 与 checkpoint/flush 策略做背压，避免本地盘被 WAL 撑满（`ERR_LOCAL_STORAGE_LIMIT`）。
4. **主线程定时器**：同步门面的后台 patch 定时器在主线程执行，k3s 实测每次 `patch_apply` 均值约 6 ms（4 次，p95 6.626 ms）；若 9.9 owner 放在 broker worker，则阻塞的是该 worker 而非 Gateway 主线程，但仍会延迟该 worker 的其他请求；完全消除需要 worker thread/独立 sidecar（当前未实现，H18）。
5. **`EXCLUSIVE` 不适用**：9.9 同库多连接，`lockingMode` 保持默认 `NORMAL`；`journal_cache` 只对 PERSIST 单写者有意义，SnapshotApply 本地热库为 WAL，不涉及。
6. **9.9 的 NFS 策略与热路径分工**：热库位于本地文件系统时，9.9 的 `resolvePathJournalPolicy` 走本地策略（WAL），`sqlite-wal.ts` 的 NFS rollback 分支不触发；PVC 上的 `snapshot.db` 由 SnapshotApply 用普通文件 `pwrite + ftruncate + fsync + rename` 维护，不由 SQLite 对 NFS 文件开连接，因此不需要改 9.9 的 NFS journal 策略，也不受缺少 `OPENCLAW_SQLITE_JOURNAL_MODE` 的限制。
7. **文件身份校验**：9.9 在打开/维护路径使用 `statSync(..., { bigint: true })` 的 dev+ino 作为物理身份，并在 generation 变化时拒绝操作。SnapshotApply 在本地热库已存在时采用原地覆盖以保持 dev/ino 不变（`restoreInfo.local_identity_preserved`），文件缺失时才原子替换；接入时需验证 9.9 的物理身份检查与本地恢复路径兼容。
8. **9.9 自身维护/运维路径**：9.9 的 checkpoint、vacuum、auto-migration、`openclaw doctor`、CLI 离线访问等都可能直接打开数据库。需要统一约定：运行期写/维护由 owner 经 SnapshotApply 执行；`doctor`/CLI 必须停机并走 clean handoff（`inspectSnapshotApplyHandoff`）后再直接操作 durable 文件，否则会与租约/SnapshotApply 状态冲突。
9. **部署形态**：保持 `replicas: 1` + `strategy: Recreate`；Pod 重新调度时 `emptyDir` 热库丢失属预期，启动时从 durable 恢复；避免 RollingUpdate 期间新旧 Pod 同时挂载同一 durable 目录。
10. **schema/migration**：9.9 的 schema 迁移（state 19 / agent 24）需在真实 9.9 二进制下与 SnapshotApply 冷恢复/接管流程联合验证；`durableDbPath` 接管已有原生库会校验页大小/头并清理遗留 sidecar，仍需用真实 9.9 库文件做测试。

### 4.3 两种落地形态

**形态 A（低侵入，先验证）：本地热库 + 全量快照 sidecar**

- 做法：Pod 内 `/hot` 使用 `emptyDir`（或本地 PV）；把 9.9 的 state/agent 数据库路径配置到 `/hot`，9.9 自动按本地文件系统选择 `WAL+NORMAL`；initContainer 从 PVC 最新快照恢复；sidecar 按 250 ms 或更长周期对所有 `*.db` 逐个做 SQLite backup API → fsync → 原子 rename 到 PVC（参考 `D:\CODE\ai\sqlite-netvfs\examples\openclaw-migration\k8s\openclaw-local-hot-snapshot.yaml`，多 agent 库需扩展为循环所有库）。
- 优点：不改 9.9 源码；Pod 内多 worker/多连接在本地 WAL 下正常工作；立即消除 NFS 提交路径。
- 代价：RPO ≈ 快照周期 + 单轮拷贝；写放大随“库大小 × 快照频率”增长；多库需要分别快照并管理保留代数。
- 适合作为第一个预发 A/B 方案。

**形态 B（压 RPO/写放大）：SnapshotApply 单 owner 集成**

- 做法：为每个库选定唯一 owner（优先放在 worker，例如 state broker worker 或独立 DB worker），由 owner 打开 `openOpenClawSnapshotApplyDatabaseSync(localPath, durableDir, opts)`；其他 worker/只读子进程以只读方式打开同一本地热库或经 owner 路由；`durableDbPath` 可接管已有 `state.db`。
- 优点：RPO 从 250 ms + 单轮降到 patch flush 窗口；持久写入约 1/25 全量快照；无 compaction；`quick_check`/重放机制完整。
- 代价：需要修改 9.9 的数据库打开与生命周期接入；owner 的 patch timer 占用其线程约 6 ms/次；需要覆盖 9.9 维护路径、doctor/CLI、迁移与 handoff。

---

## 5. 高密度下的收益与新瓶颈

### 5.1 收益

- 节点 NFS 客户端与服务端上的提交相关元数据 RPC、锁操作与同步写次数大幅减少：每个写事务不再触发 NFS 提交，NFS 只承接周期性 patch flush 或全量快照。
- Pod 内多 worker 的读写主要落本地盘，rollback 锁竞争从 NFS 路径移走。
- 本地热库下 turn 路径稳定在亚毫秒级（合成负载 turn p50 0.133 ms；warm 历史读取 p50 0.099 ms）。

### 5.2 压力转移与容量边界

| 新瓶颈 | 机制 | 建议措施 |
|---|---|---|
| 节点本地盘容量与 IOPS | 每个 Pod 的 `/hot` 需容纳热库 + WAL + patch 缓冲 + runtime-ops 统计库；几十个 Pod 共享节点本地盘 | 设置 emptyDir `sizeLimit`、`local_storage_limit_bytes`（A1 示例 192 MB）；按库大小与 agent 数量做容量规划 |
| 冷恢复 NFS 读风暴 | 每个库整文件拷贝 + `quick_check`，O(库大小)；Rolling 重启/驱逐时几十个 Pod 集中读 PVC | Recreate 分批更新；启动限流/错峰；监控 NFS 读带宽；大库需评估按需页/分片索引层（仓库 `docs/runtime-ops-and-index-layer.md` 设计，未构建验证） |
| patch flush 同步写尖刺 | 每个 Pod 的多个库按 flush 周期向 PVC 写 patch + `fsync` | 调大 `delta_flush_interval_ms` 或打散各库/各 Pod 的 flush 相位；权衡 RPO；监控 NFS 写 ops/延迟 |
| 本地 WAL 增长 | `wal_autocheckpoint=0`，只读连接延续 WAL 生命周期 | 观察 `db.stats()` 的 usage/backpressure；把 `local_storage_limit_bytes` 与 flush/checkpoint 策略纳入容量告警 |
| 9.9 worker 内存/CPU | issue #169797：单 CPU 峰值 1.8 GB、稳态 1.15 GB；高密度节点上每 Pod 固定开销放大 | 单独推进 worker 治理（减少 pool/延迟启动/减少模块加载）与 Pod 资源限额；存储优化不能替代 |
| 单写者约束 | 租约/fencing 与 `replicas:1` + `Recreate` | 部署策略强制 Recreate；故障切换前确认旧 Pod 退出/租约逻辑；禁止两个 Pod 同时挂同一 durable 目录 |

### 5.3 数据点：单 Pod 冷启动与快照开销的量级

- 2.01 MB state 库冷恢复内部 23.25 ms，其中拷贝 15.72 ms、`quick_check` 4.88 ms、租约 3.59 ms（跨节点 NFSv4.2）；5 库总启动 253.69 ms（含统计库建表与行数校验）。
- 48 轮负载下 SnapshotApply 总持久写入 12.61–13.66 MB；全量快照 315.41 MB。
- 全量快照 sidecar 在 5 库上的单轮周期均值 34.6–76.6 ms / 最大 36.7–120.2 ms（1+1+1 组合）；这决定了形态 A 的 RPO 上界（约 305 ms 中位，370 ms 最坏观测）。
- 上述均为合成负载、800 会话规模；9.9 真实库更大或 agent 数量更多时，冷恢复与快照周期按库大小线性放大。

---

## 6. 推荐落地路径与验证

### 6.1 分阶段路线

1. **基线（真实 9.9，预发）**：在目标 k3s + NFS PVC 上部署真实 9.9，采集 NFS ops/字节/延迟、SQLite `busy` 错误、commit 延迟分布、Pod 启动耗时、worker 数量与内存；同时保留 9.9 原生 DELETE 配置作为对照组。
2. **形态 A（低侵入）A/B**：同一集群/负载下切换为 Pod 内 `/hot` 本地热库 + initContainer 恢复 + sidecar 全量快照；验证真实 9.9 的 state 库与全部 agent 库都被覆盖（侧车循环所有 `*.db`），检查 `integrity_check`、行数、启动时间、RPO、NFS 总 ops/字节与节点本地盘占用。
3. **形态 B（SnapshotApply）预研/集成**：选择 9.9 的一个 owner worker 接入 `SnapshotApplySyncDatabase`；把其他 worker/只读子进程指向本地热库或路由回 owner；验证 `durableDbPath` 接管、clean handoff、schema 迁移、`doctor`/CLI 离线流程与 9.9 物理身份检查。
4. **高密度与故障演练**：几十 Pod/节点并发压测（含多 agent 库），Recreate 分批滚动、`kill -9`、节点重启、NFS 服务端重启/网络分区、掉电模拟（`dm-flakey`/虚机断电）；记录 RPO、恢复时间、坏页与租约接管行为。

### 6.2 验证清单

- 数据正确性：每次恢复后 `PRAGMA integrity_check`/`quick_check`、关键行数（会话/消息/agent memory）、compaction 为 0；SnapshotApply 崩溃后 pending patch 重放结果一致。
- 性能与容量：NFS ops/字节/延迟（提交路径是否消失）、turn p50/p95、历史读取 p50、冷启动总耗时、本地盘峰值与限额、`patch_apply` 时长。
- 运行状态：worker 数/内存、`busy_timeout`/`database is locked` 次数、租约更换与 `ERR_FENCED` 事件。
- 故障：`kill -9` 数据零丢失边界、Pod 驱逐/重调度 RPO、升级窗口（Recreate）行为、NFS 抖动与重连、掉电（未测前不作为承诺）。
- 运维：`openclaw doctor`、schema 迁移、备份/回滚、clean handoff、旧快照清理策略。

---

## 7. 风险与未验证项

1. **合成负载 vs 真实 9.9（H12）**：sqlite-netvfs 全部数字来自 OpenClaw 形态合成负载（5 库、800 会话、120 turn），尚未运行真实 OpenClaw 2026.9.9 二进制、`openclaw doctor` 与 Gateway 全链路。
2. **无 9.9 + SnapshotApply 集成原型**：owner 选择、其他 worker 只读打开本地热库、只读子进程路径、9.9 维护 timer/迁移/物理身份检查与 SnapshotApply 的协同均未实现/验证。
3. **断电与存储故障**：SQLite/WAL 与既有形态的 `kill -9` 已覆盖；SnapshotApply 端到端仅验证了模拟崩溃/pending patch 重放，真实 `kill -9` 注入、掉电、NFS 服务端重启、网络分区、跨主机故障切换未验证；`synchronous=NORMAL` 下掉电可能丢失最近提交。
4. **大库冷启动**：冷恢复为整库拷贝，O(库大小)，且受本地盘容量限制；大库需评估按需页/分片索引层（尚未构建验证）。
5. **主线程定时器阻塞（H18）**：同步门面的 patch 应用在主线程，每次约 6 ms；worker thread/独立 sidecar 方案未实现。
6. **高密度聚合未测**：本次没有几十 Pod 同节点并发压测数据；节点 NFS 客户端、本地盘与 NFS 服务端容量需在目标环境实测。
7. **NFSv3 生产 NAS 缺口（H22）**：跨节点 NLM 锁竞争、网关 failover/锁回收、服务端重启未验证；仅有 v3 时需按 adoption-v2 §9.2 检查清单执行。
8. **运行方差**：直连 NFS 同环境 8 次运行基线范围 34.3–114.6 turns/s；同步 SnapshotApply 为单次运行；正式选型前需同环境多轮取中位区间。
9. **sqlite-netvfs 工作区状态**：`durableDbPath`、handoff/identity 自愈等改动在调研时尚未提交/发布，需以仓库后续提交与测试结果为准。
10. **9.9 自身 worker 开销**：issue #169797 的 isolate 数量/内存/启动延迟问题不由存储方案解决；高密度部署需要单独治理。

---

## 8. 参考资料与证据索引

### 8.1 OpenClaw v2026.9.9 源码与 issue

- 源码快照：`D:\tmp\oc999\repo-999`（tag `v2026.9.9`，commit `bcfc88812a35243893585dbeca87ca41b48272ca`；sparse clone）。
- 关键文件：
  - `src/infra/sqlite-wal.ts`（NFS/网络文件系统检测、`requireRollbackJournalMode` 强制 `journal_mode=DELETE`、连接 pragma、checkpoint 维护）
  - `src/infra/sqlite-worker-broker.ts`（`maxWorkers` 公式）
  - `src/state/openclaw-state-db-contract.ts`、`src/state/openclaw-agent-db-contract.ts`（schema 19 / 24、`OPENCLAW_SQLITE_BUSY_TIMEOUT_MS = 5_000`）
  - `src/state/openclaw-state-db-open.ts`、`src/state/openclaw-agent-db.ts`（`synchronous: "NORMAL"`）
  - `src/infra/sqlite-store.worker.ts`、`src/infra/sqlite-readonly-worker.ts`、`src/config/sessions/session-transcript.worker.ts`（worker/子进程访问形态）
  - `extensions/memory-core/src/memory/manager-embedding-ops.ts`（9.9 中仍为 #164624 修复前形态）
- issue/PR：
  - #169797：https://github.com/openclaw/openclaw/issues/169797 （单 CPU 2026.9.9 worker isolate 数量、内存、启动与首响应数据）
  - #164624：https://github.com/openclaw/openclaw/pull/164624 （rollback journal agent DB 的 `database is locked` 修复；2026-10-05 合入 main，未进入 v2026.9.9 tag；merge commit `6272c4760b9d0d540514a899f7302e05f4cfcf77`）
  - #177287：https://github.com/openclaw/openclaw/issues/177287 （`OPENCLAW_SQLITE_JOURNAL_MODE` 提案；2026-10-19 建立，2026-11-18 NOT_PLANNED 关闭）
- 仓库内引用：`docs/reference/database-schemas/worker-access.md`（运行期数据库访问归属 worker）、`docs/reference/database-schemas/worker-access-inventory.md`。

### 8.2 sqlite-netvfs 仓库文档与结果

- 仓库：`D:\CODE\ai\sqlite-netvfs`（HEAD `30a4a46`；调研时工作区含未提交 `durableDbPath` 相关改动）。
- 文档：
  - `README.zh-CN.md`（能力分层、限制、1+1+1 结果）
  - `drivers/ts-sqlite/README.zh-CN.md`（驱动选项、SnapshotApply 布局/选项/约束、跨节点 E2E 结果）
  - `docs/zh-CN/validation-report.md`（§12 跨节点 NFSv4.2 8 次运行、§15 DeltaStream/SnapshotApply、§16 NFSv3 与 NLM、§17 metrics）
  - `docs/zh-CN/sqlite-netvfs-adoption-validation-v2.md`（v2.1 接入/验证：A1 推荐配置、H1–H22、上生产前缺口、复现命令）
  - `docs/zh-CN/data-guarantees.md`（RPO、已验证/未验证数据保证、单写者/多客户端风险）
  - `docs/zh-CN/pvc-guide.md`、`docs/zh-CN/migration-runbook.md`、`docs/zh-CN/adoption-guide.md`
  - `docs/runtime-ops-and-index-layer.md`（按需页/分片索引层设计，未构建验证）
- 关键代码：
  - `drivers/ts-sqlite/src/openclaw-adapter.ts`（`openOpenClawDatabaseSync`、`openOpenClawGroupCommitDatabase`、`openOpenClawSnapshotApplyDatabaseSync`、`durableDbPath`）
  - `drivers/ts-sqlite/src/deltastream/snapshot-apply.ts`、`snapshot-apply-sync.ts`（协议、租约/fencing、冷恢复、handoff/identity、定时器）
  - `drivers/ts-sqlite/src/group-commit.ts`、`src/openclaw-adapter.ts` 策略应用、`src/deltastream/runtime-ops.ts`
- 基准与结果：
  - `drivers/ts-sqlite/bench/results/openclaw-e2e-k3s-crossnode-nfs-opt1.json` … `-opt8.json`（§12 8 次运行）
  - `drivers/ts-sqlite/bench/results/openclaw-snapshot-apply-sync-k3s-crossnode-nfs.json`（§15.3 同步门面 948.1 turns/s）
  - `drivers/ts-sqlite/bench/results/openclaw-deltastream-k3s-crossnode-nfs.json`（§15.1/15.2 48 轮写放大）
  - `drivers/ts-sqlite/bench/results/openclaw-e2e-k3s-nfsv3-pvc.json`、`openclaw-deltastream-k3s-nfsv3-pvc.json`（§16 NFSv3）
  - `drivers/ts-sqlite/bench/results/openclaw-snapshot-apply-driver-runtime-ops.json`、`-cold-runtime-ops.json`、`-crash-cold-runtime-ops.json`
- 示例：
  - `examples/openclaw-migration/k8s/openclaw-local-hot-snapshot.yaml`（emptyDir 热库 + initContainer 恢复 + 250 ms 全量快照 sidecar）
  - `examples/openclaw-migration/k8s/openclaw-rwx-nfs-single-writer.yaml`（RWX NFS 单写者直连）
  - `examples/openclaw-migration/k8s/openclaw-rwo-block.yaml`（RWO 块设备）
  - `examples/openclaw-migration/README.md`（迁移与接入示例、RPO/限制说明）

### 8.3 本仓库相关文档

- [`openclaw-sqlite-hot-nfs-s3-io-optimization-design.md`](./openclaw-sqlite-hot-nfs-s3-io-optimization-design.md)：OpenClaw 新版本 SQLite 在 NFS PVC / S3 上的旧版本地热层设计方案与实测（NFS Lab 单行提交 5.853 ms vs 本地 0.011 ms；形态 A/B/C 路线；高密度 L3 聚合设计）。
- [`workerd-and-similar-oss-sqlite-nonlocal-pvc-io-optimization.md`](./workerd-and-similar-oss-sqlite-nonlocal-pvc-io-optimization.md)：同类项目 SQLite 非本地 PVC I/O 优化调研。
- [`agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md`](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)：高密度 Agent 沙箱工作区存储与 SQLite 组提交设计。
- [`rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md`](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)：存储一致性与 NFS/iSCSI 抽象。
- [`agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md`](./agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md)：沙箱持久化原型与 LayerFS 评估。
