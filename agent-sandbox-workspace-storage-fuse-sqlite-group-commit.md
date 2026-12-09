# 高密度 Agent 沙箱工作区存储设计：FUSE、SQLite 元数据、组提交与 S3/NFS 副本

> 文档版本: v1.0
> 日期: 2026-12-09
> 状态: 设计稿，未实现
> 范围: 借鉴 crab、open-orange、liustack/sqlite 的本地状态与副本机制，设计面向 OpenSandbox 类容器沙箱的 FUSE 工作区存储；覆盖冷热分层、写攒批、大文件异步写穿、S3/NFS 持久化与高密度部署
> 证据: 阅读三个参考项目的源码与设计文档；核对 OpenSandbox 现有卷、池化与 S3 同步实现；未做性能实测，容量数字为量级估算
> 关联: [crabtalk/crab](https://github.com/crabtalk/crab)、[rivet-dev/open-orange](https://github.com/rivet-dev/open-orange)、[liustack/sqlite](https://github.com/liustack/sqlite)、[OpenSandbox](https://github.com/alibaba/OpenSandbox)

---

## 0. 结论

可以借鉴，但要借的是三类机制，不是 SQLite 这个具体基座：

1. **本地元数据索引**：每个工作区一个本地 SQLite，存命名空间、文件到 chunk 的映射、冷热统计和提交状态；文件内容不进 SQLite。
2. **提交批处理**：把多个 `write/create/rename/unlink` 合并成一个提交组，小文件打包，元数据走一次 journal + manifest 提交。
3. **异步副本**：本地 journal 和 pack 先落盘，后台复制到 S3/NFS；manifest 是提交点；崩溃后按 journal 重放，校验和不通过不切换。

面向 OpenSandbox，建议做可插拔 provider，按两条路线推进：

- **稳定基线**：本地 XFS（project quota）+ 异步 pack 提交；或 JuiceFS 共享挂载 + 本地缓存 + writeback + 目录 quota。前者性能最好，后者成熟度最高。
- **自研数据面**：FUSE + 本地元数据 + 提交引擎，差异化放在冷热预取、写攒批、大文件流式写穿。高密度部署必须采用“节点分片 + 每分片一个 FUSE 挂载 + 每工作区一个 actor”，避免每沙箱一个进程或挂载。

高密度场景下，Cloudflare Durable Object（DO）/workerd 值得照搬的是**actor 模型、单写者、提交门控、空闲休眠**；不值得照搬的是“所有状态都放 SQLite”和“GB 级单对象”。工作区要把元数据和文件数据分开。

---

## 1. 问题与约束

### 1.1 Agent 工作负载特征

| 特征 | 表现 | 对存储的要求 |
|---|---|---|
| 小文件多 | 源码、配置、`node_modules`、`.git`、缓存 | 低元数据延迟；小文件打包；避免每文件一次远端请求 |
| 写突发 | `npm install`、`git checkout`、解压、编译 | 本地写；写合并；批量提交 |
| 启动敏感 | 沙箱冷启动、池化分配、任务开始 | 启动热集预取；元数据先就绪；渐进 ready |
| 大文件 | 数据集、模型、日志、构建产物 | 分块/多段上传；异步写穿；避免整文件 copy-up |
| 高密度 | 单节点几百到上千工作区 | 多路复用；分片；配额；缓存淘汰；故障隔离 |
| 多租户 | 不同用户/任务共享节点 | 目录级隔离；凭证隔离；配额硬限 |
| 会话性 | 单写者、暂停/恢复、跨节点迁移 | 租约 + fencing；manifest 提交；恢复重放 |

### 1.2 现有 OpenSandbox 路径的缺口

现有实现以本地 `emptyDir` 加 S3 同步中间件为主：应用写 `/workspace`，任务结束或 `postStop` 时同步到 S3；池化模式通过 `/shared-workspace` 共享。这个路径简单稳定，但有四个缺口：

- 启动要全量恢复，大工作区慢；无法按需读取远端文件。
- 小文件同步按文件扫描/上传，S3 请求放大。
- 本地卷缺少硬配额时，单个工作区可能写满节点。
- 没有提交组和 fencing，跨节点恢复依赖最后一次同步的完整度。

FUSE 数据面要解决的是“懒加载 + 本地写 + 批量提交 + 可恢复副本”，同时不能把单节点密度拖垮。

### 1.3 设计目标与非目标

**目标：**

- 本地写路径接近原生文件系统；小文件元数据操作走本地索引。
- 远端只读数据按需拉取；启动热集优先预取。
- 多个写操作合并提交；小文件打包；大文件边写边传。
- S3 或 NFS 作为持久化后端；manifest 原子提交；崩溃可恢复。
- 单工作区单写者；租约和 fencing 防止双写。
- 单节点 500–1000 工作区、活跃 10–30% 的密度目标。

**非目标：**

- 不实现多写者分布式 POSIX 文件系统。
- 不把文件内容存进 SQLite BLOB。
- 不替代镜像/rootfs 的按需加载（EROFS/Nydus 负责）。
- 不承诺跨节点文件锁、分布式事务或强一致共享写。

---

## 2. 参考项目拆解

先校准三个项目的实际形态：它们优化的是数据库页、事务和复制，不是文件内容缓存。可迁移的是并发模型、提交语义和副本协议。

### 2.1 crab：每服务一个 SQLite 状态库

`crab` 的 `berm` 运行时给每个服务一个独立 SQLite 数据库，关键机制包括：

- 一个写连接 + 串行写队列；读走只读连接池，读事务看到固定快照。
- WAL 模式、`synchronous=NORMAL`、`busy_timeout`、prepared statement 缓存。
- 用 `max_page_count` 给单库设容量上限，写入超限返回 `SQLITE_FULL`。
- 空闲写连接按 LRU 驱逐；读连接也有有界缓存。
- 提供 `backup` 导出，便于迁移/备份。

**可借：** 每工作区一个元数据 DB；单写多读；页数/字节上限做本地配额；空闲 DB 驱逐；prepared statement 缓存。

**不可借：** 它是服务状态库，不处理大文件，也没有远端副本协议。

### 2.2 open-orange：Durable Object 的 SQLite + S3

`open-orange` 把 Cloudflare Durable Object 跑在 Rivet Actor 上：

- 每个 DO 一个 SQLite；同一 JS turn 内的写入一起提交；changed pages 有上限。
- commit ticket / output gate：写未持久化前不返回响应；请求按 actor 串行。
- 状态最终落到 S3；本地 SQLite 页缓存是热层。
- DO 可休眠，请求到来时唤醒。

**可借：** 单写者 actor；提交组；`fsync/close` 作为 output gate；元数据按组提交；本地热、远端冷。

**不可借：** DO 的状态是行/KV，工作区是文件树；DO 的单对象存储是 GB 级，不能装几十 GB 工作区。

### 2.3 liustack/sqlite：组提交 + S3 副本

`liustack/sqlite` 是一个 Go SQLite 驱动，核心是两件事：

- **组提交**：多个 goroutine 的 autocommit 写合并到一个事务，最多 256 条；一条语句要么拿到自己的结果，要么回到队列，不重复执行；批次失败时其他语句返回 `SQLITE_ABORT_ROLLBACK`，由调用方决定是否重试。
- **S3 副本**：提交先复制到本地 staging 目录，后台按 `SyncInterval` 上传；快照 + 增量文件；每个文件校验和；恢复时逐文件校验并跑 `integrity_check`；条件写防止第二个 replicator；`Sync` 提供“已到远端”的屏障；RPO 约 1 秒。

**可借：** 提交组合并；本地 staging；异步上传；快照 + 增量；校验和；条件写；单 replicator；`Sync` 屏障；staging 上限与背压。

**不可借：** 它复制 SQLite 页；FUSE 应复制逻辑 journal + 数据 pack，避免和 SQLite 页格式耦合。

### 2.4 机制映射

| 参考机制 | FUSE 工作区里的对应物 |
|---|---|
| 每服务 SQLite | 每工作区元数据 SQLite |
| 单写队列 | 每工作区 actor 的元数据写队列 |
| WAL + 事务 | 元数据 journal + 提交组事务 |
| `max_page_count` | 元数据页数/字节上限；数据侧 XFS project quota |
| DO 的 turn 提交 | 提交组：200ms 空闲 / 1s 上限 / 64MiB / `fsync` |
| output gate | `fsync`/关键元数据操作的提交屏障 |
| changed pages 上传 | journal + pack 上传；manifest 指针切换 |
| DO hibernation | 暂停沙箱卸载 FUSE；运行中空闲清用户态缓存 |
| 单 replicator | 每工作区 lease + epoch 的单一提交者 |

---

## 3. 总体架构

### 3.1 组件

```text
┌──────────────────── Pod ────────────────────┐
│ app / task-executor                         │
│   /workspace  ← bind mount 或 FUSE           │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│ 节点 workspace 守护进程（按分片部署）         │
│  ├─ 视图层：FUSE lower / 全 FUSE / overlay   │
│  ├─ 元数据层：每工作区 SQLite + 节点 catalog │
│  ├─ 数据层：本地 chunk cache + pack builder  │
│  ├─ 提交层：group commit + journal + manifest│
│  ├─ 冷热层：访问统计 + hot manifest + 预取   │
│  └─ 后端适配：S3 / NFS / 本地                │
└──────────────────┬──────────────────────────┘
                   │ 异步
        S3 / NFS PVC / 本地 NVMe
```

### 3.2 两种数据面

**模式 A：FUSE 只读 lower + 本地 XFS upper + overlay（写性能优先）**

- FUSE 只暴露只读快照，负责 `lookup/getattr/readdir/open/read` 和按需 range GET。
- 每个工作区一个本地 XFS upper，写直接落本地；overlay 合并 lower/upper。
- 提交代理用 fanotify 跟踪 upper 的变更，用 XFS reflink（`FICLONE`）做一致性快照后打包。
- 优点：写路径不经过 FUSE；cgroup I/O 记账落在业务容器；FUSE 实现简单。
- 代价：每工作区一个 overlay 挂载；大文件首次写会 copy-up，需要 `metacopy=on` 或 reflink 规避。

**模式 B：全 FUSE 读写（控制力优先）**

- FUSE 拦截 `write/create/rename/unlink`，本地 chunk cache + dirty extent；`FUSE_CAP_WRITEBACK_CACHE` 让内核合并小写。
- 每工作区一个逻辑 actor；元数据写串行，读并发；提交组在 actor 内完成。
- 优点：写区间、配额、提交组、冷热统计都能精确控制；大文件可以边写边 multipart。
- 代价：每次写经过用户态；FUSE daemon 的 I/O 不计入业务容器 cgroup；POSIX 语义要逐项补齐。

**选择建议：**

- 高密度节点默认用模式 B 的“单挂载多工作区”，因为模式 A 的每工作区 overlay 挂载会成为密度瓶颈。
- 写吞吐敏感的活跃工作区可以用模式 A；只给活跃集建 overlay，暂停/空闲工作区卸载。
- 两种模式共用元数据、提交、预取和后端适配；视图层可替换。

### 3.3 高密度拓扑：分片 + 单挂载多工作区

```text
节点
├─ shard-0: 守护进程 + FUSE 挂载 /fuse/shard-0
│    ├─ ws-a → bind mount → pod A /workspace
│    ├─ ws-b → bind mount → pod B /workspace
│    └─ ...
├─ shard-1: 守护进程 + FUSE 挂载 /fuse/shard-1
├─ shard-2 ...
└─ shard-3 ...
```

- 每节点 4–8 个分片，每分片 100–250 个工作区。
- 每分片一个 FUSE 连接、一个线程池、一个 fanotify mark、一个 S3 连接池。
- 工作区在 FUSE 里是子目录；节点代理把子目录 bind mount 到 Pod 的 `/workspace`。
- 分片同时是故障域：一个守护进程崩溃只影响 1/N 工作区；supervisor 重启、重放 journal、重挂载。
- 暂停/停止的工作区卸载 FUSE，释放内核 inode/dentry 缓存；恢复时重新挂载并预取热集。

---

## 4. 元数据设计

### 4.1 每工作区一个 SQLite

不建议用一个节点级大库承载所有工作区：SQLite 单写者会让所有工作区的元数据写串行化，且故障爆炸半径大。每工作区一个 DB，配合：

- 节点 catalog：一个小 DB，记录 `workspace_id → shard、db_path、project_id、lease、quota`；不在热路径。
- 元数据 DB 只存命名空间、chunk 映射、冷热统计、提交状态；文件内容在 pack/chunk。
- 活跃工作区打开 DB；空闲关闭；`PRAGMA cache_size=-2048` 起步（约 2MiB）。
- WAL 模式、`synchronous=NORMAL`（元数据 journal 另做 fsync）、`busy_timeout`、prepared statement 缓存。
- 元数据 DB 的 `max_page_count` 或逻辑字节上限做本地配额。

### 4.2 表结构

```sql
inode(
  ino, path, parent, mode, uid, gid, size, mtime, ctime,
  content_id, nlink, symlink, xattrs
)
chunk(
  content_id, off, len, chunk_id, pack_id
)
heat(
  ino, atime, count, startup, priority, last_session
)
dirty(
  path, kind, version, queued_at
)
commit_group(
  id, epoch, base_manifest, journal_key, state, created_at
)
```

- `content_id` 是文件内容版本；同一文件改写生成新 `content_id`，旧版本由 GC 回收。
- `chunk` 记录内容到 chunk/pack 的映射；大文件按固定 chunk 切分，小文件可以整文件一个 chunk。
- `heat` 支撑冷热预取；`dirty` 是提交队列；`commit_group` 是恢复点。

### 4.3 元数据操作

- `lookup/getattr/readdir`：查 SQLite；目录项和负项缓存；`readdirplus` 一次返回属性。
- `create/mkdir/rename/unlink/setattr`：进每工作区写队列；提交组内合并。
- `rename` 只改元数据；`unlink` 记 tombstone，数据 pack 由 GC 回收。
- `statfs` 返回本地配额（XFS project quota）和逻辑用量。
- 读事务用 WAL 快照，不阻塞写；写事务单写者。

### 4.4 元数据引擎可替换

SQLite 是默认实现，不是硬依赖。放在 `MetaStore` 接口后面：

| 引擎 | 优点 | 代价 | 适用 |
|---|---|---|---|
| SQLite WAL | 成熟、事务、SQL、快照/备份、单写组提交 | 单写、页级写放大、checkpoint | 默认，百万级 inode |
| LMDB | mmap、低延迟、MVCC 读 | map size/resize、写放大、无 SQL | 读多写少、元数据较小 |
| RocksDB | 高写入、LSM、可压缩 | compaction 尾延迟、内存 | 千万级 inode/高写入 |
| 追加日志 + 内存索引 | 最简单、顺序写快 | 恢复时间、内存成本 | 提交日志/临时索引 |
| Postgres/etcd/Redis | 共享、强一致 | 网络 RTT、运维 | 控制面，不进热路径 |

---

## 5. 提交协议

### 5.1 提交组

提交组是“一次逻辑提交”，不是“一次 S3 PUT”。触发条件：

- 200ms 空闲；
- 1s 上限；
- 64MiB 数据上限；
- `fsync` / 关键元数据操作；
- 文件 close（大文件可延迟）；
- 显式 commit / 卸载 / 退出。

### 5.2 流程

```text
write/create/rename/unlink
        │
        ▼
本地 upper 或 FUSE dirty extent
        │ fanotify / writeback / reflink 快照
        ▼
commit group
  1. 合并同一 inode 的写区间；丢弃 create+delete；解析 rename
  2. 小文件打包成 pack；大文件走 multipart 或 chunk object
  3. 本地 fsync pack；上传 S3/NFS（不可变 key + checksum）
  4. 追加 journal {epoch, base, ops, packs, checksums}；本地 fsync
  5. 上传 journal；条件写/版本号更新 current manifest
  6. 标记 clean；异步 GC 旧 pack
```

顺序必须是 **数据 pack → journal → manifest 指针**。manifest 是提交点；崩溃后从最新 manifest 加 journal 重放，孤儿 pack 由 GC 清理。

### 5.3 合并规则

- 同一文件在窗口内多次改写只保留最后一版。
- 相邻/重叠写区间合并；部分写按 chunk 对齐。
- `create` 后 `delete` 直接丢弃。
- `rename` 只记元数据，不搬数据。
- 小文件（例如 < 1MiB）打进同一个 pack；pack 内按内容哈希索引。
- 大文件不打包，走独立对象/分块。

### 5.4 fsync 语义

| 模式 | 行为 | RPO | 适用 |
|---|---|---|---|
| `local` | 本地 journal fsync 后返回，远端异步 | 约 1s–数秒 | 默认 |
| `remote` | 等 manifest 上传成功再返回 | 0 | 关键文件/严格工作区 |
| `none` | 只保证进程内可见 | 不保证 | 临时目录 |

POSIX 的 `write()` 不等待远端；`fsync()` 按工作区策略决定是否等 manifest；`close()` 默认只保证本地 durable 并入队，严格模式可等远端。

### 5.5 租约与 fencing

- 控制面给每个工作区一个 lease 和单调递增 `epoch`。
- 只有持有 lease 的节点可以提交；journal/manifest 带 epoch。
- 旧 epoch 的提交被拒绝；S3 条件写作为最后一道防线，NFS 用临时文件 + `rename`。
- 跨节点迁移时先停旧绑定、提交、释放 lease，再在新节点绑定；不允许双写者。

### 5.6 崩溃恢复

- 启动时读 `current.json`，拿到 snapshot + journal 列表。
- 校验每个 journal/pack 的 checksum；不通过则回退到上一个完整提交。
- 重放 journal 到元数据 DB；重建 dirty/cache 索引。
- 未完成 multipart 由 S3 lifecycle 清理；孤儿 pack 按引用计数 GC。
- 恢复过程幂等；重复提交用 `group_id` 去重。

### 5.7 高密度下的提交聚合

- 只有活跃工作区提交；空闲工作区零提交。
- 每分片一个提交调度器，限制并发上传、每租户带宽、S3 连接数。
- 可以把同一分片多个工作区的 journal 聚合到一个 S3 对象，每个工作区仍有独立 manifest 指针；用 per-entry checksum 和重试兜底。
- 提交率 ≈ 活跃工作区数 / 提交间隔；1000 工作区、20% 活跃、5 秒间隔 ≈ 40 次/秒，聚合后每分片约 10 次/秒。

---

## 6. 冷热分层与预取

### 6.1 热集定义

热集是“启动或首轮交互最可能访问的文件”，不是正确性依赖。判断错了只会多一次冷读，不会丢数据。前提是读路径经过 FUSE，能按需 fault；没有 FUSE 时，热集只能做恢复排序，不能做真正的按需拉取。

`hot.json` 示例：

```json
{
  "startup": ["package.json", "pnpm-lock.yaml", "src/", "tsconfig.json"],
  "hot_prefixes": ["src/", "config/"],
  "cold_prefixes": ["node_modules/", ".git/objects/", "dist/", ".cache/"],
  "max_prefetch_bytes": 268435456
}
```

来源按优先级：

1. **显式声明**：模板/工作区注解、entrypoint、包管理清单、任务执行器启动所需文件。
2. **历史访问**：上一次会话前 30 秒的访问 trace，按频率和最近时间做 EWMA，取 top-K。
3. **结构规则**：仓库根、源码目录、配置文件；默认排除缓存、构建产物、`.git/objects`。

### 6.2 预取策略

- 先取元数据快照，让 `lookup/readdir/stat` 立即可用；再取热数据。
- 启动集优先；小文件优先；超过阈值的文件只取首/尾块或完全懒加载。
- 节点级全局队列，限制并发 range GET；按工作区/租户做公平调度；请求合并。
- 每工作区有字节/时间预算；超时则进入 `active`，冷读继续按需。
- 缓存命中直接跳过；预取完成后校验内容哈希。

### 6.3 就绪阶段

```text
meta-ready  → 命名空间可见，readdir/stat 可用
hot-ready   → 启动集已取到或超时
active      → 任务执行器开始工作，冷读按需
```

池化模式在分配后执行 `meta-ready → hot-ready`；任务执行器等待 `hot-ready` 或超时。非池化模式可由 init container / native sidecar 的 startup probe 控制。

### 6.4 淘汰与反馈

- 热数据 pin 在本地 chunk cache；冷数据 LRU/2Q 淘汰。
- 会话结束把访问统计写回 `heat`，生成下一版 `hot.json`；可上报控制面做跨节点预取。
- 缓存按租户隔离或加盐哈希，避免跨租户去重的侧信道。
- rootfs/镜像层用 EROFS/Nydus 按需加载，不混入工作区热集。

---

## 7. 大文件异步写穿

### 7.1 阈值与布局

- 超过 32MiB 或检测到顺序写，进入大文件模式。
- 顺序写：单对象 multipart，part 8–16MiB；注意 10,000 part 上限，超过约 128GiB 改为多 chunk object。
- 随机写：按 chunk 脏位图重传对应 part；对象不可变，新版本提交后旧版本 GC。
- 小文件仍然打包；大文件不参与 pack，避免单个 pack 过大。

### 7.2 写路径

```text
write() → 本地 staging/chunk buffer
        → 满一个 part 就异步 multipart upload
        → 本地保留可读副本
close()/fsync() → 刷尾块 → complete multipart → 元数据提交
```

- `write()` 只落本地缓冲，不等待 S3。
- 后台上传与写并行；`fsync` 在 `remote` 模式等 complete，在 `local` 模式只保证本地 durable。
- 崩溃时未完成 multipart 由 lifecycle 清理；manifest 只引用已完成对象。
- 读未完成上传的文件时从本地 staging 读；上传完成后按缓存策略保留或淘汰。

### 7.3 NFS 后端

- 本地 staging + 后台 `copy_file_range`/顺序写；不要在 NFS 上做 SQLite。
- manifest 用临时文件 + `rename` 原子切换；pack 用 `O_EXCL` 创建。
- NFS 适合持久化，不适合作为 FUSE 热路径的 lower；热读走本地 chunk cache 或 S3 range GET。

---

## 8. 共享持久化布局

### 8.1 S3

```text
s3://bucket/ws/<workspace-id>/
  snapshots/<gen>/meta.db.zst
  journals/<gen>-<seq>.json.zst
  packs/<hash>.pack
  large/<content-id>/<part>
  current.json
```

- `current.json` 包含 `epoch`、`gen`、`snapshot`、`journals`、`checksum`。
- pack 用内容哈希命名，`If-None-Match: *` 或版本号避免覆盖；manifest 用条件写/版本号切换。
- 小文件 pack 减少 PUT；大文件 multipart；未完成上传用 lifecycle 清理。
- SSE-KMS/租户密钥加密；哈希按租户加盐。

### 8.2 NFS

```text
/remote/ws/<workspace-id>/
  snapshots/<gen>/meta.db.zst
  journals/<gen>-<seq>.json.zst
  packs/<hash>.pack
  large/<content-id>/<part>
  current.json
```

- `current.json` 临时文件 + `rename`；pack `O_EXCL`；读取端 close-to-open。
- 不要依赖 NFS 文件锁做互斥；用控制面 lease + fencing。
- 目录 quota 由 NFS 服务端提供；没有时用本地 project quota + 控制面预留 + 提交闸门。

### 8.3 GC 与保留

- manifest/snapshot 引用计数；零引用且超过 grace period 才删。
- 孤儿 multipart、孤儿 pack、过期 journal 定期清理。
- 快照/克隆共享 pack；克隆只复制元数据，数据按引用计数保留。
- 配额按逻辑字节/对象数/ino 统计；与后端物理副本开销分开。

---

## 9. 高密度与 DO/workerd 对比

### 9.1 Cloudflare DO/workerd 的模型

- 每个 DO 是一个单线程 actor；同一对象的请求串行，不同对象并行。
- 每个 DO 一个本地 SQLite；状态在回复前持久化；input gate 在事务期间排队新请求，output gate 在写持久化前不发送回复。
- 空闲 DO 可以 hibernation，释放内存；请求到来时透明唤醒。
- workerd 在一个进程里承载大量 isolate；密度来自“轻量 isolate + 多路复用 + 休眠”，不是每对象一个进程。
- DO 的单对象存储是 GB 级，适合状态、KV、小表；不适合几十 GB 的工作区。

### 9.2 映射

| DO/workerd | 高密度 FUSE 工作区 |
|---|---|
| 一个 DO | 一个工作区 actor |
| workerd 进程 | 节点级 workspace 守护进程 |
| 每 DO 一个 SQLite | 每工作区一个元数据 SQLite |
| DO 状态 | 元数据 + 本地 chunk cache；大文件数据放 pack/S3 |
| 事务/事件边界提交 | 提交组：合并多个写操作，一次 journal + manifest 提交 |
| output gate | `fsync`/关键元数据操作的提交屏障 |
| input gate | 每工作区串行队列；元数据写串行，读并发 |
| hibernation | 暂停沙箱卸载 FUSE；运行中空闲清用户态缓存 |
| isolate 级故障隔离 | 分片级故障隔离，4–8 分片限制爆炸半径 |

### 9.3 高密度五条杠杆

1. **分片多路复用**：4–8 个守护进程/挂载，每分片 100–250 工作区；不要每沙箱一个 FUSE 进程。
2. **单挂载多工作区**：工作区是 FUSE 子目录，bind mount 到 Pod；内核挂载数从 1000 降到 4–8。
3. **每工作区 actor**：单写者元数据队列；跨工作区并行；空闲关 DB、清缓存。
4. **暂停即卸载**：pause 时 flush → commit → 关 DB → 清缓存 → 卸载 FUSE；resume 时重挂载 + 热预取。这是最大的密度杠杆。
5. **按活跃集调度**：只有有写入的工作区提交；预取/提交/上传都有全局并发上限和租户公平。

### 9.4 与 DO 的关键差异

- DO 可以在被寻址的同时休眠；FUSE 挂载在沙箱运行期间不能透明卸载，否则应用看到 `ENOTCONN`。运行中空闲只能清用户态缓存，内核 inode/dentry 缓存受内存压力限制。
- DO 的故障隔离是 isolate 级；FUSE 是进程/分片级，需要靠分片和快速重启限制爆炸半径。
- DO 的状态小，密度可以很高；工作区有磁盘、页缓存、大文件，密度低一个量级。目标应设为 500–1000 工作区/节点、活跃 10–30%。

### 9.5 容量模型（起始估算）

| 资源 | 估算 | 说明 |
|---|---|---|
| 工作区总数 | 500–1000/节点 | 受本地磁盘、缓存、FUSE CPU 限制 |
| 分片数 | 4–8 | 每分片 100–250 工作区 |
| 活跃比例 | 10–30% | 池化 Agent 通常大量空闲 |
| 元数据缓存 | 活跃数 × 2MiB | 200 活跃 ≈ 400MiB；空闲关闭 DB |
| 数据缓存 | 100–300GiB/节点 | 每工作区 1–5GiB 上限，全局淘汰 |
| FUSE 线程 | 分片数 × 8 | 32–64 线程；网络等待用异步状态机 |
| 挂载数 | 分片数 + 活跃 overlay | 暂停工作区不挂载 |
| 提交率 | 活跃数 / 间隔 | 聚合 journal 后按分片摊薄 |
| 本地磁盘 | 配额总和 × 超卖比 | 2–4 倍超卖常见；85% watermark |
| 内存 | 守护进程 1–2GiB + 活跃元数据 + 页缓存 | 页缓存受全局内存压力 |

这些数字是设计起点，不是承诺；上线前用真实 Agent 负载压测校准。

---

## 10. OpenSandbox 集成

### 10.1 节点代理

- 每节点一个 DaemonSet（或按分片多个实例），管理本地 XFS（`prjquota`）、共享 NFS PVC（可选）、S3 客户端和 FUSE/overlay 挂载。
- 每工作区一个 project ID；`xfs_quota` 设 block/inode 硬限；超限返回 `EDQUOT`。
- 节点 catalog 记录工作区到分片/DB/租约/project ID 的映射。
- S3 凭证只在节点代理（IRSA/Workload Identity）；业务容器不挂凭证。

### 10.2 挂载注入

- 节点代理把工作区挂到 `/var/lib/opensandbox/mounts/<workspace-id>`，Pod 用 `hostPath` + `mountPropagation: HostToContainer` 接收。
- 现有 `volume_helper.py` 已支持 PVC/hostPath；`batchsandbox_provider.py` 的 pool 模式会拒绝请求里的 `volumes`，需要在 Pool 模板/内部卷中预留 hostPath 槽位，而不是走用户 volumes。
- 非池化模式可以用 sidecar：无特权同步 sidecar，或特权 mount sidecar；池化模式优先 hostPath 槽位。

### 10.3 生命周期

```text
create → binding → meta-ready → hot-ready → task-executor 取任务
delete/postStop → commit → unmount → GC → 释放 project ID
pause → commit → unmount → 释放缓存
resume → 重新挂载 → hot 预取 → active
```

- 任务执行器等待 `/workspace/.workspace/ready` 或 health 接口；不要假设普通 sidecar 一定先于应用就绪。
- 退出时优先 native sidecar（应用先退出、sidecar 后收尾）；旧版本用 `preStop` done 标记 + 超时。
- 现有 `/shared-workspace` + `postStop` 的 S3 同步中间件可以作为 fallback；新路径按模板 opt-in。

### 10.4 配额与安全

- 本地：XFS project quota；FUSE 模式叠加元数据计数配额。
- 控制面：租户预留 + 提交闸门；远端没有目录 quota 时仍能限制总量。
- 安全：节点代理特权运行，但只允许挂载专用槽位；校验 workspace ID；禁止用户可控 hostPath；seccomp、最小 capabilities、只读根文件系统；路径用 `openat2(RESOLVE_BENEATH)` 防逃逸。
- 跨租户去重加盐；加密密钥按租户隔离；审计 bind/commit/delete。

---

## 11. 方案对比

### 11.1 数据面

| 方案 | 小文件热路径 | 懒加载 | 目录配额 | 成熟度 | 结论 |
|---|---|---|---|---|---|
| 自研 FUSE + 本地索引 + S3/NFS pack | 高 | 支持 | 支持 | 中，需自研 | 需要冷热、攒批、写穿时选 |
| JuiceFS + 本地缓存 + writeback + 共享挂载 | 高 | 支持 | 支持 | 高 | 稳定优先的首选基线 |
| CubeFS | 高 | 支持 | 支持 | 中高 | 已有大规模分布式 FS 需求时 |
| SeaweedFS | 中高 | 支持 | 部分 | 中 | 轻量 S3/FUSE 备选，先验证 POSIX |
| CephFS | 中 | 支持 | 支持 | 很高 | 已有 Ceph 才用，不适合高密小文件热路径 |
| NFS PVC + 本地同步 Sidecar | 很高 | 不支持 | 本地项目配额 | 很高 | 默认稳定方案，中小工作区 |
| 本地 XFS + 项目配额 + pack 同步 | 最高 | 不支持 | 支持 | 很高 | 性能优先、无懒加载 |
| Longhorn/LocalPV | 低 | 不支持 | 卷级 | 高 | 不作为小文件工作区热路径 |
| Mountpoint S3 | 顺序读高 | 只读 | 无 | 高 | 只读数据集 |

### 11.2 选型建议

- **稳定优先、尽快上线**：JuiceFS 做数据面，外挂热集预取服务（`juicefs warmup` 或自定义 reader），配额用目录 quota，绑定/回收走 OpenSandbox 节点代理。它覆盖懒加载、本地缓存、S3/NFS、共享挂载，风险最低。
- **性能/差异化优先**：自研提交引擎，先做“本地 XFS + pack 同步”验证协议，再加 FUSE 单挂载多工作区，最后做暂停卸载和大文件写穿。
- **成本最低**：NFS PVC + 本地 XFS + 同步 sidecar；无 FUSE、无懒加载，热集只做恢复排序。
- **不建议**：把 CephFS、Mountpoint S3、Longhorn 作为这个场景的热路径；s3fs/goofys 也不适合热写。

---

## 12. 落地路线与验收

### 12.1 阶段

| 阶段 | 内容 | 估算 |
|---|---|---|
| 1. Trace/基准 | 真实 Agent 的文件大小分布、启动访问集、写突发、fsync 频率；定 pack/提交窗口/预取预算 | 1–2 周 |
| 2. 提交引擎 + 本地 XFS | manifest、pack、journal、S3/NFS、崩溃恢复；不引入 FUSE | 3–4 周 |
| 3. FUSE 单挂载多工作区 | 每分片一个挂载；actor 路由；懒加载；热预取 | 4–6 周 |
| 4. 暂停/恢复 + 大文件写穿 | 卸载/重挂载；multipart/chunk；配额；fencing | 3–4 周 |
| 5. OpenSandbox 节点代理 | project quota、Pool 槽位、生命周期、指标 | 3–4 周 |
| 6. 混沌与灰度 | kill -9、节点丢失、S3 超时、NFS 抖动、双写者、磁盘写满 | 2–3 周 |

### 12.2 验收指标

- 启动：`meta-ready`/`hot-ready` p99；冷读 p99；热集命中率。
- 写：小文件 create/stat/readdir 吞吐；提交组大小；`fsync` p99；每 GB S3 PUT 数。
- 可靠：RPO 延迟；恢复 p99；校验失败率；孤儿 pack 数。
- 密度：单节点 500–1000 工作区；活跃 10–30%；分片故障恢复时间。
- 隔离：配额超限行为；单工作区 I/O 不拖垮同节点其他工作区。

### 12.3 必测混沌

- 提交到一半 kill -9；manifest 切换前/后断电。
- S3 5xx/超时/限流；NFS 卡顿；本地磁盘写满。
- 两个节点同时绑定同一工作区（lease 过期/时钟漂移）。
- FUSE 守护进程崩溃/重启；Pod 看到 `EIO` 后的重试。
- 1000 工作区同时绑定时的预取风暴；fanotify 队列溢出。
- gVisor/Kata 下 FUSE 与 mount propagation 兼容性。

---

## 13. 风险

| 风险 | 说明 | 应对 |
|---|---|---|
| FUSE POSIX 缺口 | mmap、文件锁、xattr/ACL、硬链接、rename exchange | 定义支持子集；用 Agent 真实负载回归；不支持的操作明确返回 |
| Overlay copy-up | 大文件首次写整文件拷贝 | `metacopy=on`、reflink、或大文件走全 FUSE |
| cgroup I/O 记账 | FUSE daemon 的 I/O 不计入业务容器 | daemon 内按工作区限速；写路径尽量走本地 upper |
| 内核缓存 | FUSE inode/dentry、页缓存占用节点内存 | 活跃集限制；暂停卸载；`FUSE_NOTIFY_INVAL_INODE`；内存 watermark |
| S3 成本/延迟 | 小文件 PUT 放大；multipart 失败 | 打包；聚合 journal；lifecycle；重试/熔断 |
| NFS 锁/一致性 | NFS 文件锁不可靠；SQLite 不能放 NFS | 控制面 lease；manifest rename；元数据本地 |
| 多写者 | 同一工作区被两个节点绑定 | lease + epoch + fencing；旧提交拒绝 |
| 安全 | 特权 daemon、路径逃逸、跨租户去重 | 专用槽位；`openat2`；加盐/加密；最小权限 |
| 元数据规模 | 百万级 inode、千级 DB | 每工作区 DB；空闲关闭；千万级评估 RocksDB/LMDB |
| 预热判断错误 | 热集不准导致启动慢 | 预取是 advisory；冷读始终可用；超时降级 |
| 分片故障 | 一个 daemon 影响 100–250 工作区 | supervisor；快速重启；journal 重放；canary |
| gVisor/Kata | FUSE/挂载传播可能不支持 | 兼容性矩阵；不支持时退回同步 sidecar |

---

## 14. 最终建议

1. **控制面照搬 DO/workerd**：工作区 actor、单写者、input/output gate、提交组、空闲休眠、按对象配额。
2. **数据面不要照搬**：元数据放本地 SQLite，文件数据放 chunk/pack/S3；避免 GB 级单对象和页格式耦合。
3. **高密度靠四件事**：分片多路复用、每分片单 FUSE 挂载、暂停即卸载、按活跃集调度提交与预取。
4. **稳定优先的对照基线是 JuiceFS 共享挂载 + 外挂热集预取**；自研只在需要冷热、攒批、写穿差异化时投入。
5. **先做提交引擎，再做 FUSE**：本地 XFS + pack 同步可以先把 manifest、journal、GC、崩溃恢复、配额跑通，避免一开始就陷进 FUSE 语义。

一句话：**把工作区当 actor，把元数据当 SQLite，把数据当不可变 pack，把提交当组提交，把副本当异步 manifest 切换；密度靠分片和暂停卸载，不靠每沙箱一个 FUSE。**

---

## 附录：参考资料

- crab：<https://github.com/crabtalk/crab>
  - `berm/berm/src/database/writer.rs`：单写队列、WAL、`max_page_count`、空闲驱逐。
  - `berm/berm/src/readers.rs`：只读连接池。
  - `berm/host/src/state/store.rs`：宿主状态库。
- open-orange：<https://github.com/rivet-dev/open-orange>
  - `docs/architecture.mdx`：DO/Rivet/S3 架构。
  - `docs-internal/specs/open-orange.md`：SQLite 存储与提交模型。
- liustack/sqlite：<https://github.com/liustack/sqlite>
  - `docs/group-commit.md`：组提交规则与失败语义。
  - `docs/replication.md`：S3 副本、快照、恢复、条件写、RPO。
- OpenSandbox：<https://github.com/alibaba/OpenSandbox>
  - `server/opensandbox_server/services/k8s/volume_helper.py`：PVC/hostPath 卷。
  - `server/opensandbox_server/services/k8s/batchsandbox_provider.py`：池化模式卷限制。
  - `changes/pooled-session-s3-sync.md`：共享工作区与 S3 同步。
- JuiceFS：<https://juicefs.com/docs/community/>
- CubeFS：<https://github.com/cubefs/cubefs>
- SeaweedFS：<https://github.com/seaweedfs/seaweedfs>
- CephFS：<https://docs.ceph.com/en/latest/cephfs/>
- Mountpoint for Amazon S3：<https://github.com/awslabs/mountpoint-s3>
- Linux FUSE：<https://www.kernel.org/doc/html/latest/filesystems/fuse.html>
- OverlayFS：<https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html>
