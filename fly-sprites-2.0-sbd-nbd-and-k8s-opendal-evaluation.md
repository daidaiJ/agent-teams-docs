# Fly Sprites 2.0 设计整理：SBD/NBD 与 FUSE 辨析，及 Kubernetes + OpenDAL 复刻评估

> 文档版本: v1.0
> 日期: 2026-12-27
> 状态: 调研稿 + 设计评估（未实现、未实测）；下一步：按第 4 节在 k3s 环境验证（待执行）
> 范围: 整理 [gaocegege 博文](https://gaocegege.com/Blog/genai/fly-sprites) 与 Fly.io 一手资料中的 Sprites 2.0 设计；核对 SBD 的 NBD 是否经由 FUSE 提供；评估在 Kubernetes 上用 Apache OpenDAL 搭建同类“对象存储 + 本地缓存 + NBD 块设备 + 快照/Fork”的可行性
> 证据: 阅读 Fly.io 三篇原文（[The Design & Implementation of Sprites](https://fly.io/blog/design-and-implementation/)、[SBD: We Have a Filesystem at Home](https://fly.io/blog/sprites-block-device/)、[Sprites 2.0](https://fly.io/blog/sprites-2/)）、Sprites 文档（disks / checkpoints / lifecycle / maintenance / overview）、OpenDAL 0.60 文档与仓库 issue、ZeroFS / csi-s3 / s3backer 仓库、Kubernetes 与 Linux 内核文档；未读 SBD 源码（未开源），未做原型与性能实测
> 关联: [microVM 快照成本与持久化](./substrate-microvm-snapshot-cost-and-persistence-design.md)、[Agent 沙箱持久化原型与 LayerFS 评估](./agent-sandbox-persistence-prototypes-and-layerfs-evaluation.md)、[高密度 Agent 沙箱工作区存储设计](./agent-sandbox-workspace-storage-fuse-sqlite-group-commit.md)、[Rivet OpenOrange 存储一致性](./rivet-openorange-storage-consistency-and-nfs-iscsi-abstraction.md)、[个人开发者低成本验证 CRI/CSI 方案](./cri-csi-low-cost-validation-for-individual-developers.md)

---

## 0. 结论

1. **Sprites 2.0 的重构集中在两层：编排器去掉宿主机绑定，存储从定制 JuiceFS 换成 SBD（Sprites Block Device）。** SBD 一句话概括就是“ext4 on a block device on a bucket”：对象存储桶是唯一持久层，虚拟机里一个 `sbd serve` 进程把桶翻译成 `/dev/nbdX` 块设备，上层由内核原生 ext4 负责文件系统语义；快照、恢复、Fork 都变成卷版本/manifest 级别的操作【文档】。
2. **SBD 的 NBD 不是通过 FUSE 提供的。** 公开描述里，内核侧走 Linux 内核的 NBD 客户端 + `/dev/nbdX` 块设备，用户态对端是 `sbd serve`，ext4 跑在 guest 内核里；FUSE 是文件系统级接口（VFS 操作转发给用户态 FS 进程），两者位于不同层。被 2.0 换掉的 1.0 路径才是“JuiceFS 用户态文件系统 + 磁盘镜像文件 + loop + ext4”。由于 SBD 未开源，内部实现细节（传输方式、块大小、缓存设计、fencing 实现）无法做源码级确认【文档 + 未验证】。
3. **OpenDAL 可以承担对象存储访问层，但不提供 SBD 本体。** OpenDAL 是 object-storage-first 的库：统一多后端 API、重试/超时、条件写（`if_match` / `if_not_exists` 等）、按对齐块缓存对象读的 `CacheLayer`、内存+磁盘混合的 foyer 缓存；它没有 NBD server、块格式、写回脏块队列、FLUSH/FUA 屏障、快照/Fork、单写者 fencing 或 CSI。`ofs` / `opendal-yinyang` 是文件级 FUSE 实验项目，不是块设备【文档 + 源码】。
4. **Kubernetes 上复刻“类似效果”技术可行，推荐形态是：自研 CSI 驱动 + 节点侧 NBD 守护进程（Rust `nbd`/`nbd-netlink` 或 `ublk` + OpenDAL）+ 对象存储桶 + 显式 epoch fencing。** Filesystem PV 由节点插件挂 ext4 后 bind mount 进 Pod，或直接给 Pod raw block PV；快照/Fork 通过 VolumeSnapshot / CSI Clone 复制 manifest，块对象共享、写时复制【未验证，设计推导】。
5. **真正难点是正确性，不是 OpenDAL：** 单写者 fencing（K8s 的 `ReadWriteOncePod` 稳定于 v1.29，但只是 API/调度层单挂载，不是存储层 fence；节点分区后旧 daemon 仍可能写桶）、崩溃一致性（manifest 绝不能指向未上传的块；FLUSH/FUA 必须在对象存储提交后才回包）、单提交点与 GC、冷读与 `fsync` 延迟、对象请求成本【文档 + 设计推导】。
6. **没有现成开源方案与 SBD 完全等价：** ZeroFS 最接近（S3 上 NBD + FLUSH/FUA 持久性 + HA writer epoch fencing），但自带 CSI 只支持 FUSE mount，不支持块卷与单卷快照；s3backer 支持 NBD 模式但没有快照/Fork，单写者靠使用者保证；csi-s3 已停止维护，其 s3backer 模式是 FUSE 单文件 + loop；Archil 是商业托管。若只需“对象存储挂成文件系统”，FUSE 路线（JuiceFS / csi-s3 / OpenDAL FUSE）工程量更小，但拿不到 SBD 的内核 ext4 收益。

---

## 1. Sprites 2.0 设计整理

### 1.1 产品目标与 1.0 → 2.0 对比

Sprites 的定位是给 agent 的持久化 Linux 计算机：1–2 秒创建、无最长运行时限、默认 100GB 持久化盘、空闲自动休眠、不活跃时不收算力费。2.0 在 2026-12-15 GA，把“长期睡眠后唤醒”和“从检查点大量 Fork”做成核心能力【文档】。

| 维度 | Sprites 1.0 | Sprites 2.0 |
|---|---|---|
| 计算/编排 | Firecracker microVM 跑在 Fly Machines 上，Sprite 绑定具体 Machine/物理机；长期休眠后原宿主机内存不足时，要搬完整磁盘才能启动 | 新编排器：进程可在任意有余量的宿主机启动，磁盘跟过来；必须保证同一 Sprite 不会同时在两台机器开机 |
| 磁盘形态 | 100GB 持久 rootfs，可配 Fly Volume 式本地盘 | 持久盘：默认 100GB，最大 1024GB；临时盘：默认 20GB，最大 100GB，宿主本地存储，冷启动重置 |
| 存储实现 | 定制 JuiceFS（重写 SQLite 元数据后端 + Litestream）里放 100GB 磁盘镜像，经 loop 挂 ext4；本地 NVMe 作稀疏缓存 | SBD：对象存储桶 + VM 内 `sbd serve` + NBD `/dev/nbdX` + 内核原生 ext4；本地 NVMe 只作缓存 |
| 持久化账本 | 三份：对象存储里的 chunks、Litestream 同步的 JuiceFS SQLite 元数据、记录快照列表的 `checkpoints.db` | 一份：描述块位置的元数据与数据块放在同一个桶里；checkpoint catalog 在 SBD 内部 |
| 快照 | JuiceFS CoW clone + `checkpoints.db` 记录 | 带版本号的整卷块级快照；高策博文称创建约 300ms、恢复约 1 秒（速度约 1.0 的 2 倍）；恢复=卸载文件系统、回退卷版本、重新挂载 |
| Fork | 不支持（用户只能自己拷贝可写层） | 从 checkpoint 派生大量独立 Sprite；共享未修改块、写时复制；只复制磁盘与配置，不复制内存和运行进程；Fork 初始为 stopped，首次使用唤醒 |
| 用户态能力 | 统一基础镜像、热池、inside-out（VM root namespace 管存储/服务/日志/代理，内层容器跑用户代码） | 保留 inside-out；补上完整 systemd、原生 SSH/SCP/rsync/git、内置定时任务（Automations）、自定义容器镜像、每服务 URL、Scoped Token |
| 网络 | 单机 + 公共 URL | 任意 TCP 服务命名 + 按服务的 grant 授权；连接可唤醒目标 Sprite；按组织接入 Fly 私网（WireGuard） |
| 安全边界 | 边界较弱 | 不信任 VM 内部：出站策略在宿主机执行；第三方凭据通过 Connectors 网关注入；Fly 私网 WireGuard 私钥留在 VM 外 |
| 计费 | 使用量计费 | CPU 按实际占用、内存按触碰量（>16GB 按预留）、磁盘唤醒/休眠分价、对象存储请求计费 |

补充限制（Sprites 2.0 文档）：每 Sprite 保留最近 100 个 checkpoint；checkpoint/restore/fork 每 Sprite 每分钟各 30 次；单个 checkpoint 最多 10,000 个存活 Fork（来源本身是 Fork 时上限 100）；Fork 链最多 8 层；临时盘不能 checkpoint/restore/fork，但可以先在持久盘准备好状态，再 Fork 成“每次冷启动重置到该状态”的临时盘【文档】。

### 1.2 为什么重写：1.0 JuiceFS 的“三份账本”

Fly 的复盘（SBD 博文 + 高策博文）把 1.0 的问题归因于元数据与数据分离后的多账本一致性：

1. JuiceFS 的 writeback 模式先在 SQLite 元数据里记录新块 X，再异步把块字节上传到对象存储。
2. 如果虚拟机在两步之间崩溃或被强杀，元数据已指向 X，而对象存储里没有 X。
3. 下次开机读 X 得到 404；上层 ext4 读到目录块校验失败，整个文件系统转只读。
4. JuiceFS 快照是共享底层块的 CoW clone，缺失的 X 会出现在同一 Sprite 的所有历史快照里，无法靠回滚恢复。
5. 另外两份账本（Litestream 同步的元数据、`checkpoints.db`）也各自独立持久化，每加一层功能就多一处需要保持一致的状态。

Fly 写了压力测试：400 台 JuiceFS Sprite 循环 write / checkpoint / sleep / wake / restore 约 5,000 轮，逐字节校验，结果有一部分 Sprite 永久丧失打快照能力。继续加对账和修复工具的成本越来越高，于是决定重写【文档】。

### 1.3 SBD 的设计要点

Fly 的原话：

> “It takes a bucket and presents it to the Linux kernel as a block device, over NBD. The Sprite formats that device as ext4 and mounts it, the same way you’d mount a disk on any Linux box.”
>
> “A daemon inside the Sprite, `sbd serve`, answers the kernel’s block reads and writes from its own local cache, uploads dirty blocks to object storage in the background, and flushes on demand when something needs a guarantee that the bytes have left the building.”
>
> “one daemon and one bucket, where there used to be a filesystem, a database and a disk image to keep in agreement.”

据此拆出的数据路径与不变量：

```text
Sprite（Firecracker microVM）
  └─ 内层容器（用户/agent 进程）
        └─ VFS → ext4（guest 内核）
              └─ /dev/nbdX（guest 内核 NBD 客户端）
                    ↕ socket（传输细节未公开）
                  sbd serve（VM root namespace，用户态）
                    ├─ 本地缓存 / 脏块队列（内存 + 本地 NVMe）
                    └─ 对象存储桶：块数据 + 块位置元数据 + checkpoint catalog
```

- **单一真相源**：桶是唯一持久层；本地 NVMe、内存缓存丢失都不影响持久化数据。冷唤醒不需要搬盘，按需从桶加载。
- **元数据与块同桶**：去掉外部 SQLite 元数据库和 Litestream；“描述块在哪里的元数据”与数据块一起放在桶里，不再存在三处各自持久化的问题。
- **thin/sparse**：100GB（最大 1TB）是逻辑容量，只保存实际写过的块；计费也是按写入的数据量而不是卷容量【文档】。
- **用户态只做块翻译**：文件系统语义全部交给内核 ext4（目录项、权限、xattr、锁、journal、SQLite 的各种模式都按本机 ext4 行为工作）；用户态 daemon 只处理块 I/O、缓存、上传与 flush，不实现分布式 POSIX 文件系统。
- **完整性校验与 fail-stop**：每次从对象存储读回块都校验一致性；如果 `sbd serve` 异常退出，整个 Sprite 直接重启，不带着无法担保的磁盘继续运行。
- **快照/恢复/Fork 都是卷版本操作**：checkpoint 是带版本号的整卷块级快照（文档称“mark a point in your disk’s history instead of copying the disk”，几乎不占额外空间）；恢复是停掉内层容器、把卷回退到目标版本、重新挂载、再拉起容器；Fork 共享未修改的块，后续写入私有化；临时盘 Fork 重建所用的 checkpoint 状态在删除 checkpoint/父 Sprite 后仍保留（若删除 checkpoint 返回 `409 checkpoint_pinned`，需先删除 Fork）。
- **单写者硬约束**：同一卷不能同时在两台宿主机挂载写入，否则 ext4 损坏；这个保证由新编排器承担，而不是靠存储自愈。

### 1.4 编排、单写者与 inside-out

- **开始在任何有容量的宿主机**：Sprite 不再“停放在某台服务器上”；调用时按余量启动，磁盘从对象存储带过来。这直接消除了“休眠三个月后唤醒，原宿主机没内存要搬盘”的问题。
- **单写者由编排器保证**：这是新编排器的核心约束。公开材料未说明它具体用 lease、代际号、宿主机下线还是别的机制，只明确“绝不能在两处同时开机”【未验证】。
- **inside-out 编排（1.0 引入，2.0 保留）**：用户进程跑在内层容器，VM 的 root namespace 负责 `sbd`、服务管理、日志、端口代理等平台服务。好处是平台升级只影响新 VM，不需要重启宿主机上的 `flyd`；快照恢复也只需重启内层容器，不用重启内核/Firecracker。
- **临时盘 vs 持久盘**：持久盘走 SBD；临时盘是宿主本地快（约 250MB/s 持续顺序写，文档称大约是持久盘处理真实数据时的 1.5 倍），不做 checkpoint/restore/fork，冷启动/host 迁移即重置。维护文档在描述原地切换到 SBD 时也提到，切换后首轮命令、读文件和请求会变慢，直到新存储把数据加载出来——说明对象存储后端 + 空缓存的冷启动代价真实存在【文档】。

### 1.5 网络、服务互访与安全边界

- **inside-out 的产物**：用户把服务绑定到 `*:8080`，VM root namespace 里的代理通过 Corrosion（gossip 服务发现）发布到边缘节点，直接给 HTTPS URL；2.0 进一步支持每个命名服务各自一个 URL【文档】。
- **Sprite 之间**：任何 TCP 服务可注册名字；通过 service grant 授权其他 Sprite 发现和连接；收到连接可唤醒休眠中的目标。Fly 没有做“共享卷”，而是让 agent 在一台 Sprite 上跑 `rclone` 分享文件，其他 Sprite 只读访问——用小程序原语组合代替平台特性【文档】。
- **安全边界放在宿主机**：不信任 VM 内部任何代码。出站网络策略在宿主机执行，可按域名、路径、HTTP 方法放行/拦截并记录日志，VM 内拿到 root 也改不了；第三方凭据（Slack、GitHub 等）通过外部 Connectors 网关在出站时注入，明文不进入 VM（高策博文称已支持 61 个服务）；接入组织私网的 WireGuard 私钥/peer 同样留在 VM 外，可精确授权到单个 app 或数据库【文档】。
- **面向 agent 的账户接口**：`fly.io/auth.md` 注册、402 支付提示、Stripe link-cli 审批、Link Connector 单次虚拟卡等；属于商务侧设计，与存储架构关系不大。

### 1.6 计费与存储设计的关系

Fly 的费目（2026-12-23 公布）【文档】：

| 项目 | 单价 | 计费口径 |
|---|---|---|
| CPU | `$0.0385` / vCPU-hour | 实际占用时间；等模型返回的空转不计 |
| 内存 | `$0.021875` / GB-hour | 实际触碰量；超过 16GB 后按预留量 |
| 磁盘（唤醒） | `$0.50` / GB-month | 唤醒状态下的在用数据量 |
| 磁盘（休眠） | `$0.02` / GB-month | 已写入、静止的数据（含 checkpoint 和 suspend image） |
| 对象存储请求 | `$1` / 200,000 次 | 每次写桶或列举等请求 |

默认 8 vCPU / 8GB，最高 16 vCPU / 32GB。高策博文举的官方测算：6 小时自主升级老项目 `$1.03`；30 个各 10GB 的休眠 Sprite 每月 `$6`（300GB × `$0.02`）；20 分钟 8 核全量构建 `$0.17`。

这套价格直接约束存储设计：**休眠几乎免费**（只有桶里的数据）、**唤醒态按在用数据量收费**、**对象请求单独计费**。因此块粒度、脏块合并和写放大不仅影响性能，也直接决定请求账单；这解释了为什么 SBD 要尽量少地产生桶访问（大块、缓存、异步合并、写时复制共享）【设计推导】。

### 1.7 与 Modal 的行业对照

高策博文引用的对照：Modal 的 VM 沙箱最早用 `virtio-fs` 把宿主机 ImageFS 透传进 VM，结果包管理器大量小文件 `stat`/改权限时反复跨 VM 边界，`bun install` 慢 3 倍；改成走 `virtio-blk` 的 `ImageFS-blk`，把目录和权限交回 guest 内核原生 ext4 后，速度提升近 12 倍。Fly（SBD）和 Modal 的落点不同——Fly 把翻译进程留在 VM 内，Modal 把块设备后端放在 VM 外——但原则一致：**在 microVM 场景里，不要在边界上模拟 POSIX 文件系统，给一块虚拟块设备 + 原生 ext4**【文档 + 二手】。

---

## 2. 问题一：SBD 的 NBD 是通过 FUSE 提供的吗？

### 2.1 结论

**不是。** 按 Fly 官方博客、Sprites 文档和高策博文的公开描述：

- SBD 通过 Linux 内核的 NBD（Network Block Device）协议把桶呈现为内核块设备（高策博文明确写 `/dev/nbd0`）；内核侧是 NBD 客户端，用户态对端是 `sbd serve`；上层 `mkfs.ext4` / `mount` 使用内核原生 ext4。
- FUSE 是另一条路径：VFS 把文件级操作（lookup/stat/open/readdir/rename/fsync 等）经 `/dev/fuse` 交给用户态文件系统进程；磁盘镜像 + loop 只是把“文件”再变回块设备的一种叠层做法。
- 1.0 的存储路径里有 JuiceFS（用户态文件系统，标准挂载经 FUSE）+ 磁盘镜像 + loop + ext4；2.0 把这层整个去掉，换成 NBD + 原生 ext4。会联想到 FUSE，多半是把 1.0 的实现或 `s3backer` / `nbdfuse` 之类工具和 SBD 混在了一起。
- **边界说明**：SBD 源码未公开。我们可以确认的是“内核接口是 NBD 块设备、ext4 在 guest 内核里、公开描述没有 FUSE”；无法从源码级排除 `sbd serve` 内部某些辅助逻辑使用 FUSE 的可能，但没有证据，公开架构也不需要它。

### 2.2 分层对比

```text
NBD（SBD 的路径）
  用户进程 → VFS → ext4（guest 内核） → /dev/nbdX（内核 nbd 客户端）
            ↕ socket（具体是 unix socket 还是 TCP 未公开）
          sbd serve（用户态） → 本地缓存 → 对象存储桶

FUSE（JuiceFS / s3fs / rclone mount 等路径）
  用户进程 → VFS → fuse 内核模块 → /dev/fuse → 用户态文件系统进程 → 对象存储桶
  （1.0 还在 FUSE 暴露的文件上再做一层 loop → ext4）

virtio-blk（Modal / microVM 外置块后端路径）
  用户进程 → VFS → ext4（guest 内核） → /dev/vdX（virtio-blk 驱动） → VMM/宿主机后端 → 存储
```

| 维度 | 内核 NBD | FUSE | loop（在 FUSE 文件上） | virtio-blk |
|---|---|---|---|---|
| 内核看到的对象 | 块设备 | 文件/目录等 VFS 对象 | 块设备（文件之上） | 块设备 |
| 内核接口/模块 | `nbd` + `/dev/nbdX` | `fuse` + `/dev/fuse` | `loop` + `/dev/loopX` | `virtio_blk` + `/dev/vdX` |
| 用户态对端 | NBD server（SBD 是 `sbd serve`） | FUSE 文件系统进程 | 文件名/文件 | VMM 及宿主后端 |
| 文件系统实现位置 | guest 内核（ext4） | 用户态进程 | 内核（挂载在 loop 上） | guest 内核（ext4） |
| 每个文件元数据操作是否跨边界 | 否，kernel ext4 处理；未命中才读块 | 是，交给用户态 FS | 是，经 FUSE | 否，kernel ext4 处理 |
| 典型代表 | SBD、nbdkit、s3backer NBD 模式 | JuiceFS、s3fs、rclone、ofs | csi-s3 的 s3backer 模式 | Firecracker/Cloud Hypervisor 块盘 |

### 2.3 证据与旁证

| 来源 | 原文/要点 | 能说明什么 |
|---|---|---|
| Fly《SBD: We Have a Filesystem at Home》 | “It takes a bucket and presents it to the Linux kernel as a block device, over NBD. The Sprite formats that device as ext4 and mounts it” | 明确内核接口是 NBD，FS 是 ext4；全文无 FUSE |
| 同上 | “A daemon inside the Sprite, `sbd serve`, answers the kernel’s block reads and writes from its own local cache, uploads dirty blocks to object storage in the background, and flushes on demand…” | `sbd serve` 是 NBD 对端，做块翻译/缓存/上传，不是文件系统进程 |
| 高策博文 | “直接利用 Linux 内核自带的 NBD（Network Block Device）协议，把对象存储桶作为一块块设备（`/dev/nbd0`）交给内核……上层直接挂载 Linux 内核原生的 ext4” | 二次确认 NBD 块设备 + 内核 ext4 |
| Fly《The Design & Implementation of Sprites》 | 1.0 用“hacked-up JuiceFS + 重写 SQLite 元数据后端”，在 JuiceFS 中放磁盘镜像，经 loop 挂 ext4 | 存在用户态 FS + loop 的是 1.0，不是 2.0 |
| Sprites 维护文档 | 环境变量 `SPRITE_STORAGE_DRIVER` 为 `sbd` 即新存储；checkpoint “mark a point in your disk’s history”，恢复接近重启耗时 | 2.0 的磁盘快照语义与 SBD 一致 |
| Hacker News 讨论（SBD 帖） | 有评论类比 Archil/ZeroFS，有人建议改用 `ublk` 替代 NBD；没有作者反驳“NBD 不是 FUSE” | 社区理解同样是内核块设备路线；未出现 FUSE 说法 |

### 2.4 为什么容易混淆

几个相邻概念经常被放在一起，但方向不同：

| 名称 | 方向/作用 | 是否等于 SBD |
|---|---|---|
| `nbdfuse` | 把一个 NBD 设备或导出挂成 FUSE 文件系统里的一个文件（NBD → FUSE 文件） | 方向相反；SBD 是 bucket → NBD 块设备 |
| `s3backer` | 把 S3 桶做一个固定大小单文件（FUSE），可选 NBD 模式；上面再放文件系统 | 是 SBD 的前辈思路之一，但常见部署是 FUSE 单文件 + loop，且未见快照/Fork 能力 |
| `nbdkit` 的 S3 插件 | 直接用 nbdkit 暴露 S3 对象为块设备，支持按 `object-size` 分块；小块写要读改写 | 说明“S3 → NBD”并不需要 FUSE；该插件只是基础组件，缺少快照、写回缓存和一致性协议 |
| `csi-s3` 的 s3backer mounter | s3backer 通过 FUSE 挂出一个 `file`，再 `mkfs.xfs` 并挂载；固定用 `/dev/loop0` | 是“块近似效果经由 FUSE + loop”的例子，作者明确标为实验性、节点异常可能损坏卷 |
| JuiceFS | 元数据库 + 对象存储 chunks → FUSE/SDK 暴露 POSIX | 1.0 用的正是这一层；2.0 已移除 |
| `virtio-fs` vs `virtio-blk` | VM 边界上的文件系统级透传 vs 块设备 | Modal 的对比说明同类原则，不是 NBD/FUSE 之争 |

另外两者确实有共性：都是“内核把 I/O 交给用户态服务”，每笔 I/O 都有内核↔用户态切换成本；但 NBD 在块层，FUSE 在 VFS 层，语义、调用次数和缓存位置完全不同。

### 2.5 尚未公开、无法确认的部分

- NBD 连接方式（unix socket / TCP / netlink）、是否多连接/io_uring。
- 块/对象粒度（例如 4K、64K、1MB 或按 extent 聚合）、稀疏与零块跳过策略、压缩/加密。
- 元数据的具体格式（manifest 树、块映射对象、checkpoint catalog 如何原子提交）。
- 本地缓存结构（内存页缓存与 NVMe 各自容量、脏块阈值、是否 writeback 先回包、fsync/FLUSH 批量策略）。
- checkpoint 是否冻结 I/O、如何保证 ext4 一致视图、300ms 的口径。
- 编排器单写者 fencing 的具体实现（lease？代际？网络隔离？宿主机下线？）。
- `sbd serve` 的崩溃检测与自动重启流程细节。

这些不影响第 2.1 节的结论（接口层是 NBD，不是 FUSE），但会影响性能与可靠性评估；下面第 3 节的方案都要自己定义这些细节。

### 2.6 这个区分为什么重要

- **元数据性能**：ext4 在 guest 内核里处理 `stat`/`rename`/权限/xattr/目录遍历/文件锁，不到用户态；只有块缓存未命中和写回才经过 NBD。FUSE 路径下，每次需要用户态参与的文件操作都要跨边界（内核有部分缓存，但包管理器/小文件 `stat` 风暴仍会放大往返）——Modal 的 3 倍/12 倍数据就来自这里。
- **NBD 仍有成本**：未命中缓存的每笔块 I/O 仍要经过 NBD socket 往返；NBD 的块请求合并、批量/预读、多连接和本地缓存设计决定实际 IOPS/吞吐。`ublk`（基于 io_uring 的用户态块驱动）是同一层的备选接口，HN 评论也提到它；是否采用要单独压测。
- **正确性边界清晰**：NBD 只承诺块语义；文件系统一致性由 ext4 journal + FLUSH/FUA 语义保证。因此 NBD 服务端必须正确实现 write cache/flush/FUA，否则崩溃后 ext4 也救不了。SBD 把校验和“daemon 死了就重启整机”作为 fail-stop 底线。

---

## 3. 问题二：Kubernetes 上能否通过 OpenDAL 实现类似效果？

### 3.1 结论与组件拆解

**可以做到“架构同构、效果大致等价”，但 OpenDAL 只覆盖其中最薄的一层——对象存储访问。** 把 SBD 拆成组件后更容易看清工作量：

| SBD 部件 | 作用 | K8s 上的替代 | OpenDAL 能否直接覆盖 |
|---|---|---|---|
| NBD 内核客户端 + `/dev/nbdX` | 把块设备呈现给内核 | 节点开启 `nbd` 模块，CSI node plugin 创建/发布 `/dev/nbdX`；或 microVM 里改用 virtio-blk | 否 |
| `sbd serve` | 处理 NBD 读写、本地缓存、脏块后台上传、按需 flush、校验 | 节点 DaemonSet（或每卷 helper）里的自研守护进程；Rust 可用 `nbd` / `tokio-nbd` / `nbd-netlink` + OpenDAL | 仅对象读写；NBD/缓存/flush 要自写 |
| 块→对象映射与块位置元数据 | 把逻辑块翻译成桶里的对象/区间 | 自定块格式 + manifest；见 3.4 | 提供 put/get/list/delete；格式自定 |
| 本地缓存 | 读缓存 + 脏块写回缓冲 | 节点 NVMe（hostPath/emptyDir/本地 LVM）+ 内存缓存 | CacheLayer / foyer 只做读缓存；写回缓存自写 |
| 对象存储桶 | 唯一持久层 | S3 / S3 兼容 / OSS / COS / GCS / Azure Blob 等 | **是**：统一 API、重试、条件写等 |
| checkpoint catalog / 卷版本 | 快照、恢复、Fork 的元数据 | 桶内 catalog + K8s VolumeSnapshot / VolumeSnapshotContent CRD | 只能存对象；语义自写 |
| 单写者保证 | 防止同一卷双写 | CSI attach/detach + 访问模式 + **自研 fencing** | 条件写原语可用于 CAS；协议自写 |
| 完整性校验 + fail-stop | 防止静默损坏 | 自写校验 + I/O 失败即停 + 重建挂载 | 可存校验值 |
| CSI 集成 | 供应、发布、快照、扩容 | 自研 CSI controller/node plugin + external sidecar | 否 |
| 编排与热池、休眠唤醒 | 1–2 秒启动、空闲休眠 | K8s 调度 + Pod 生命周期 +（可选）自研 Sandbox CRD/热池 | 否 |

一句话：**OpenDAL 解决“怎么读写各种对象存储”，SBD 其余 80% 的问题（块设备、缓存、提交协议、fencing、快照、CSI）它都不提供。**

### 3.2 OpenDAL 能提供什么、边界在哪

以 OpenDAL 0.60.0（2026-12-08 发布）的文档/源码为准【文档 + 源码】：

| 能力 | 现状 | 在本方案中的用法/注意点 |
|---|---|---|
| 统一对象存储访问 | 是；S3 及 S3 兼容、GCS、Azure Blob、本地 fs 等，Rust 核心 + 多语言绑定 | 守护进程通过 `Operator` 做 put/get/range read/list/stat/copy/delete；天然支持多后端 |
| 重试/超时/并发/可观测性 layer | 是；Retry、Timeout、Tracing、ConcurrentLimit 等可叠加 | 放在 CacheLayer 之前用 Retry（缓存层文档特别提醒重试层顺序，避免部分读后重开混合版本） |
| 条件写 | 是，但后端相关；`WriteOptions` 有 `if_match`、`if_none_match`、`if_not_exists`、`if_not_changed`、`if_version_match`、`if_version_not_match`；服务不支持时返回 `Unsupported`，不会静默忽略 | 用于 `head`/manifest 的 CAS 提交。S3 支持 `if_match` 和通配的 `if_not_exists`，不支持任意 ETag 的 `if_none_match`（S3 API 限制）；GCS 走 generation，Azure 走 If-Match；issue #7889（2026-07 开，2026-08-26 关）记录了 S3/GCS/Azure 的支持差异与补齐计划，具体支持情况以当前版本 capability 为准。S3 兼容后端（MinIO、R2、OSS、COS 等）必须逐家实测 capability |
| 读缓存 `CacheLayer` | 是；`CacheLayer::new(cache_operator)` 缓存对齐的读块（默认 chunk 1 MiB），要求源对象有可验证身份（不可变 version、强 ETag、或 last_modified+content_length）；单路径写会失效；只处理读 | 块对象不可变，很适合作为缓存源；cache operator 可用本地 fs 或 foyer；它**不是写回缓存**，不解决脏块队列/flush |
| foyer 服务 | 是；内存 + 磁盘混合缓存（`memory`、`disk_path`、`disk_capacity` 等） | 可作为本地读缓存 operator 的现成实现；同样不管脏写 |
| 块设备/NBD/写回缓存/FLUSH | 否 | 自写；不要指望 OpenDAL 自动做一致性 |
| 快照/CoW/Fork/GC/配额 | 否 | manifest + catalog + GC 自写；OpenDAL 只存对象 |
| 单写者 fencing/锁 | 否（只有条件写原语） | 用条件写做 epoch CAS；完整协议自写 |
| CSI / VolumeSnapshot | 否 | 自研或包装现有 CSI |
| 文件级 FUSE | 实验性：`ofs`（crates.io 0.0.23，2025-07，WIP，仅 Linux 的 fs/s3）与 `opendal-yinyang`（状态 active redesign，Linux FUSE Managed/Direct Mount 实验性） | 只适合“文件级 POSIX”原型；不是块设备，不能直接给出 ext4 + 块快照语义 |

截至 2026-12-27 检索，OpenDAL 官方仓库与 `apache` 组织下未发现 NBD/块设备子项目；GitHub 代码检索也没有成熟的 “OpenDAL + NBD” 集成。因此 3.3 的 NBD 守护进程需要自研或基于通用 NBD 库组装。

### 3.3 K8s 目标架构（方案 A：自研 CSI + 节点 NBD）

```text
控制面
  kube-apiserver / external-provisioner / external-snapshotter / external-attacher
        │  CSI Controller RPC（CreateVolume、CreateSnapshot、CreateVolumeFromSnapshot、DeleteVolume…）
        ▼
  CSI Controller（Deployment）
        └─ 通过 OpenDAL 写/改桶里的卷 manifest、head、snapshot catalog

节点数据面
  kubelet → CSI Node Plugin（DaemonSet，privileged）
        ├─ 每卷 sbd-like 守护进程（Rust + OpenDAL；或复用 ZeroFS 的 NBD 实现思路）
        │     ├─ NBD server（unix socket）←→ 内核 nbd 客户端 /dev/nbdX
        │     ├─ 本地缓存/脏块队列（节点 NVMe + 内存）
        │     └─ OpenDAL Operator → 对象存储桶
        └─ 发布卷：Filesystem PV = 在内核里 mkfs/mount ext4 后 bind mount 到 Pod；
                    Raw Block PV = 把 /dev/nbdX 节点 bind mount 给 Pod
```

说明：

- **文件系统 PV 路径**：CSI node plugin 第一次使用时创建 ext4（最好从预格式化的“基础 manifest”克隆，避免空卷 `mkfs.ext4` 产生大量块写入/请求），`NodeStageVolume` 挂到 staging 路径，`NodePublishVolume` bind mount 进 Pod。ext4 是节点内核的驱动，Pod 里看到的是普通目录；agent 进程不需要特权，也不需要知道 NBD 存在。
- **Raw Block PV 路径**：CSI 把 `/dev/nbdX` 作为块设备 bind mount 给 Pod，由 Pod 自己 `mkfs`/`mount`（Pod 内需要相应权限）或用裸盘。更接近“给虚拟机一块盘”，但宿主机仍共享内核。
- **身份与设备管理**：每个卷一个 NBD 设备号；内核 NBD 模块参数 `nbds_max` 默认 16、`max_part` 默认 0（内核文档），高密度节点要显式调大 `nbds_max` 并管理 `/dev/nbd*` 分配、避免与其他使用 NBD 的组件冲突。
- **守护进程位置**：放在 CSI node plugin DaemonSet 或独立节点 DaemonSet（推荐）；每次 I/O 走 NBD socket。也可以做 per-volume 特权 Pod，但设备节点/模块/缓存隔离更麻烦。
- **microVM 场景（更接近 Sprites 隔离）**：若 agent 跑在 Kata / Cloud Hypervisor / Firecracker 等 microVM 里，不要用 NBD 跨容器内核，而是在 VM 边界给 `virtio-blk`，由宿主机侧或 guest 侧的翻译进程接 OpenDAL（等价于 SBD 把 `sbd serve` 放进 VM 的做法）。这样每个 VM 有独立内核，隔离性接近 Sprites；代价是引入 microVM 运行时和 virtio 后端管理。
- **FUSE 快速原型（方案 B）**：直接用 OpenDAL + FUSE（`ofs`/`yinyang` 或自写 FUSE FS）给 Pod 挂目录。实现量最小，但文件级操作跨边界、没有内核 ext4 的元数据性能，也没有块级快照/Fork；只适合读多写少或验证对象访问层。

### 3.4 必须自研的核心：对象布局、提交协议与 fencing

以下是设计建议，**不是 SBD 已公开的内部格式**【设计推导】。目标是复刻 SBD 的关键不变量：一个桶、一个提交点、绝不引用缺失块、显式单写者。

**桶内布局示例：**

```text
bucket/
  volumes/<vol_id>/
    head                                  # {epoch, manifest, etag, updated_at}：唯一提交点，CAS 更新
    manifests/<version>.json              # 不可变；逻辑容量、块映射(chunk→对象/区间/校验和)、父版本
    chunks/e<epoch>/<chunk_id>            # 不可变块对象；按 epoch 隔离旧写者
    checkpoints/<checkpoint_id>.json      # checkpoint 目录项，指向某个 version
  gc/                                     # 可选：GC 扫描游标/候选列表
```

- **提交协议：先传块，再提交 manifest。** 脏块写入以不可变对象 PUT 到 `chunks/e<epoch>/...`；FLUSH/FUA 或快照时，等待所有依赖块 PUT 成功后，用一个条件写更新 `head`（或写不可变版本 + CAS 指针）。这样任何时刻 `head` 引用的 manifest 只会指向已经存在的对象——直接消除了 1.0 “元数据指向 404 块”的故障模式。崩溃发生在块上传后、manifest 提交前，只会留下孤儿对象，交给 GC。
- **FLUSH/FUA/ext4 语义**：普通写可以先 ACK 到易失缓存（在设备声明有 write cache 的前提下符合块设备语义）；`fsync`/ext4 journal barrier 下发的 FLUSH/FUA 必须等块上传完成并提交 manifest 后才能回成功；否则掉电/进程重启后 ext4 会认为已持久化的数据消失，甚至损坏。`sbd serve` 崩溃时应该 fail-stop（NBD 报 EIO、拆掉设备、让 Pod 重启并从 manifest 恢复），而不是继续服务一个状态不明的缓存。
- **校验与 fail-stop**：每个块对象带校验和（manifest 记录或对象元数据）；读回校验失败时返回 I/O 错误，不把坏数据交给 ext4；恢复流程从 `head` 重新建立缓存。
- **快照**：崩溃一致快照可以直接记录当前 `head` 指向的 manifest（不包含未提交缓存）；应用一致快照需要先 flush + 短暂冻结（暂停 NBD 队列或 `fsfreeze`）再提交版本，之后恢复。CSI `CreateSnapshot` 没有自动通知 guest 冻结的机制，因此需要自定义控制通道（CSI controller → 节点守护进程 RPC）或只承诺崩溃一致性。
- **Fork / Clone**：`CreateVolume` 从快照/卷克隆时，新卷的 manifest 直接引用相同的不可变 chunks（共享存储），写入时落到新卷自己 epoch/版本的 chunks（CoW）；不复制数据。K8s 侧通过 `VolumeSnapshot` + `CreateVolume(source.snapshot)` 或 volume clone 暴露。
- **GC**：不可变 chunks 共享后不能简单按卷删除。建议 mark-and-sweep（从所有卷的 head/snapshots/catalog 出发可达集合，配合 list 对象清理不可达者），或维护引用计数（需要原子更新，复杂）；GC 不要影响活跃写者与正在 Fork 的卷。
- **原位恢复**：SBD 的 restore 是卸载文件系统、把同一卷回退到旧版本、再重新挂载；对应到本方案的模型，就是让同一卷的 `head` 指回旧 manifest 后重新挂载。CSI 标准流程是从快照新建卷，不提供“原地回退同一 PV”。若需要 Sprites 式 restore，需要额外 admin API/控制器：卸载卷 → fence 当前写者 → `head` 指向旧 manifest → 清缓存 → 重新挂载。

**单写者 fencing（最容易低估的部分）：**

- K8s 的 `ReadWriteOncePod`（v1.29 起 Stable，仅 CSI 卷）保证“全集群只有一个 Pod 能挂这个 PVC”，`ReadWriteOnce` 只约束到节点；CSI `ControllerPublishVolume`/VolumeAttachment 在正常流程下也防止多节点挂载。但这些是 **API/调度层的约束**：节点与 apiserver/etcd 分区、Pod 被 force delete、kubelet 失联超时后控制器把卷挂到新节点时，旧节点上的守护进程可能还活着并继续向同一个桶写——它不知道自己的租约已失效。
- 因此需要一个**存储层可验证的 fence**，例如：
  - 卷的 `head` 带 `epoch`；新写者启动时用条件写把 `epoch` 从旧值 CAS 到新值（`if_match(prev_etag)` 或针对新建卷的 `if_not_exists`）。
  - 旧 epoch 的块对象写在 `chunks/e<old_epoch>/` 下，不会污染新 epoch；旧写者的 manifest 提交因为 `if_match` 失败而无法改变 `head`。一旦提交失败，旧守护进程必须立即 fail-stop（停止回包、拆设备），不能继续以本地缓存服务。
  - 若底层对象存储不支持可靠的条件写，就需要所有写路径经过一个能做 fencing 的网关/协调服务（性能与可用性成本高），或者依赖云厂商的节点强隔离（确认旧实例已关机/断网）。K8s `Lease` 对象本身不是 fence：节点可以和 apiserver 分区但继续访问对象存储。
- SBD 把这部分交给 Fly 的编排器；在 K8s 上必须自己补上，且测试故障注入（kill -9、断网、双节点同时启动同名卷）。

### 3.5 K8s 适配清单与典型坑

| 项 | 说明/风险 |
|---|---|
| 内核与设备 | 节点需加载 `nbd` 模块并暴露 `/dev/nbd*`；`nbds_max` 默认 16，高密度节点要调大；NBD 设备分配/回收要做分配器；容器运行时/其他存储可能也占用 NBD 设备 |
| 权限 | CSI node plugin 需要 privileged 或等价能力（`CAP_SYS_ADMIN`、host `/dev`、host mount namespace、unix socket 目录、NVMe hostPath）；ext4 挂载发生在节点内核 |
| CSI 接口面 | controller：`CreateVolume`/`DeleteVolume`/`CreateSnapshot`/`DeleteSnapshot`/`ControllerGetCapabilities`（可选扩容）；node：`NodeStageVolume`/`NodeUnstageVolume`/`NodePublishVolume`/`NodeUnpublishVolume`/`NodeGetVolumeStats`；配 external-provisioner、external-attacher、external-snapshotter、node-driver-registrar |
| 访问模式 | Filesystem PV 推荐 `ReadWriteOnce`/`ReadWriteOncePod`（单写者）；块卷同理；多写者不支持（和 SBD 一样，ext4 不能双写） |
| 快照 API | K8s `VolumeSnapshot` 需要安装 snapshotter CRD/sidecar；CreateSnapshot 的一致性等级（崩溃一致 vs 应用一致）要在 StorageClass/文档里写清；`NodeFreeze` 一类新 CSI 能力按所用 K8s/CSI 版本确认 |
| 节点故障/重调度 | Pod 被调度到新节点 → 缓存全冷；旧节点失联时 K8s attach/detach 可能等待数分钟或需要 force detach；必须配合 3.4 的 fence 与告警；云上最好配合节点关机/实例终止做双保险 |
| 存储容量与配额 | 逻辑容量可虚标（thin），实际占用要按写入块统计；配额/限速需要在守护进程或对象前缀层做；K8s PVC capacity 本身不强制 |
| 本地缓存 | 缓存放宿主 NVMe 需管理目录配额、清理策略、节点磁盘压力；缓存丢失 = 冷读变慢、未 flush 数据丢失（与 ext4 语义配合时一致）；多租户缓存目录隔离 |
| 安全隔离 | 普通 K8s 容器共享宿主内核，NBD 守护进程与 ext4 都在宿主内核里；不可信 agent 代码需要 microVM（Kata/CH/Firecracker）或单独评估 gVisor 对块设备接口的支持。Sprites 的 Firecracker 隔离核容器方案不同 |
| 可观测性 | 每卷对象请求数（GET/PUT/DELETE）、脏块积压、FLUSH 延迟、重试、缓存命中率、读取校验失败、epoch/fence 冲突；这些直接对应账单与正确性 |
| 恢复语义 | CSI 标准不提供“原地回退同一卷”；Sprites 式 restore 需自定义接口；删除快照/父卷时共享块要被 Fork 保持，注意 `checkpoint_pinned` 类似语义（Sprites 文档已有） |

### 3.6 性能与成本预期

没有实测数据；下面是从架构推导出的“成本落在哪”【设计推导】：

| 操作 | 路径 | 预期与注意点 |
|---|---|---|
| `stat`/`rename`/`chmod`/`xattr`/`readdir`/文件锁 | kernel ext4 + 页缓存 | 不跨用户态（除非元数据块未缓存）——这是相对 FUSE 的主要优势；冷目录遍历会读 inode/dir 块，需要 NBD 预读/缓存 |
| 命中缓存的读 | 内核页缓存 / daemon 内存 / NVMe | 接近本地盘；缓存容量决定冷热体验 |
| 未命中缓存的读 | NBD → daemon → 对象 GET | 延迟由对象存储 GET 决定；ext4 可能发 4K 级请求，应做块合并、预读、范围读取；`CacheLayer` 可按对齐块缓存并校验 |
| 写 | 脏块进易失缓存，后台上传 PUT | 普通写可以很快；`fsync`/barrier 要等上传 + manifest 提交，延迟落在对象存储 PUT 往返；ext4 journal 会周期性触发 barrier |
| `mkfs.ext4` 新卷 | 大量元数据块写入 | 避免每次现场 `mkfs`；从预格式化的基础 manifest 克隆/写时复制 |
| 快照 | flush + 写 catalog/manifest | 若与 SBD 类似只记版本，接近毫秒级；依赖脏块是否已 flush |
| Fork/Clone | 写新卷 head/manifest | 接近元数据操作；共享未改块，不复制数据；受对象请求与控制器并发限制 |
| 冷启动/换节点 | 缓存全空，按需加载 | 首轮命令慢；Sprites 维护文档在存储迁移场景也描述了首轮访问变慢；可考虑基础镜像热缓存/共享缓存 |
| 成本 | 存储字节 + 请求数 | 小块随机写会放大 PUT 次数与读改写；块越大写放大/冷读越多，块越小请求越多；Fly 单列 `$1/200k` 请求说明这一项不可忽视 |

PoC 至少要覆盖的验证项：

- `fio`：4K 随机读写、128K 顺序读写，缓存冷/热、单卷/多卷；记录 IOPS、延迟 p50/p99、对象请求数。
- 真实工作负载：`npm ci`/`bun install`、`git status`/`git clone`、内核或 Go 项目全量编译、SQLite 读写。
- 崩溃注入：写中途 kill -9 daemon、断网、STONITH 空白窗、节点重启后恢复；核对 ext4 一致（`fsck`）与最近成功 `fsync` 不丢。
- 双写者测试：两台节点同时挂同名卷/同 epoch，确认旧写者无法提交且 fail-stop。
- 快照/Fork：快照时延、Fork 1/100/1000 个的时延与对象请求、共享块 GC 正确性、删除父卷后 Fork 可用。
- 规模：单节点 NBD 设备数、并发卷数、页缓存与 NVMe 占用、`nbds_max` 调整。

### 3.7 现成方案对照

| 方案 | 形态 | NBD/块设备 | 快照/Fork | K8s 集成 | 与目标的关系 |
|---|---|---|---|---|---|
| **ZeroFS**（Rust，AGPL-3.0，约 3.2k stars，2026-12-27 检查） | S3 兼容桶为主存储，NFS/9P/NBD 三个服务共用一个用户态进程；数据压缩+加密；内存/磁盘缓存 | 有 NBD，带 TRIM；FLUSH/FUA 在数据持久后回包 | 无单卷/块级快照与 Fork 的证据；有 HA leader/standby（数据 db 的 writer epoch 独立于时钟 fence 旧 leader） | 自带 `zerofs-csi`，但只支持 FUSE（9P）mount：不支持块卷、无单卷快照、不强制容量、FUSE mount 随 node plugin 重启而断 | 最接近的开源参考/部分复用对象：NBD 持久性语义、epoch fencing、CSI 局限都值得读；要用它的数据面还得自己补块 CSI 与快照 |
| **s3backer** | FUSE 单文件 + 可选 NBD 模式；块缓存（可落盘）、MD5 缓存、加密/压缩 | 有（NBD 模式） | 未见快照/Fork；不支持同时读写挂载且不检测，靠使用者保证单写者 | csi-s3 用 FUSE+loop 包装，标为实验性 | 证明“S3→块设备”可行，但缺快照、fencing、多写者协议；不能直接作为 SBD 等价 |
| **csi-s3**（已停止维护） | CSI + FUSE mounter（rclone/s3fs/goofys），s3backer 模式为 FUSE 单文件 + `/dev/loop0` + xfs | 非内核 NBD；s3backer 走 FUSE+loop | 无 | 有 CSI，但 README 明确实验性、节点或 CSI Pod 意外停机可能损坏卷 | 反面教材：FUSE+loop 方案在 K8s 节点故障模型下很难保证一致性 |
| **JuiceFS** | 元数据库 + 对象存储 chunks → FUSE/SDK POSIX | 非块设备（另有独立产品形态，需另评估） | 文件系统级快照/元数据 clone | 有 CSI（FUSE） | Sprites 1.0 的教训来源；小文件元数据需要独立数据库，运维面比 SBD 大 |
| **Archil** | 商业托管 POSIX 文件系统，数据以原生 S3 对象存在客户桶；支持 branches/checkpoints/S3 API | 非 NBD；通过其客户端/FUSE | 有 branches/checkpoints | 通过 FUSE 接入各类沙箱（E2B/Daytona/Modal 等） | 如果接受托管、目标是 POSIX 工作区而非自建块存储，是省事选项；不是 OpenDAL 自建路线 |
| **OpenDAL `ofs` / `opendal-yinyang`** | OpenDAL 之上的用户态文件系统/FUSE 实验项目 | 无块设备 | 按各自实验设计，非块级 | 无内置 CSI | 快速原型文件级挂载可以评估；不能当 SBD |
| **nbdkit S3 插件** | nbdkit 插件把 S3 对象当磁盘镜像 | 有 NBD | 无 | 无 | 基础组件/实验；小块写要读改写，缺缓存与快照协议 |
| **Rust 生态组件** | `nbd` 0.3.1、`tokio-nbd` 0.3.0、`nbd-netlink` 0.3.0、`libublk` 0.5.1 | NBD/ublk | — | — | 自研守护进程的现成积木；`ublk` 可作为 NBD 的替代内核接口评估 |

### 3.8 建议路线

**若目标是做 Sprites 式块存储（推荐分阶段）：**

1. **P0 原型（单集群、单写者、崩溃一致）**
   - 用 Rust 写一个最小守护进程：`nbd`/`nbd-netlink` 暴露 `/dev/nbdX`；OpenDAL 接 S3/MinIO；不可变 chunk + 版本 manifest + `head` CAS；内存/NVMe 写回缓存；FLUSH/FUA 等上传+提交后回包；读校验。
   - K8s 上先不管 CSI：用 privileged DaemonSet/Pod + hostPath，验证 ext4 挂载、kill -9、断网、冷重启；再补 CSI node/controller 和 external sidecar。
   - 预格式化基础 manifest，避免新卷 `mkfs` 写放大。
2. **P1 生产化**
   - 完整 CSI（Filesystem + Raw Block、VolumeSnapshot/Clone、统计/配额）、GC、epoch fencing + 节点故障策略、卷扩容、监控指标、故障注入回归、性能与请求成本调优。
   - 决定是否支持应用一致快照（控制通道 freeze）以及原位 restore。
3. **If microVM isolation**：把数据面移到 virtio-blk 后端（或把类似 `sbd serve` 的进程放进 microVM），NBD 不再是主要边界；这更接近 Sprites 2.0 的整体形态。

**Go / No-Go 检查表：**

- 选定的对象存储是否对 `If-Match`/`If-None-Match` 等条件写提供强一致语义？不支持时是否有可靠 fencing 网关或节点强隔离？
- 能否承受 `fsync` 路径上的一次或多次对象存储 PUT 延迟？目标工作负载是元数据密集/小文件多，还是顺序大文件为主？
- 节点故障、网络分区、force delete 时由谁保证旧写者停止？有没有强隔离（关机/断网）可用？
- 是否必须 agent 隔离？如果是不可信代码，普通容器共享内核可能不够，应直接走 microVM + virtio-blk。
- 是否需要“原地 restore 同一卷”和“秒级 Fork 上千”的语义？标准 CSI 只给新建卷恢复；要这些能力得自建控制面。
- 团队是否接受维护 NBD 守护进程、CSI、GC、对象存储一致性测试的长期成本？若否，优先评估 ZeroFS 的 NBD 数据面改造或 Archil/JuiceFS 等托管/文件系统方案。

**一句话建议**：OpenDAL 很适合作为这个系统的“对象存储客户端 + 条件写 + 读缓存”；但不要从 OpenDAL 的 FUSE 项目出发去找 SBD 等价物。真正需要复刻的是 SBD 的约束——**一个 daemon、一个桶、一个提交点、唯一写者、块级 CoW 版本**——再决定这些约束由自研守护进程还是 ZeroFS 之类现成实现来承担。

---

## 4. k3s 测试验证方案（待执行）

### 4.1 结论与边界

可以在 k3s 上验证，且 k3s/自建节点通常比托管 K8s 更适合：节点内核可控，可加载 `nbd` 并运行 privileged CSI node plugin；控制面使用标准 CSI、VolumeSnapshot、`ReadWriteOncePod`。验证分两层：**单节点**（WSL2 或 k3d）证明 NBD、ext4、CSI、快照和崩溃恢复路径；**多节点 Linux VM** 才能验证节点分区下的旧写者 fencing、真实故障切换与隔离。k3d 多个“节点”共享同一个宿主内核和全局 NBD 设备，不能用于 fencing 结论【设计推导】。个人开发者不搭完整 K8s 时的 CRI/CSI 更低成本验证选项（critest、csi-sanity、单节点 k0s/k3s 等）见 [该文档](./cri-csi-low-cost-validation-for-individual-developers.md)。

### 4.2 前置条件

| 项 | 要求 | 说明 |
|---|---|---|
| k3s 版本 | ≥ v1.29（建议最新 v1.3x） | `ReadWriteOncePod` v1.29 起 Stable，仅对 CSI 卷生效 |
| 节点内核 | Linux + `nbd` 模块 + ext4 | `sudo modprobe nbd nbds_max=64`；持久化：`/etc/modules-load.d/nbd.conf` 写 `nbd`，`/etc/modprobe.d/nbd.conf` 写 `options nbd nbds_max=64`；确认 `/dev/nbd*` 存在 |
| 权限 | CSI node plugin privileged；hostPath `/dev`、`/sys`、`/var/lib/kubelet`、NVMe 缓存目录 | 需要 mount propagation；Filesystem PV 与 Raw Block PV 都依赖 |
| 对象存储 | 较新的 MinIO 或 AWS S3 等支持条件写的后端 | 先做 `If-Match` / `If-None-Match` 条件写符合性测试；旧 MinIO 出现过忽略条件的 bug（#20318、#21526） |
| 快照 API | external-snapshotter 的 CRD + snapshot-controller；CSI 配 csi-snapshotter sidecar | k3s 默认不带，需自装；用 `kubectl get crd \| grep volumesnapshot` 确认 |
| CSI sidecar | external-provisioner、external-attacher、node-driver-registrar、external-snapshotter | 自研 CSI controller/node plugin 配套 |
| 缓存位置 | WSL 根 ext4 或节点 NVMe | 不要用 `/mnt/d`（9p/NTFS）或网络盘放缓存/MinIO 数据 |

### 4.3 测试拓扑

- **单节点**：WSL2 内原生 k3s 或 k3d（node 容器 privileged + 注入宿主 `/dev/nbd*`）；跑通 NBD、CSI、PVC、VolumeSnapshot、kill -9。
- **多节点**：3 台 Linux VM（k3s server + 2 agents；2C4G+ 较稳，对象存储可外置）；每台加载 nbd；用 iptables/tc 模拟分区与慢对象存储；如需控制面 HA 再加 `--cluster-init`。
- **本机环境记录（2026-12-27 检查）**：WSL2 Ubuntu-22.04，内核 `6.18.40.1-microsoft-standard-WSL2` 自带 `/lib/modules/6.18.40.1-microsoft-standard-WSL2/kernel/drivers/block/nbd.ko`；当时未加载（无 `/dev/nbd*`，需 `sudo modprobe`，sudo 需密码）；Docker 27.3.1 运行中、systemd 正常、6 vCPU / 11 GiB、根 ext4 约 1TB；未安装 k3s/kubectl/k3d。可作为单节点验证起点。

### 4.4 分阶段验证清单

| 阶段 | 内容 | 验收标准 |
|---|---|---|
| 0. NBD 冒烟（无需 k3s） | `modprobe nbd` → nbdkit memory/S3 或最小 NBD daemon → `/dev/nbd0` → `mkfs.ext4` → mount → `fio`；kill -9 daemon | 块设备可挂载；daemon 异常后 I/O 报错（fail-stop），重启后 `fsck` 干净 |
| 1. 单节点 k3s | 原生 k3s 或 k3d + MinIO + privileged DaemonSet/CSI；PVC、raw block、Pod 重启、`ReadWriteOncePod`、VolumeSnapshot/Clone | 数据跨 Pod 重启保留；快照/克隆/恢复可用；RWO-Pod 生效（仅 CSI PV） |
| 2. 崩溃与故障注入 | kill -9、删除/篡改 chunk、MinIO 短暂停机、tc netem 增加 PUT 延迟、节点重启 | 不把坏块交给 ext4；manifest 不引用缺失块；最近成功 fsync 不丢；无静默损坏 |
| 3. 多节点 fencing | 旧节点用 iptables 阻断 apiserver、保留对象存储连通；force delete Pod；新节点接管；节点关机/重启；冷缓存首读 | 旧 daemon 的 `head` CAS 失败并 fail-stop；无同时写；新写者正常提交；记录冷启动延迟 |
| 4. 性能与隔离（可选） | fio 4K/128K 冷热缓存、fsync p50/p99、npm/git、快照/Fork 时延与对象请求数；microVM（Kata/Firecracker，需 `/dev/kvm`） | 与本地盘/FUSE 基线对比；得到请求成本与吞吐/延迟数据；决定是否走 virtio-blk + microVM |

操作要点：

- **NBD 冒烟**：`sudo modprobe nbd nbds_max=64; ls -l /dev/nbd0`；用 nbdkit（memory 或 S3 插件）或最小 NBD daemon，经 `nbd-client` 或 netlink 连接 `/dev/nbd0`。
- **崩溃后检查**：`fsck.ext4 -fn` / 重新挂载后校验；用脚本核对 manifest 引用的对象在桶中均存在。
- **多节点分区测试**：iptables 阻断旧节点到 apiserver/kubelet 端口，保留到对象存储与镜像仓库的流量；`kubectl delete pod --grace-period=0 --force`；观察新 Pod 调度与旧 daemon 日志（CAS 失败、fail-stop）。

### 4.5 k3s 与测试环境坑

- k3s 默认不带 VolumeSnapshot CRD/snapshot-controller（以 `kubectl get crd` 为准），需自行安装 external-snapshotter；CSI 驱动还需 csi-snapshotter sidecar。
- `ReadWriteOncePod` 只约束单 Pod 挂载且只支持 CSI 卷；它不是存储层 fence，fencing 仍依赖 epoch + 条件写/网关/节点强隔离。
- `nbds_max` 默认 16 且在模块加载时固定；测试多卷前调大。
- MinIO 条件写按版本可能有 bug（#20318、#21526）；fencing 测试前先做双写者 CAS 符合性测试，不通过就换 AWS S3 或在写入路径加网关。
- 原生 k3s 在 WSL/systemd 环境中注意 swap（kubelet `fail-swap-on`）与 Docker 网络/iptables 共存；数据放 WSL ext4。
- k3d 节点容器共享宿主内核与全局 NBD 设备；多 agent 只适合测调度/接口，不用于 fencing/隔离结论。
- WSL 虚拟盘性能不代表 NVMe；用 `fio --direct=1`，冷读前清 page cache 或重启节点。

---

## 5. 未验证与限制

- **SBD 未开源**：文中关于 SBD 的结论基于 Fly 两篇官方博文、Sprites 文档与高策博文；传输方式、块/对象大小、缓存与 fence 实现、checkpoint 细节均未公开，第 3 节中的桶布局/提交协议/fencing 方案是推导，不代表 Fly 实现。
- **未做原型与压测**：所有性能/成本判断为机制推导；引用的数字（1–2 秒创建、约 300ms 快照、恢复约 1 秒/约 2 倍提升、临时盘约 250MB/s、Modal 3 倍/12 倍）来自公开文章/文档，未独立复测。
- **OpenDAL 版本敏感**：0.60.0（2026-12-08）；条件写能力因后端而异，使用前需查 `Capability` 并实测；S3 的任意 `if_none_match` 不是通用能力；`ofs`/`opendal-yinyang` 处于 WIP/active redesign。
- **K8s 版本敏感**：`ReadWriteOncePod` 在 v1.29 稳定且仅支持 CSI 卷；CSI 快照/冻结相关能力、external sidecar 版本与集群配置要以落地版本核对；K8s 的访问模式不充当存储层 fence。
- **内核参数/特性**：`nbds_max` 默认 16、`max_part` 默认 0 来自当前内核文档；不同发行版/内核版本可能不同；`ublk` 的可用性取决于内核与发行版。
- **第三方项目状态**：ZeroFS（AGPL-3.0，CSI 限制、HA 语义）、csi-s3（已停止维护）、s3backer、Archil 信息均截至 2026-12-27；ZeroFS 的 CSI 限制来自其仓库 README，其 NBD/HA 特性未实测。
- **高策博文为二手来源**：高策博文（2026-12-26）中的一些细节（如约 300ms、61 个 Connector、2 倍恢复速度）未在 Fly 原文中逐条找到；文中已尽量以 Fly 官方资料为准并标注来源。
- **k3s 验证方案未执行**：第 4 节是待执行计划；本机仅做了只读环境检查（WSL2 内核模块、Docker、资源），未加载 nbd 模块、未安装 k3s、未跑原型。

---

## 6. 来源

**Fly / Sprites**

- 高策：《为什么 Agent 需要持久化运行环境，从 Fly.io Sprites 说起》（2026-12-26）<https://gaocegege.com/Blog/genai/fly-sprites>
- Fly.io, Daniel Botha：《SBD: We Have a Filesystem at Home》（2026-10-22）<https://fly.io/blog/sprites-block-device/>
- Fly.io, Thomas Ptacek：《The Design & Implementation of Sprites》<https://fly.io/blog/design-and-implementation/>
- Fly.io：《Sprites 2.0》（2026-12-15）<https://fly.io/blog/sprites-2/>
- Fly.io：《A Penny for Your Bots》（2026-12-23）<https://fly.io/blog/a-penny-for-your-bots/>
- Sprites 文档：Durable and ephemeral disks <https://docs.fly.io/sprites/sprites-2/disks.md>
- Sprites 文档：Forking and templates <https://docs.fly.io/sprites/concepts/checkpoints.md>
- Sprites 文档：Sprites 2 overview <https://docs.fly.io/sprites/sprites-2/overview.md>
- Sprites 文档：Sprite Maintenance（SBD 升级）<https://docs.fly.io/sprites/sprites-1/sprite-maintenance.md>
- Sprites 文档：Lifecycle and Persistence（1.0）<https://docs.fly.io/sprites/sprites-1/concepts/lifecycle.md>
- Hacker News 讨论：SBD 帖 <https://news.ycombinator.com/item?id=50194824>
- Modal：VM sandbox filesystem <https://modal.com/blog/vm-sandbox-filesystem>

**Linux / Kubernetes**

- Linux 内核文档：Network Block Device <https://docs.kernel.org/admin-guide/blockdev/nbd.html>
- Linux 内核文档：ublk <https://docs.kernel.org/block/ublk.html>
- Kubernetes 文档：Persistent Volumes（访问模式，ReadWriteOncePod）<https://kubernetes.io/docs/concepts/storage/persistent-volumes/>
- Kubernetes 文档：Volume Snapshots <https://kubernetes.io/docs/concepts/storage/volume-snapshots/>
- Kubernetes CSI 文档：Drivers / Spec <https://kubernetes-csi.github.io/docs/>
- external-snapshotter <https://github.com/kubernetes-csi/external-snapshotter>
- k3s issue #2865（snapshot controller/CRD 未内置）<https://github.com/k3s-io/k3s/issues/2865>
- MinIO 条件写：<https://www.min.io/blog/leading-the-way-minios-conditional-write-feature-for-modern-data-workloads>；issue #21526 <https://github.com/minio/minio/issues/21526>；discussion #20318 <https://github.com/minio/minio/discussions/20318>

**OpenDAL**

- Apache OpenDAL 官网 / Vision <https://opendal.apache.org/>、<https://opendal.apache.org/docs/vision/>
- 条件操作规范 <https://opendal.apache.org/docs/specifications/conditional-operations/>
- `WriteOptions`（0.60.0）<https://opendal.apache.org/docs/rust/opendal/options/struct.WriteOptions.html>
- Chunked Cache Layer（`opendal_layer_cache`）<https://opendal.apache.org/docs/rust/opendal_layer_cache/index.html>
- foyer 服务 <https://opendal.apache.org/services/foyer/>
- issue #7889（条件写跨 S3/GCS/Azure 的支持差异，2026-08-26 closed）<https://github.com/apache/opendal/issues/7889>
- crates.io：opendal 0.60.0（2026-12-08）<https://crates.io/crates/opendal>；ofs 0.0.23（2025-07）<https://crates.io/crates/ofs>；nbd 0.3.1；tokio-nbd 0.3.0；nbd-netlink 0.3.0；libublk 0.5.1
- OpenDAL YinYang <https://github.com/apache/opendal-yinyang>
- OpenDAL 讨论：#4130（ofs GSoC 想法）、#6675（ofs 拆分投票）

**同类项目**

- ZeroFS <https://github.com/Barre/ZeroFS>；CSI 说明：`zerofs/zerofs-csi/README.md`
- s3backer <https://github.com/archiecobbs/s3backer>
- csi-s3 <https://github.com/ctrox/csi-s3>；`pkg/mounter/s3backer.go`
- nbdkit S3 插件 <https://libguestfs.org/nbdkit-S3-plugin.1.html>
- Archil 对比文档 <https://docs.archil.com/details/comparison>

---

## 附录 A：术语表

| 术语 | 解释 |
|---|---|
| NBD | Linux 内核的 Network Block Device；内核 NBD 客户端把 socket 对端的服务呈现为 `/dev/nbdX` 块设备，用户态进程实现 NBD server 协议 |
| FUSE | Filesystem in Userspace；VFS 把文件级操作经 `/dev/fuse` 交给用户态文件系统进程 |
| loop | 把普通文件映射为块设备的驱动（`/dev/loopX`）；常叠加在 FUSE/普通文件之上 |
| virtio-blk / virtio-fs | microVM 与宿主之间共享磁盘（块设备）或目录（文件系统）的 virtio 设备；后者是文件级透传 |
| ublk | 较新内核提供的用户态块设备框架（基于 io_uring），可作为 NBD 的替代接口 |
| CSI | Container Storage Interface；Kubernetes 通过 CSI 驱动接入块/文件存储、快照与克隆 |
| RWO / RWO-Pod | `ReadWriteOnce` 约束到节点；`ReadWriteOncePod` 约束到单 Pod（v1.29 Stable，仅 CSI） |
| CoW | Copy-on-Write；Fork/快照共享未修改块，写入时复制到新块 |
| manifest / head / epoch | 本方案设计用语：manifest 是块映射的不可变版本；head 是 CAS 更新的提交指针；epoch 是 fencing 代际 |
| FLUSH / FUA | 块层持久化屏障：FLUSH 要求把之前写入落稳；FUA 要求本次写落稳后再完成 |

## 附录 B：SBD 不变量 → K8s 实现检查表

| SBD 不变量 | K8s 实现检查项 |
|---|---|
| 桶是唯一持久层，本地盘可丢 | 本地缓存放 hostPath/NVMe 且允许清空；数据只以桶内 manifest+chunks 为准 |
| 元数据与块同桶、一个提交点 | 先 PUT chunks，再 CAS 提交 manifest/head；禁止 manifest 引用未上传对象 |
| ext4 在内核，用户态只做块 | 内核 NBD/ublk 设备 + 内核 ext4（或 microVM 内 virtio-blk + 内核 ext4）；不要用 FUSE 模拟 POSIX |
| 按需 flush，校验后读 | NBD FLUSH/FUA 等上传+提交后回包；读回校验；坏块/守护进程异常 → EIO / 重启 / 重挂载 |
| checkpoint = 卷版本 | 版本化 manifest + catalog；VolumeSnapshot/Clone 映射；应用一致需额外冻结接口 |
| Fork 共享未改块、写私有 | manifest 引用共享不可变 chunks；按 epoch/版本写新块；GC 不误删共享块；处理删除父卷的 pinned 语义 |
| 同一 Sprite 不能双开 | 存储层 epoch + 条件写 fence；配合 K8s RWO-Pod、CSI attach、节点强隔离；故障注入验证旧写者无法提交 |
| 一个 daemon + 一个桶 | 控制面/数据面组件最小化；避免再引入外部元数据库或第二份独立账本 |
