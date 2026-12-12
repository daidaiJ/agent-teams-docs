# Agent 沙箱持久化方案原型拆解与 LayerFS 评估

> 文档版本: v1.0
> 日期: 2026-12-12
> 状态: 调研/设计评估，未实现
> 范围: 面向 OpenSandbox 类 Agent 沙箱的持久化与高密度重建；拆解参考文档中的方案原型，评估 LayerFS 的适用边界
> 证据: 阅读 LayerFS v2.0.0 文档与源码结构；核对 OpenSandbox pause/resume、fast-sandbox、OSEP-0015/0024；阅读两份参考文档；未做性能实测
> 关联: [LayerFS](https://github.com/Ephemeral-AI-Lab/layerfs)、[OpenSandbox](https://github.com/alibaba/OpenSandbox)、[高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)、[microVM 快照成本与持久化](./substrate-microvm-snapshot-cost-and-persistence-design.md)、[EROFS 按需拉取](./dsec-erofs-image-on-demand-pull-for-aio-sandbox.md)

---

## 0. 结论

1. **LayerFS 当前不适合作为 OpenSandbox 持久化的核心底座，也不适合承担高密度沙箱重建的主要开销。** 它保存的是工作区文件树，不保存 rootfs、进程、内存或设备状态；它在 Linux 沙箱路径上把 Workspace 读写全交给 FUSE，与参考文档强调的“内核 OverlayFS 承接热写、FUSE 只做只读 lowerdir 和后台收割”不一致。
2. **OpenSandbox 的重建成本要拆成两笔账**：rootfs/VM 运行时恢复（OCI image commit/push、Firecracker checkpoint/restore）和工作区数据恢复（`git clone`、`npm install`、依赖与缓存）。LayerFS 只能影响第二笔账的一部分。
3. **参考文档中的原型可以收敛为四条数据面路线**：P1 FUSE 全拦截 + 本地写回 + S3/NFS；P2 内核 OverlayFS 热路径 + FUSE/EROFS 只读 lowerdir + 增量收割；P3 EROFS/Nydus 按需块 + Git/包缓存优化；P4 LayerFS 现成内容寻址工作区。再加一条正交的 P5 高密度调度/生命周期原型（WarmPool + KEDA + 原子申领）。
4. **推荐目标架构是 P2 + P3**：P2 解决热写和小文件性能，P3 解决冷启动和只读依赖的按需加载；P1 适合作为 V0 原型或无法使用内核 OverlayFS 时的兜底；P0 现有 rootfs/VM 快照路径继续保留。
5. **LayerFS 的唯一明显契合点是数据模型**：内容定义分块、去重、Commit/Branch/Fork、增量历史，值得借鉴；但当前版本在 POSIX 完整性、掉电一致性、单写者扩展性、K8s/CSI 集成和多租户隔离上都不满足生产要求。若要做 PoC，应限定在“读多写少的工作区历史层”，不要进入 rootfs/VM 快照主路径。

---

## 1. 问题定义：重建成本到底花在哪里

### 1.1 成本分解

| 成本项 | 典型瓶颈 | 现有/可用的解法 |
|---|---|---|
| 调度与 Pod/VM 启动 | 调度、镜像拉取、Pod 创建、Firecracker 启动 | WarmPool、Fastlet、预拉镜像、模板/快照恢复（P5、P0） |
| rootfs 恢复 | 容器 rootfs 提交、OCI image push/pull、解包 | image-committer + OCI registry；Fast Sandbox checkpoint（P0） |
| 进程/内存恢复 | VM state、guest memory、运行时兼容性 | Firecracker vmstate/memory snapshot；QEMU vmstate（P0） |
| 工作区数据恢复 | `git clone`、`npm install`、`pip install`、解压、依赖树 | 本地 OverlayFS upper、FUSE 写回、EROFS 按需拉取、LayerFS（P1-P4） |
| 就绪与路由 | guest `/ping`、endpoint 发布、gateway 重试、客户端轮询 | 池化、readiness 优化、路由预热（P5） |

### 1.2 OpenSandbox 的两条现有基线

**Kubernetes Pod 路径（P0-A）**

- pause：`SandboxSnapshot` 驱动同节点 `image-committer` Job，通过 containerd API 把容器可写层提交成 OCI image，再 push 到 registry；随后释放 Pod/池位。
- resume：重写 BatchSandbox 模板镜像，重新拉取并创建 Pod，使用同一个 sandbox ID。
- 成本主要在 rootfs 提交、registry push/pull 和 Pod 重建；OSEP-0024 明确把 Pod 的 pause 描述为 **minutes-scale**，并因此把自动 pause/wake 限定在 fast-sandbox 路径。

**Fast Sandbox 路径（P0-B）**

- checkpoint 包含 rootfs、vmstate、memory 三部分，写入 S3 兼容的 content-addressed artifact store；节点侧用 XFS reflink 做私有 rootfs 副本，DART 做块级 P2P 分发。
- ACK 实测（2026-10-08，2GiB rootfs + 2GiB memory）：pause 约 60s，其中 artifact publish 约 45s；runtime restore 约 35ms，但 SDK resume 到 guest readiness 约 62s，主要耗在 endpoint/guest 可用性而不是存储拷贝。
- 模板/快照产物默认支持 `overlaybd` 编码，已经有块级分层和按需加载的基础。

**结论**：P0 是完整状态恢复的唯一路径，不能由工作区文件系统替代。LayerFS、P1、P2、P3 都只能优化“工作区数据”这一层。

---

## 2. 参考文档中的方案原型拆解

### 2.1 原型总览

| 编号 | 原型 | 核心思想 | 主要来源 | 适用阶段 |
|---|---|---|---|---|
| P0 | 现有 rootfs/VM 快照 | 完整保存 rootfs 或 VM 状态，重建时恢复 | OpenSandbox 现状 | 所有生产路径的基线 |
| P1 | FUSE 全拦截 + 本地写回 + S3/NFS | 应用写 FUSE，本地 NVMe 承接热数据，异步打包上传 | 参考文档 V0-V1 | 原型、单租户、边缘 |
| P2 | 内核 OverlayFS 热路径 + FUSE/EROFS lowerdir | 热写走内核 upperdir，FUSE/EROFS 只提供只读底座，后台收割增量 | 参考文档“复用 overlayfs” | 推荐目标架构 |
| P3 | EROFS/Nydus 按需块 + Git/包缓存 | 只读依赖按 64KB 块懒加载，Git/包管理器复用全局对象 | 参考文档 EROFS/Git 优化 | P2 的加速层 |
| P4 | LayerFS 现成方案 | FUSE 工作区 + 内容寻址 + Commit/Branch | 本次评估对象 | 窄场景/研究 |
| P5 | 高密度调度与生命周期 | WarmPool + 队列驱动扩缩 + 原子申领 + 安全缩容 | Agent Infra 学习路径 | 与 P1-P4 正交 |

演进关系可以这样看：P1 先解决“有没有工作区持久化”；P2 把热路径从 FUSE 移到内核 OverlayFS；P3 在 P2 的只读 lowerdir 上做按需块和 Git/包缓存；P4 是试图跳过自研数据面的现成方案；P5 决定这些层在哪个节点命中，以及沙箱如何安全地暂停、恢复和回收。P0 始终独立存在，负责 rootfs/VM 的完整状态恢复。

### 2.2 P1：FUSE 全拦截 + 本地 NVMe 写回 + S3/NFS 异步副本

**目标**：不改容器运行时，用 DaemonSet 提供工作区持久化；小文件本地热读写，大文件透传，后台异步复制到 S3/NFS。

```text
sandbox 进程
   │  open/read/write/rename/unlink
   ▼
FUSE 守护进程（每节点/每分片）
   ├── 本地 NVMe：upper/缓存 + journal
   ├── 元数据：SQLite/RocksDB（目录树、inode、chunk 映射、脏页状态）
   └── 后台提交：小文件打包 / 大文件 multipart
          │
          ▼
       S3 / NFS（manifest 为提交点）
```

**关键机制**

- 本地写回：热数据先落本地 NVMe，按阈值或时间窗口批量提交；`manifest` 作为原子提交点。
- 大文件旁路：累计写入超过阈值（如 64MB）后切换到 S3 multipart 或 NFS 直写，避免撑爆本地盘。
- 元数据与数据分离：文件内容不进 SQLite BLOB；元数据服务记录命名空间、inode、chunk 映射、租约和脏块位置。
- 租约 + fencing：单工作区单写者；跨节点恢复时按 journal/manifest 重放，未提交数据有明确归属。
- 高密度拓扑：按节点分片，一个 FUSE 挂载服务多个工作区，避免每沙箱一个进程/挂载。

**优点**

- 对容器运行时零侵入，可作为 CSI/DaemonSet 接入现有 K8s。
- 小文件读写接近本地盘；S3/NFS 只承担异步副本，避免每次 `stat`/`open` 走远端。
- 大文件透传避免 copy-up 和本地盘击穿。
- 可以逐步演进到 P2：先跑通 FUSE 数据面和提交协议，再把热路径迁到内核 OverlayFS。

**风险与缺口**

- FUSE 热路径有上下文切换和用户态序列化成本；`npm install`、`git clone` 这类元数据风暴会放大延迟。
- POSIX 语义复杂：rename 原子性、硬链接、xattr、文件锁、mmap、O_DIRECT、fsync/崩溃一致性都要自己实现或明确放弃。
- FUSE 守护进程升级/OOM 会导致挂载断开（`ENOTCONN`）；需要 FD 托管或快速重连。
- 多租户需要目录级配额（XFS `prjquota`）、IOPS/带宽限流和 cgroup 归因，否则单沙箱可打爆节点。
- 远端副本与本地脏数据之间需要 lease/fencing，否则跨节点双写会丢数据。

**OpenSandbox 落点**

- 通过 CSI `NodePublishVolume` 或 DaemonSet + `hostPath`/mount propagation 把工作区挂进沙箱。
- 生命周期钩子：`preStop` 触发 flush；finalizer 等待 manifest 提交；节点漂移时由新节点读取 manifest。
- 不建议用它挂载 rootfs；只挂 `/workspace`、`/root/.cache`、`/opt/venv` 等数据目录。

**验收**

- `pjdfstest` 基础子集、`npm install`、`pip install`、`git clone`/`git status`、SQLite 读写、Unix socket、`flock`。
- 50-100 个并发工作区；mount/read/write/commit 的 p50/p99；FUSE 进程 CPU/RSS。
- `kubectl drain` / `kill -9` 后，未提交数据和已提交数据的恢复边界清晰。

**结论**：适合作为 V0 原型或无法使用内核 OverlayFS 的兜底；不建议作为最终高密度热路径。

### 2.3 P2：内核 OverlayFS 热路径 + FUSE/EROFS 只读 lowerdir + 增量收割

**目标**：把热写交给内核 OverlayFS 的 `upperdir`，FUSE 只提供只读 `lowerdir` 和后台增量层，兼顾本地性能与跨节点持久化。

```text
sandbox 进程
   │  原生 VFS 系统调用
   ▼
内核 OverlayFS（merged mount）
   ├── upperdir / workdir：本地 NVMe，XFS + prjquota，按沙箱隔离
   └── lowerdir(s)：只读底座
          ├── 基础镜像/依赖层（EROFS/Nydus 或 FUSE 只读导出）
          └── 历史增量层（Delta Layer 1..N）
   │
   ▼
节点守护进程
   ├── fanotify / containerd continuity：跟踪 upperdir 变更与 whiteout
   ├── 增量打包：Delta Layer（tar/zstd 或 EROFS）
   └── 上传 S3/NFS + 更新元数据 manifest
```

**关键机制**

- 热写全部落在本地 XFS `upperdir`，走内核原生路径，避免 FUSE 写放大。
- 只读底座严格不可变；沙箱重置只需丢弃/重建 `upperdir`，毫秒级回到初始状态。
- 跨节点恢复 = 叠加 `[Base Layer, Delta Layer 1..N]` 作为新的 `lowerdir`，再分配空 `upperdir`。
- 增量收割：`fanotify` 维护脏路径集合，后台微批打包；`preStop` 只处理最后几秒的增量。
- 大文件继续走旁路（独立挂载或阈值切换），避免 OverlayFS `copy_up` 把 200MB 文件整体拉到 `upperdir`。
- 配额：`upperdir` 按沙箱设置 XFS `prjquota`；只读块缓存单独规划，避免和写配额互相挤占。

**优点**

- 热写性能接近原生盘，适合 `npm install`、编译、解压等突发小文件写。
- 复用内核 OverlayFS 的 whiteout、rename、copy-up 语义，减少自研 POSIX 风险。
- 沙箱重置和跨节点恢复的模型清晰：层叠加 + 空 upper。
- 可以和 P3 组合：`lowerdir` 用 EROFS/Nydus 按需拉取，`upperdir` 用本地 XFS。

**风险与缺口**

- `lowerdir` 必须严格不可变；FUSE lowerdir 的 inode 稳定性、`ESTALE`、内核版本兼容性要验证。
- OverlayFS + FUSE 作为 lowerdir 有内核版本和行为边界；早期内核不支持，生产要固定内核基线。
- `copy_up` 放大：大文件随机改 4KB 可能触发整文件拷贝；需要 `metacopy`、旁路挂载或初始化时拆分。
- whiteout、opaque xattr、硬链接、xattr 的打包/恢复要完整实现，最好复用 `containerd/continuity`。
- 配额双重占用：`upperdir` 和只读块缓存共用本地盘，需要分区/水位隔离。
- 多租户仍需 QoS：仅靠 OverlayFS 不解决 IOPS/带宽噪声邻居。

**OpenSandbox 落点**

- 作为 `/workspace` 的持久化卷：CSI/节点代理负责创建 `upperdir`、挂载 lower 层、注入 sandbox。
- 池化模式：池 Pod 模板预留挂载点；分配时绑定工作区层，回收时收割/清理 upper。
- 与 execd/生命周期集成：`preStop` 触发增量收割；节点漂移时由新节点叠加层。
- rootfs 仍由 P0 负责；P2 只管理工作区数据。

**验收**

- 本地热写 IOPS 达到原生盘的 90% 以上；`npm install`/`git clone` 对比原生 XFS 的放大幅度。
- 50 个并发沙箱无明显噪声邻居；`upperdir` 配额不互相挤占。
- `kubectl drain` 后新节点能按层恢复；未提交变更的丢失边界可解释。
- `preStop` 收割在 100ms-1s 级完成，不依赖全盘遍历。

**结论**：这是参考文档的“终极形态”，也是推荐目标架构。落地难点在 lowerdir 兼容性、增量收割和配额隔离，不在概念。

### 2.4 P3：EROFS/Nydus 按需块 + Git/包缓存优化

**目标**：把只读依赖、历史快照和 Git 对象做成按需加载的只读层，降低冷启动、S3 请求放大和元数据风暴。

```text
只读底座构建
  ├── EROFS/RAFS：64KB 压缩块 + 元数据索引
  ├── 元数据服务：inode/dentry、块偏移、层清单
  └── S3：不可变块对象

沙箱读取
  open/read → FUSE/EROFS → 本地 NVMe 块缓存
                         ├── 命中：直接读
                         └── 未命中：S3 Range GET（64KB）
  多个沙箱共享同一 base 的 Page Cache / 块缓存
```

**关键机制**

- 元数据与数据分离：目录树、inode、块偏移全量加载到本地/元数据服务，`ls -R`、`find`、`rg` 不触发远端数据读。
- 按需块加载：只有真正 `read()` 的文件才拉取对应 64KB 块；同节点多个沙箱共享同一 base 的缓存。
- Git 优化：`GIT_ALTERNATE_OBJECT_DIRECTORIES` / Partial Clone / MIDX / Packfile Range Read；`core.fsmonitor` 对接 FUSE 的脏文件集合。
- 包缓存：`PIP_CACHE_DIR`、`NPM_CONFIG_CACHE`、`UV_CACHE_DIR` 指向节点级共享缓存；配合 reflink 减少重复写入。
- Delta Layer：会话结束把新增/修改块聚合成增量层，元数据层叠加，避免逐文件上传。

**优点**

- 冷启动只拉元数据 + 实际访问的块，适合大依赖树和只读代码库。
- 显著降低 S3 `GET` 请求数和首字节延迟；同节点缓存命中时接近本地读。
- 与 P2 天然组合：EROFS/Nydus 做 lowerdir，内核 OverlayFS 做 upperdir。
- Git/包缓存能把 `git clone`、`npm install` 的重资产挡在沙箱私有 upper 之外。

**风险与缺口**

- 需要构建流水线产出 EROFS/RAFS 或等价格式；镜像构建、增量层合并、GC 都要配套。
- FUSE/EROFS 的内核版本、fscache、page cache 共享行为要验证；gVisor/Kata 下路径不同。
- Git 优化涉及客户端配置注入和兼容性，不能破坏用户的 Git 工作流。
- 元数据服务成为新的有状态组件，需要高可用、租约、缓存一致性和故障降级。
- 安全：只读层跨租户共享时要防止信息泄漏；块缓存要按租户/项目隔离或做内容校验。

**OpenSandbox 落点**

- 作为 P2 的 lowerdir 提供者；也可以独立作为只读依赖卷（`/opt/venv`、`node_modules`、数据集）。
- 与 Fast Sandbox 的 overlaybd/DART 有重叠：如果已有 overlaybd + DART，优先复用，避免再造一套块格式。
- 与 Pool 预热结合：节点预热常用 base 的元数据和热块。

**验收**

- 冷启动到可执行命令的时间；S3 Range 请求数/字节数；同节点 20 个沙箱共享 base 的缓存命中率。
- `git status` 在 100k 文件树的延迟；`npm install` 在热缓存/冷缓存下的差异。
- 元数据服务故障时的降级行为（回源 S3 或拒绝挂载）。

**结论**：适合作为 P2 的加速层，不建议单独作为完整持久化方案。

### 2.5 P4：LayerFS 现成方案

**目标**：直接使用 LayerFS 的 FUSE 工作区 + 内容寻址 Store + Commit/Branch，获得去重、历史、分支和快速 mount。

```text
sandbox 进程
   │  POSIX 系统调用
   ▼
LayerFS FUSE 挂载
   ├── Workspace overlay（每工作区 SQLite）
   └── 只读 base（内容寻址对象）
          │
          ▼
   Commit → CAS pack → Store（SQLite 文件 / PostgreSQL schema）
```

**优点**

- 内容定义分块 + 去重，官方数据：10 个项目的 `node_modules` 166MB vs 4.98GB，约 30 倍；1,000 个 Branch 时 mount 约 51ms。
- Commit/Branch/Fork 模型适合 Agent 多步试错、回滚和并行分支。
- 安装简单，单机 SQLite 即可跑；PostgreSQL 可跨机器共享 Store。
- 不需要自己实现 chunk、pack、commit、merge 这些复杂逻辑。

**风险与缺口**

- Linux 沙箱的 Workspace 读写走 FUSE（macOS host 走 loopback NFS）；没有内核 OverlayFS upperdir、没有 FUSE passthrough、没有 FD 托管。
- POSIX 缺口：xattr、文件锁、`fallocate`、`copy_file_range`、`lseek`、`ioctl`、`poll` 未实现；FIFO/Unix socket/设备节点直接拒绝。
- 导入不保留 owner、硬链接、xattr、setuid；不能作为完整 rootfs 快照。
- 未提交变更在 daemon 消失时丢弃；没有掉电一致性承诺；SQLite Store 绑定单机，PostgreSQL 单写者。
- 没有 Kubernetes/CSI 集成；FUSE 需要 `/dev/fuse` 和 root/setuid；Firecracker 在 2.0 已移除。
- 没有配额/QoS；每个 Store 打开者拥有整个 Store 的权限；多租户隔离需要额外设计。
- 2.0.0 是 source-only，发布门禁全部 waived，CI 关闭，Linux host 未实际运行。

**结论**：适合“读多写少的工作区历史层”或单租户原型；不适合作为 OpenSandbox 的 rootfs/VM 快照或高密度热路径。详细评估见第 4 节。

### 2.6 P5：高密度调度与生命周期原型

**目标**：消除冷启动、均衡负载、安全缩容，并让存储层能按节点/缓存亲和调度。

- **WarmPool**：保持 `IDLE` 沙箱水位，任务到达时原子认领，控制器异步补充预热 Pod。
- **队列驱动扩缩**：用 KEDA 监听 Redis Streams/任务队列深度，替代 CPU/内存 HPA；Agent 等待 LLM 时 CPU 接近 0，但绝不能缩容。
- **原子申领**：Redis Lua 脚本把 `IDLE` 沙箱绑定 `SessionID`，设置 TTL；同一会话后续请求直连该沙箱。
- **安全缩容**：先在注册中心摘除 `IDLE` 标记，再删除指定 Pod；或用 `controller.kubernetes.io/pod-deletion-cost` 标记优先级。
- **状态回收**：`preStop` 触发工作区 flush；finalizer 等待提交；空闲超时后快照归档并销毁。
- **拓扑均衡**：`topologySpreadConstraints` 打散预热沙箱，避免同节点 I/O 尖峰。

**与存储原型的关系**：P5 决定沙箱落在哪个节点，从而决定 P2/P3 的本地缓存命中率和跨节点恢复成本；存储层需要向调度器暴露“缓存亲和”和“层可用性”信息。

**风险**：会话粘性、暂停/恢复语义、任务重复执行、缩容与长任务竞争、队列语义（至少一次 vs 恰好一次）。

**OpenSandbox 落点**：现有 Pool/BatchSandbox 已覆盖一部分；可以在其上增加队列驱动扩缩、原子申领和 pod deletion cost，而不是重写调度器。

---

## 3. 方案对比

| 维度 | P1 FUSE 写回 | P2 OverlayFS + FUSE lower | P3 EROFS + Git | P4 LayerFS | P0 现有快照 |
|---|---|---|---|---|---|
| 热写路径 | FUSE 用户态 | 内核 OverlayFS | 只读，不涉及热写 | FUSE 用户态 | 不涉及 |
| 小文件性能 | 中 | 高（接近原生） | 读高、写不涉及 | 中低（4.5k-6.8k ops/s） | 不涉及 |
| 冷启动/按需 | 本地缓存 + 异步副本 | lower 层按需 | 强（块级懒加载） | 51ms mount，依赖已提交 | rootfs/VM 恢复 |
| 跨节点持久化 | 有（manifest） | 有（层叠加） | 有（S3 块） | 有（PostgreSQL Store） | 有（registry/S3） |
| 崩溃一致性 | 需自研 journal | 需增量收割 + manifest | 只读层易校验 | 明确 commit 才持久 | 由运行时保证 |
| 多租户配额/QoS | 需自研 | XFS prjquota + QoS | 缓存配额 | 无 | 由 K8s/运行时 |
| K8s 集成 | CSI/DaemonSet | CSI/DaemonSet | 元数据服务 + CSI | 无原生集成 | 已有 |
| 成熟度 | 原型 | 需开发 | 需开发/可复用 | 早期项目 | 生产基线 |
| 适用阶段 | V0/兜底 | 目标架构 | P2 加速层 | 窄场景 | 所有生产 |

---

## 4. LayerFS 深评

### 4.1 它是什么

LayerFS 是 Rust 实现的工作区文件系统：FUSE 挂载一个可写 Workspace，底层是内容寻址的 chunk/pack Store，配合 Commit/Branch/Fork 历史。它支持 SQLite（单机文件）和 PostgreSQL（共享 schema）两种 Store；沙箱根仍由 OCI image + 内核 OverlayFS 提供，Workspace 是单独挂载的目录树。它在自己的沙箱根上使用了内核 OverlayFS，但 Workspace 不走这条路径；Linux 沙箱的 Workspace 走 FUSE，macOS host 走 loopback NFS。

### 4.2 为什么看起来合适

- **去重**：内容定义分块，重复依赖、历史版本只存增量；官方 30 倍存储节省对高密度场景有吸引力。
- **快速 mount**：1,000 个 Branch 时单次 mount 约 51ms；mount 不扫描、不复制整棵树。
- **分支/回滚**：Commit/Branch/Fork 天然适合 Agent 多步试错和并行实验。
- **数据模型接近参考文档 V3**：增量层、内容寻址、历史、manifest 的思路一致。

### 4.3 硬缺口

| 维度 | LayerFS 现状 | 对 OpenSandbox/参考文档的影响 |
|---|---|---|
| 作用域 | 只保存 Workspace 文件树 | 不保存 rootfs、进程、内存、设备；不能替代 P0 |
| 热路径 | Linux 沙箱的 Workspace 读写走 FUSE（macOS host 走 loopback NFS）；128KiB 窗口、2 个 receive loop、无 passthrough | 与 P2 的“内核 upperdir 热写”路径不同，小文件写放大 |
| POSIX | xattr、锁、`fallocate`、`copy_file_range`、`lseek`、`ioctl`、`poll` 未实现；FIFO/socket/device 拒绝 | `pjdfstest`、SQLite、Unix socket、部分构建工具会失败 |
| 数据保真 | 导入丢失 owner、硬链接、xattr、setuid | 不能作为 rootfs 快照；工作区中的权限/链接语义也可能变 |
| 持久化 | 显式 Commit；daemon 消失丢弃 overlay；无掉电一致性 | 不满足 V1 的 PreStop/宕机恢复要求 |
| 扩展性 | 单 Store 单写者；PostgreSQL 30s lock timeout；每沙箱最多 16 Workspace；每 Workspace 4MiB overlay 缓存 | 高密度 Commit 会排队；per-sandbox 内存开销需核算 |
| 性能 | 4,490 mdtest create/s；6,785 smallfile create/s；100k 文件树 stat/delete 超时 | 低于本地 XFS + OverlayFS，不满足 V0/V1 验收预期 |
| K8s | 无 CSI/Kubernetes machine；FUSE 需 `/dev/fuse` + root/setuid；Firecracker 已移除 | 集成成本高；与 gVisor/Kata 路径冲突 |
| 多租户 | 沙箱以 root namespaces 运行；无 quota；Store 打开者拥有全库权限 | 需要额外的隔离、配额和权限层 |
| 成熟度 | 2.0.0 source-only；发布门禁 waived；CI 关闭；Linux host 未跑 | 生产风险高，不能作为唯一持久化副本 |

### 4.4 结论

- **作为 OpenSandbox 的持久化核心：不适合。**
- **作为 rootfs/VM 快照替代：不适合。**
- **作为工作区历史/分支层：方向合适，但当前实现只适合读多写少的窄场景。**
- **作为设计参考：值得读它的 chunk/pack/commit 模型，特别是 V3 的增量层和去重。**

### 4.5 如果要做 PoC，门槛如下

1. **POSIX 与真实负载**：`pjdfstest` 基础子集、`npm install`、`pip install`、`git clone`/`git status`、SQLite、Unix socket、`flock`/`fcntl`、xattr。
2. **性能**：单节点 50/100 个并发 Workspace；mount/read/write/commit 的 p50/p99；FUSE CPU/RSS；Store writer 排队。
3. **故障**：`kill -9` daemon、删除 Pod、`kubectl drain`、节点重启；未 Commit 变更的丢失边界；Store 恢复。
4. **K8s**：sidecar 还是 CSI；`/dev/fuse` 权限；rootless；gVisor/Kata；多租户隔离。
5. **规模**：100+ 并发 Commit 打同一个 PostgreSQL Store；30s lock timeout、失败率和尾延迟。

按文档披露的限制，PoC 很可能在 POSIX、故障恢复、小文件性能三项先失败。即使通过，也只能证明工作区历史层可用，不能解决 rootfs/VM 重建。

### 4.6 什么时候重新评估

如果 LayerFS 后续补齐以下能力，可以重新评估为 P2 的候选实现：

- 只读、稳定 inode 的 lowerdir 导出契约（适配 OverlayFS）；
- FUSE passthrough / FD 托管；
- xattr、文件锁、socket/FIFO、`fallocate` 等 POSIX 完整性；
- 掉电一致性和崩溃恢复承诺；
- Kubernetes/CSI、配额/QoS、多租户权限；
- 单 Store 并发提交扩展（分片或多写者）。

---

## 5. OpenSandbox 落地建议

### 5.1 决策

| 决策 | 建议 |
|---|---|
| rootfs/VM 快照 | 保留 P0：OCI image commit + Fast Sandbox checkpoint；继续优化 push/pull、overlaybd、DART、readiness |
| 工作区持久化目标 | P2 + P3：内核 OverlayFS upperdir + EROFS/Nydus/FUSE lowerdir + 增量收割 + S3/NFS |
| 短期兜底 | P1：FUSE + 本地写回 + 异步副本；或现有 PVC/hostPath + 定期 diff |
| LayerFS | 不进入核心路径；可作为窄场景 PoC 或设计参考 |
| 调度 | P5：在现有 Pool 上增加队列驱动扩缩、原子申领、pod deletion cost、拓扑打散 |

### 5.2 分阶段路线

| 阶段 | 时间 | 交付 | 验收 |
|---|---|---|---|
| Phase 0 | 1-2 周 | 基线测量：现有 pause/resume、Fast Sandbox、Pool 的耗时分解；工作区大小/文件数分布 | 明确 rootfs、artifact、workspace、readiness 各占多少 |
| Phase 1 | 2-6 周 | P2 MVP：本地 XFS + prjquota upperdir、只读 lowerdir、OverlayFS 挂载、增量收割原型 | 单节点 50 沙箱；热写接近原生；跨节点恢复 demo |
| Phase 2 | 6-12 周 | 元数据服务 + S3/NFS 提交协议；lease/fencing；PreStop/finalizer；CSI/DaemonSet 接入 | 100 沙箱；故障注入；manifest 恢复 |
| Phase 3 | 12 周+ | P3：EROFS/Nydus 按需块、Git/包缓存、跨沙箱缓存共享；QoS/配额 | 冷启动、S3 请求数、`git status`、噪声邻居 |

### 5.3 OpenSandbox 集成点

- **卷模型**：复用现有 `pvc`/`host` volume 抽象；新增 storage class 或 provider，映射到工作区层。
- **CSI**：NodePublishVolume 创建/挂载 upperdir 和 lowerdir；Controller 负责层清单和配额。
- **DaemonSet**：节点级 FUSE/EROFS 缓存、增量收割、块缓存；避免每 Pod 一个守护进程。
- **生命周期**：BatchSandbox `preStop` / finalizer 触发 flush；池回收时清理 upper；节点漂移时重建层。
- **多租户**：XFS `prjquota`、cgroup v2 IOPS/带宽、按租户的缓存配额和权限。
- **可观测性**：暴露 mount/commit/flush 延迟、缓存命中率、S3 请求数、FUSE CPU/RSS、层大小。

### 5.4 验收指标

| 指标 | 目标（起始值） |
|---|---|
| 热写小文件 | 接近本地 XFS 的 80-90% |
| `npm install` / `git clone` | 相对原生盘放大幅度 < 1.5x |
| 单节点密度 | 100-500 工作区（按活跃比例和内存核算） |
| 跨节点恢复 | 层叠加 + 空 upper，恢复时间与层大小线性 |
| 崩溃恢复 | 已提交 manifest 不丢；未提交数据有明确丢失边界 |
| S3 请求 | 小文件打包后对象数下降 90%+；只读块按需 Range |
| 多租户 | 单沙箱不能打爆节点 IOPS/容量；配额硬限 |

### 5.5 三个反模式

- **用工作区文件系统替代 rootfs/VM 快照**：会丢失进程、内存、设备、系统包和运行时状态；P0 必须保留。
- **把全部热写放在 FUSE 用户态**：小文件元数据风暴和 `npm install` 会把 FUSE 变成瓶颈；P2 的内核 `upperdir` 是目标。
- **在 POSIX 完整性和崩溃恢复未验证前上生产**：xattr、文件锁、socket/FIFO、`fsync`、掉电一致性任意一项缺失，都可能让真实 Agent 负载失败。

---

## 6. 团队能力地图（来自 Agent Infra 学习路径）

| 能力 | 为什么需要 | 实践建议 |
|---|---|---|
| OCI/CRI、RuntimeClass、containerd | 理解沙箱从镜像到进程的完整链路 | 用 containerd + runc/gVisor/Kata 跑通 RuntimeClass；读 image-committer |
| 安全运行时：gVisor/Kata/Firecracker | 隔离不可信 Agent 代码；决定 FUSE/OverlayFS 可用性 | 部署 gVisor/Kata；对比冷启动、I/O、快照能力；读 Firecracker snapshot |
| OverlayFS/FUSE/EROFS | 热写、按需加载、镜像分层 | 手工搭 lower/upper；写一个最小 FUSE；验证 FUSE lowerdir 兼容性 |
| CSI 与共享挂载 | 把工作区挂进沙箱，避免每 Pod 一个远程卷 | 读 csi-driver-host-path；实现 NodePublishVolume 原型 |
| XFS prjquota / cgroup v2 I/O | 多租户配额和噪声隔离 | 在测试盘上启用 prjquota；用 fio 验证限流 |
| WarmPool/KEDA/原子申领 | 高密度、突发、长尾空闲 | 在 Kind 上跑 Pool + KEDA + Redis 申领原型 |
| 可观测性 | 定位 FUSE 内存泄漏、慢 I/O、节点热点 | iotop/iostat/strace/nsenter/bpftrace |

---

## 7. 参考资料

- LayerFS: <https://github.com/Ephemeral-AI-Lab/layerfs>
  - README、`docs/versioned/2.0.0/limitations.md`、`docs/architecture/engine/kernel-routes/README.md`、`docs/architecture/engine/store/README.md`、`docs/release-notes/2.0.0/README.md`
- OpenSandbox:
  - `docs/guides/pause-resume.md`
  - `docs/architecture/fast-sandbox/checkpoints.md`、`performance.md`、`storage.md`、`templates.md`
  - `docs/architecture/control-plane/operator.md`
  - `oseps/0015-pod-snapshot.md`、`oseps/0024-auto-pause-and-wake-on-access-for-fast-sandbox.md`
- 参考文档（本地）:
  - `D:\Download\Agent Infra 学习路径.md`
  - `D:\Download\沙箱持久化架构设计.md`
- 仓库内相关文档:
  - [高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)
  - [microVM 快照成本与持久化](./substrate-microvm-snapshot-cost-and-persistence-design.md)
  - [EROFS 按需拉取](./dsec-erofs-image-on-demand-pull-for-aio-sandbox.md)
  - [Google ax + substrate 快照增量](./google-ax-substrate-drift-and-snapshot-incrementality.md)

---

## 附录 A：LayerFS 关键数字与限制速查

| 项目 | 数值/说明 |
|---|---|
| mount | 1,000 Branch 时约 51.1ms（单次，SQLite，release build `main`） |
| 存储 | 10 个项目 `node_modules` 166MB vs 4.98GB，约 30.1x |
| 小文件 | mdtest create 4,490 ops/s；smallfile create 6,785 files/s |
| 大文件 | fio 1M write 421 MiB/s；4k random read 16,000 IOPS |
| 未列入 | 100k 文件 `git status`、stat/delete 超时或接近超时 |
| Store | SQLite（单机文件）或 PostgreSQL（单 schema，单写者） |
| 并发 | 一个 Store 一个写者；PostgreSQL 30s lock timeout |
| 每沙箱 | 最多 16 个 Workspace；每 Workspace 4MiB overlay 缓存 |
| FUSE | 128KiB 读写窗口；2 个 receive loop；无 passthrough |
| POSIX | xattr/lock/fallocate/copy_file_range/lseek/ioctl/poll 未实现；FIFO/socket/device 拒绝 |
| 持久性 | WAL + `synchronous=NORMAL`；无掉电保证；显式 Commit 才持久 |
| 集成 | 无 K8s/CSI；host/docker/lima/apple-container；Firecracker 已移除 |
| 发布 | 2.0.0 source-only；发布门禁 waived；CI 关闭；Linux host 未跑 |

## 附录 B：一句话选型

- **要完整状态恢复**：P0（OCI rootfs / Firecracker checkpoint）。
- **要工作区热写 + 持久化**：P2（内核 OverlayFS upper + FUSE/EROFS lower + 增量收割）。
- **要冷启动和只读依赖加速**：P3（EROFS/Nydus + Git/包缓存）。
- **要最快做原型**：P1（FUSE + 本地写回 + S3/NFS）。
- **要现成的去重/分支工作区**：P4（LayerFS），但只限窄场景。
- **要高密度调度**：P5（WarmPool + KEDA + 原子申领）。
