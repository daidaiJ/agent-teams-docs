# 个人开发者低成本验证 CRI 与 CSI 方案（不搭完整 K8s）

> 文档版本: v1.0
> 日期: 2026-12-27
> 状态: 方案整理（部分工具/命令查证；本机仅做只读环境检查，未跑通 critest/csi-sanity/k3s）
> 范围: 在不搭多节点完整 Kubernetes 的前提下，个人开发者验证 CRI（容器运行时接口）与 CSI（容器存储接口）的选项、成本、可靠性与推荐路径
> 证据: cri-tools v1.38.0 文档与源码（validation/benchmark、critest、CNI 用例）、csi-test v5.7.0 文档与源码（csi-sanity、pkg/sanity）、csi-driver-host-path、gocsi csc、k0s/kind 官方文档、Kubernetes 文档；本机 WSL2 只读环境检查（2026-12-27）
> 关联: [Fly Sprites 2.0 设计整理与 k3s 测试方案（第 4 节）](./fly-sprites-2.0-sbd-nbd-and-k8s-opendal-evaluation.md)

---

## 0. 结论速览

1. **CRI 和 CSI 的协议层都能完全脱离 K8s 验证，而且用的是 Kubernetes 社区官方测试套件**：
   - CRI：`critest` + `crictl`（cri-tools，`v1.38.0`）直连 containerd / CRI-O / cri-dockerd 的 CRI socket，测 PodSandbox/容器/镜像/Exec/端口转发/统计/幂等与性能基准；不需要 apiserver、kubelet、scheduler、etcd。
   - CSI：`csi-sanity`（csi-test，`v5.7.0`）作为 mock CO + mock node 直连 CSI 驱动的 gRPC 端点，按驱动声明的 capability 测试 Identity/Controller/Node，包括 snapshots、mount/block 访问模式、NodeStage/NodePublish 路径。
2. **协议层通过 ≠ kubelet / 控制面集成通过。** 要验证 CSI 的 node-driver-registrar、external-provisioner/attacher/snapshotter、PV/PVC、VolumeSnapshot、`ReadWriteOncePod`、真实挂载与 `/dev/nbd*` 可见性，性价比最高的不是搭完整集群，而是**单节点轻量 K8s**：在 WSL2/VM 上原生跑 **k3s 或 k0s**（单二进制，节点内核就是宿主内核，特权 CSI node plugin 直接看到 `/dev/nbd*`）；已有 Docker 时用 **kind / k3d** 也可以，但节点是容器、设备需透传，且不适合做多节点 fencing 结论。
3. **个人 0 元组合**：日常在 WSL2 / Linux 笔记本上用 critest、csi-sanity、csc + 单节点 k0s/k3s 的原生安装；CI 用 GitHub Actions 的 `ubuntu-latest` 跑 csi-sanity、critest（容器内特权 runtime）和 kind 冒烟；NBD 内核模块、Kata/Firecracker 等需 `/dev/kvm` 或内核能力的测试放本地/自托管 runner。
4. **不要为验证 CRI/CSI 搭多节点集群或云上托管 K8s**：多节点只在验证跨节点调度、分区 fencing、故障切换时才有额外价值。`kwok`、`vcluster` 之类的“省事方案”不能验证真实 kubelet/CRI/CSI node 路径；多节点 kind/k3d 也不能证明节点故障隔离。

推荐路径一眼看清：

```text
协议层（无 K8s，最快最便宜）        : critest / crictl（CRI） ; csi-sanity / csc（CSI）
        ↓ 协议通过
集成层（单节点轻量 K8s，真实 kubelet）: k0s / k3s 原生（WSL2/VM）或 kind / k3d（Docker）
        ↓ 需要跨节点/内核实验时
故障/多节点层（按需）                : 3 台小 VM + iptables 分区；微虚拟机（Kata/Firecracker）
```

---

## 1. 方案对比表

| 方案 | 是否完整 K8s | CRI 覆盖 | CSI 覆盖 | 可靠性与保真度 | 成本/门槛 | 适合场景 |
|---|---|---|---|---|---|---|
| `critest` + `crictl`（独立 runtime） | 否 | 高：CRI validation + benchmark，直接验证 runtime | 无 | 官方 CRI 验证套件（v1.11.0 起 GA）；API 层保真度高；需 runtime 独占 + CNI | $0；Linux 环境 + containerd/CRI-O | runtime/shim 开发、升级回归 |
| `csi-sanity`（csi-test） | 否 | 无 | 高：Identity/Controller/Node RPC、capability、快照、mount/block、NodeStage/NodePublish | 官方 CSI API 测试套件；不覆盖 kubelet 与 sidecar | $0；驱动 gRPC 端点 + 临时挂载点 | CSI 驱动协议层迭代 |
| 单节点 k3s / k0s（WSL2 或 VM 原生） | 轻量完整 K8s（单节点、单二进制） | 真实 kubelet + containerd 间接覆盖 | 完整：sidecar、PV/PVC、VolumeSnapshot、RWO-Pod、特权 node plugin、NBD | 高（真实 apiserver + kubelet + CSI）；最新 v1.37.x（2026-12） | $0（本地）或按小时云 VM；需 root/systemd/Linux 内核 | **本项目首选集成验证** |
| kind / k3d（节点跑在 Docker 里） | 轻量完整 K8s（节点容器） | 真实 kubelet（kind 用 kubeadm） | 高，但 node 插件在节点容器内需 privileged + 设备透传；共享宿主内核 | 中高：控制面/接口高保真；NBD/多节点/内核实验受限 | $0；已有 Docker；几十秒起集群 | 已有 Docker 的快速集成、CI 冒烟 |
| minikube / microk8s | 完整 K8s（单节点） | 真实 kubelet | 高 | 高 | 较重（VM/snap/addons），对个人不优先 | 需要 addons/特定体验 |
| `kwok` / fake kubelet | 否（只模拟 Node/Pod 对象） | 无 | 无（不跑 node 插件） | 低，只适合控制器/调度算法 | $0 | **不适用 CRI/CSI** |
| GitHub Actions `ubuntu-latest` | 取决于测试内容 | 可在特权容器/独立 runtime 中跑 critest | 可跑 csi-sanity 和 kind 冒烟 | 中：环境固定、内核权限与 `/dev/kvm` 不保证 | 公开仓库免费，私有仓库有免费额度 | PR 回归、协议层测试 |
| 自托管 runner / 本地 VM | 任意 | 可 | 可 | 高（可控内核、可特权） | 旧笔记本/本地虚拟机/按需云 VM | NBD、microVM、故障注入 |

---

## 2. CRI：不搭 K8s 的最小验证

### 2.1 组成与前提

- **被测 runtime**：containerd 的 CRI plugin、CRI-O、或 cri-dockerd（Docker Engine 的 CRI 适配层）；runc/crun/youki 通过 shim 接入；Kata Containers、gVisor 通过 containerd runtime handler 接入。
- **工具（cri-tools v1.38.0，2026-12-16）**：
  - `crictl`：手工调试 runtime（info、pull、runp、create、start、exec、logs、stats）。
  - `critest`：CRI validation（GA since v1.11.0）+ benchmark；来自 GitHub release 的 `critest-v1.38.0-linux-amd64.tar.gz`；ginkgo v2 框架。
- **CNI 是前提**：`critest` 用例创建的 PodSandbox 默认未指定 hostNetwork，runtime 会调用 CNI 配置 Pod 网络；需要 CNI 插件（bridge、host-local、portmap、loopback 等）与 `/etc/cni/net.d` 配置，否则 PodSandbox 创建失败。Networking 类用例还会占用 12000/12001 宿主端口。
- **独占 runtime**：官方要求被测 CRI server 上没有其他容器在跑，且没有 kubelet 同时操作它（critest 会创建/删除 Pod）；否则相互干扰导致假失败。
- **测试镜像**：会拉取 pause、nginx 等测试镜像；离线或受限网络可用 `-registry-prefix` 和 `-test-images-file` 指定镜像映射。

### 2.2 操作步骤示例（containerd）

1. 安装 containerd + runc + CNI plugins（如 Ubuntu 的 `containernetworking-plugins`），配置 `/etc/cni/net.d/10-bridge.conf` 与 `99-loopback.conf`。
2. 确认 CRI 插件启用：`/etc/containerd/config.toml` 的 `disabled_plugins` 不含 `cri`，CRI 监听在 `/run/containerd/containerd.sock`（或独立实例的自定义 socket）。
3. 启动 containerd 后：
   ```bash
   crictl --runtime-endpoint unix:///run/containerd/containerd.sock info
   critest --runtime-endpoint unix:///run/containerd/containerd.sock \
           --image-endpoint unix:///run/containerd/containerd.sock
   ```
4. 缩小/跳过用例：`--ginkgo.focus <regex>`、`--ginkgo.skip <regex>`、`--ginkgo.label-filter`；测试 Kata/gVisor 等 runtime handler 加 `-runtime-handler=<name>`。
5. 性能基准：`critest -benchmark --benchmarking-params-file params.yml --benchmarking-output-dir /tmp/out`；参数 YAML 可设 `containersNumber`、`containersNumberParallel`、`podsNumber`、`podsNumberParallel`。
6. CRI-O：装包后直接用其 socket（通常 `/var/run/crio/crio.sock`）跑同样的 critest；Docker Engine 路线可用 cri-tools 仓库自带的 `hack/run-cri-dockerd-critest.sh` / `install-cri-dockerd.sh`。

### 2.3 critest 覆盖与不覆盖

- **覆盖**：PodSandbox 与容器生命周期、镜像服务（拉取/列举/删除/一致性/ImageFsInfo）、Exec/Attach/PortForward、日志、container/pod stats、DNS/hostname、幂等性、部分安全/namespace 选项、NRI 等；另有 Pod/容器生命周期基准。
- **不覆盖（需真实 kubelet，见第 4 节）**：kubelet 的 runtime manager、Pod 级 cgroup/CPU 内存管理、设备插件、镜像凭证提供者、CNI 策略、探针/驱逐、Pod 生命周期与调度。

### 2.4 本机 WSL2 的实际情况（2026-12-27 只读检查）

- `/run/containerd/containerd.sock` 已存在，但它属于 Docker；`/etc/containerd/config.toml` 第 15 行是 `disabled_plugins = ["cri"]`，即 Docker 自带 containerd 没有开放 CRI。改配置重启 containerd 会中断 Docker 容器，不建议直接动。
- `/etc/cni/net.d` 和 `/opt/cni/bin` 都不存在，需要先装 CNI。
- 没有 `critest`、`crictl`、`csi-sanity`、`k0s`、`kind`、`k3d` 二进制；`/dev/kvm` 存在但当前用户不在 `kvm` 组（`crw-rw---- root:kvm`），需加组或 sudo；Swap 4.0 GiB 已开启。
- **成本最低的做法**：
  - 方式 A：在 WSL 里为测试单独跑一个 containerd/CRI-O 实例（独立 config、独立 socket，如 `unix:///run/cri-test/containerd.sock`），或起一个 `--privileged` Docker 容器安装 containerd/CRI-O + CNI 跑 critest，避免动 Docker 的 containerd。
  - 方式 B：用一次性 Linux VM（Hyper-V/QEMU/multipass 或按需云 VM）跑 critest，环境最干净。
  - Docker Engine 已就绪时可用 cri-dockerd 适配器 + critest 作为轻量替代，但注意 cri-dockerd 属兼容层，验收口径不完全等同于 containerd/CRI-O。

---

## 3. CSI：不搭 K8s 的协议层验证

### 3.1 组成

- **csi-test v5.7.0（2026-12-23）**：提供 `pkg/sanity` Go 库和 `csi-sanity` CLI；官方定位是“驱动单元/功能/e2e 测试之外的补充”，验证 CSI API 规范符合性。
- **工作方式**：csi-sanity 内置 mock CO 与 mock node，直接连接驱动 gRPC（unix socket 或 TCP）；它创建/删除卷、快照、发布/取消发布目标路径，不需要 kubelet、apiserver、CSI sidecar。
- **端点与关键参数**（当前源码 `cmd/csi-sanity/main.go`，flag 前缀 `csi.`）：
  - `--csi.endpoint`：驱动地址（同时提供 controller+node 时够用）；`--csi.controllerendpoint`：controller 与 node 分离时指定 controller。
  - `--csi.mountdir`（NodePublish target 的父目录，默认 `/tmp/csi-mount`）、`--csi.stagingdir`（NodeStage 路径，默认 `/tmp/csi-staging`）。
  - `--csi.testvolumeaccesstype=mount|block`（默认 `mount`）、`--csi.testvolumesize`（默认 10 GiB，测试后端容量小的话要调小）、`--csi.testvolumeparameters`（YAML）、`--csi.testsnapshotparameters`（YAML）、`--csi.secrets`（YAML）、`--csi.testnodevolumeattachlimit`。
  - 未声明某项 capability 时，对应用例自动跳过（例如无 `CREATE_DELETE_SNAPSHOT` 就跳过快照用例）。
- **可供参照的测试驱动**：`csi-driver-host-path` 的 `hostpathplugin` 是 CI/demo 用实现（自身 README 明确说不是生产参考）；其二进制支持独立进程运行：`-endpoint`、`-nodeid`、`-statedir`、`-enable-attach`、`-enable-volume-expansion`、`-enable-list-snapshots` 等，可被 csi-sanity 直接驱动（需要挂载权限，建议 root/privileged）。它同时支持目录卷和 loop 文件的 raw block 卷。
- **手工调单个 RPC**：`csc`（`github.com/rexray/gocsi/tree/master/csc`）提供 `identity`/`controller`/`node` 子命令；csi-test 当前 master 已不包含 csc。也可用 grpcurl（需驱动开启反射）或写一个几十行 Go 客户端。

### 3.2 操作步骤示例

```bash
# 1) 起你的 CSI 驱动进程，确认监听 unix socket，例如 unix:///tmp/csi.sock
# 2) 协议符合性测试（mount 模式）
csi-sanity --csi.endpoint=unix:///tmp/csi.sock \
           --csi.mountdir=/tmp/csi-target --csi.stagingdir=/tmp/csi-staging
# 3) block 模式
csi-sanity --csi.endpoint=unix:///tmp/csi.sock --csi.testvolumeaccesstype=block
# 4) 带参数/凭据/快照参数
csi-sanity --csi.endpoint=unix:///tmp/csi.sock \
           --csi.testvolumeparameters=params.yaml \
           --csi.testsnapshotparameters=snap-params.yaml \
           --csi.secrets=secrets.yaml
# 5) 手工调 RPC
csc identity plugin-info --endpoint unix:///tmp/csi.sock
```

- 把 csi-sanity 放进 Go 测试更利于回归：`sanity.Test(t, &config)` 或 Ginkgo 中调 `sanity.GinkgoTest(config)`；可接 CI 的 `csi-sanity` 独立 job。
- 注意路径语义：`NodePublishVolume.target_path` 的**父目录**由 sanity 创建/删除（`TargetPath`）；`NodeStageVolume.staging_target_path` 由 sanity 创建（`StagingPath`）；驱动的 `NodePublish` 需要真实执行 bind mount 等，因此测试进程/驱动要有挂载权限。

### 3.3 csi-sanity 覆盖与不覆盖

- **覆盖**：Identity（plugin info、capabilities、probe）、Controller（Create/Delete/List/GetVolume、ValidateVolumeCapabilities、ControllerPublish/Unpublish、Create/Delete/Get/ListSnapshot、从快照创建卷、扩容、幂等与异常参数等按 capability）、Node（NodeInfo、NodeGetCapabilities、NodeStage/Unstage、NodePublish/Unpublish、GetInfo、扩容等）。
- **不覆盖，必须上轻量 K8s**：
  - node-driver-registrar 与 kubelet 的插件注册、CSI socket 路径约定（`/var/lib/kubelet/plugins/...`）。
  - external-provisioner / external-attacher / external-resizer / external-snapshotter（csi-snapshotter）与 API server 的交互、sidecar 的编排与权限。
  - VolumeSnapshot CRD + snapshot-controller 的完整链路、PVC/PV 绑定、`ReadWriteOncePod`、调度与挂载传播（Bidirectional）、fsGroup/SELinux、K8s Raw Block（`volumeDevices`）、Pod 重启/重调度。
  - 真实故障：节点重启、旧写者 fencing、卷被强制删除。

---

## 4. CSI 集成验证：单节点轻量 K8s 是性价比最佳点

### 4.1 首选：WSL2/VM 上原生跑 k0s 或 k3s

为什么是它：

- **仍是真实 K8s**：有 apiserver、kubelet、默认 CRI（containerd）、CNI、CSR 等，能真实走通 kubelet → CSI node plugin、sidecar → Controller RPC 的完整路径；不是 mock。
- **单节点足够**：k0s/k3s 安装快、资源占用低，个人在 WSL2、旧笔记本或 2C2G 按需云 VM 就能跑；不需要多节点控制面。
- **原生安装（非容器内）**：节点 = WSL/VM 宿主内核，`nbd` 模块加载后的 `/dev/nbd*` 对特权 CSI node plugin（hostPath `/dev`）直接可见，没有 DinD 的设备透传问题。
- **版本**：截至 2026-12，k3s 最新 `v1.37.4+k3s1`、k0s 最新 `v1.37.4+k0s.0`；`ReadWriteOncePod` 自 v1.29 起 Stable，现版本都满足。

最简命令（仅作参考，执行前确认 root/systemd/环境）：

```bash
# k0s 单节点
curl --proto '=https' --tlsv1.2 -sSf https://get.k0s.sh | sudo sh
sudo k0s install controller --single
sudo k0s start
sudo k0s kubeconfig admin > ~/.kube/config

# k3s 单节点（可选关闭 traefik/servicelb 减负）
curl -sfL https://get.k3s.io | sh -s - --disable traefik --disable servicelb
# kubeconfig: /etc/rancher/k3s/k3s.yaml
```

集成验证清单：

1. 安装 CSI 驱动：controller（Deployment）+ node（DaemonSet，privileged，hostPath `/dev`、`/sys`、`/var/lib/kubelet`、本地缓存）+ 需要的 sidecar：external-provisioner、external-attacher、node-driver-registrar，快照再加 csi-snapshotter。
2. 安装 external-snapshotter 的 VolumeSnapshot CRD + snapshot-controller（k3s/k0s 默认通常不带，用 `kubectl get crd | grep volumesnapshot` 确认），创建 `VolumeSnapshotClass`。
3. 测试：StorageClass → PVC（Filesystem 与 `volumeMode: Block`）→ Pod 读写 → Pod 重启/删除后数据保留 → `ReadWriteOncePod` 约束 → VolumeSnapshot → 从快照新建卷/Clone → 删除与 GC。
4. NBD/SBD 额外项：节点 `modprobe nbd nbds_max=64`；特权 node plugin 创建 `/dev/nbdX`；kill -9 daemon 后 I/O EIO/fail-stop；崩溃后 `fsck` 干净；镜像预格式化避免空卷 `mkfs` 写放大。

### 4.2 已有 Docker 时：kind / k3d

- **kind**（v0.33.0，2026-08）：用 Docker 容器作为节点，内部跑 kubeadm/kubelet/containerd；`kind create cluster` 几十秒完成；`extraMounts` 可把宿主路径挂进节点容器；SIG 用它做 K8s 测试，保真度高。
- **k3d**（v5.9.0，2026-06）：k3s 跑在 Docker 容器里，启动更快；多“节点”就是多个容器。
- **限制**：
  - 所有节点共享宿主内核；`nbd` 模块要在宿主（WSL/Linux）加载，且 `/dev/nbd*` 需通过 `extraMounts`/volume 透传进节点容器（节点容器需特权）；
  - NBD 设备是全局资源，多节点容器要用不同设备号；容器重启后的设备/socket 清理要关注；
  - 适合验证 CSI 控制面、sidecar、PV/PVC、VolumeSnapshot、RWO-Pod；**不能**用来证明跨节点 fencing、真实节点故障或内核隔离。
- 选择建议：只用协议层/无 K8s → critest/csi-sanity；要真实 CSI 集成且有 Docker → kind/k3d；要 NBD + 特权 node plugin + 少踩坑 → 原生 k3s/k0s（WSL2/VM）；要故障/多节点 → 多 VM。

### 4.3 看起来省事但不合适的方案

| 方案 | 问题 |
|---|---|
| `kwok` | “Kubernetes WithOut Kubelet”，只模拟 Node/Pod 等 API 对象；没有真实 kubelet、CRI、CSI node 插件，不能验证 CRI/CSI 数据面 |
| vcluster | 虚拟控制面仍需要一个宿主 K8s 集群；没有减少环境成本 |
| 自写 fake kubelet 调 CSI | 容易与真实 kubelet 行为偏离；优先用 csi-sanity + 单节点 k3s/k0s |
| 只为 CRI/CSI 搭多节点云集群 | 控制面费用与运维成本高；多节点只对调度/fencing/故障有意义 |
| Docker Desktop（Windows/macOS）直接跑 NBD | 内核模块/设备受控；优先 WSL2 或 Linux VM |
| 用 Podman 跑 critest | Podman 本身不是 CRI server；CRI 路线是 CRI-O 或 cri-dockerd |

---

## 5. CI 与成本：个人最省钱的组合

### 5.1 本地（$0，推荐主力）

- **WSL2 Ubuntu-22.04**（本机已具备）：Docker 27.3.1、systemd、`nbd.ko`（未加载）、`/dev/kvm`（权限需加 `kvm` 组或 sudo）、6 vCPU / 11 GiB / 4 GiB swap；适合：
  - 安装 `critest`/`crictl`/`csi-sanity`/`csc` 二进制；
  - 独立 containerd/CRI-O 实例或特权容器跑 critest（不要动 Docker 的 containerd）；
  - 原生装 k3s 或 k0s 单节点做 CSI 集成（注意 swap 与 kubelet `fail-swap-on`、与 Docker 的网络/端口共存）；
  - 或干脆用 Hyper-V/QEMU 一次性 Linux VM，隔离更干净。
- **本地一次性 VM**：CRI runtime 测试、NBD 内核模块、Kata/Firecracker（需要 `/dev/kvm`）都放这里，坏了就删。

### 5.2 GitHub Actions（公开仓库免费；私有仓库有每月免费额度）

适合放的 job（按稳定性排序）：

1. **csi-sanity（最稳）**：构建自研驱动或 hostpath 驱动，以 Go test / csi-sanity 跑协议用例；纯用户态即可跑（真实挂载用例需确保 runner 有对应权限，或只跑不需要 mount 的子集/改用需要特权步骤）。
2. **kind 冒烟**：`kind create cluster` → 部署驱动与 sidecar → 跑 PVC/VolumeSnapshot/RWO-Pod 用例；验证 manifest、RBAC、sidecar 版本、CRD 兼容。
3. **critest**：用 privileged 容器或 runner 上独立 containerd（开启 CRI + 最小 CNI 配置）执行 validation；环境依赖较多，建议 pin 版本，必要时只跑 nightly 或拆为允许重试的 job；cri-tools 仓库自带 cri-dockerd 的 critest 脚本可参考。
4. **不建议依赖标准托管 runner**：加载 `nbd` 内核模块、`/dev/kvm`/Kata/Firecracker、多节点网络分区；这些放本地或 self-hosted runner（WSL 主机/旧笔记本/小 VM）。

### 5.3 云上按需成本

- **单节点**：2C2G/2C4G 按量或 spot 云 VM，装 k0s/k3s 单节点，完成 CRI/CSI 集成验证后删除；无需多节点。
- **多节点**：仅当要做跨节点调度/分区 fencing/性能时，用 3 台 1–2C/2–4G 的按量/spot VM（对象存储可外置）；或本地 Hyper-V/QEMU 起 3 台小 VM（WSL 内也有 `/dev/kvm`，但内存预算看本机）。
- 不需要购买托管 K8s 控制面。

---

## 6. 回到本项目（SBD/NBD + CSI）的最小路线

1. **协议层（WSL，0 元，无 K8s）**：`sudo modprobe nbd nbds_max=64` → 启 sbd-like daemon（NBD + OpenDAL + 本地缓存/MinIO）→ `csi-sanity` 跑 mount 与 block 模式（必要时调小 `--csi.testvolumesize`）→ 用 `csc` 手工验证 CreateVolume/NodeStage/NodePublish/卸载。先把 CSI 协议和 NBD 数据面调通。
2. **CRI（如涉及 runtime 改动）**：独立 containerd/CRI-O + CNI 跑 `critest`；不要复用 Docker 自带且禁用了 CRI 的 containerd。
3. **单节点集成（WSL 原生 k0s/k3s 或一次性 VM）**：特权 node plugin + controller + external sidecar + MinIO + VolumeSnapshot CRD/snapshot-controller；验证 PVC/Raw Block、快照/Clone、RWO-Pod、挂载传播、`/dev/nbd*` 可见。
4. **故障与多节点**：kill -9、MinIO 停机/慢 PUT、节点重启、iptables 分区 + force delete + 新节点接管（3 台 VM）；标准托管 CI 只保留 csi-sanity、critest、kind 冒烟。
5. **microVM（可选）**：WSL 有 `/dev/kvm`（当前用户需加 `kvm` 组），但 Kata/Firecracker 更建议放独立 Linux VM/裸机；它不属于 CRI/CSI 协议验证的必需项。

---

## 7. 验证边界与注意事项

- **协议层与集成层分开报告**：critest/csi-sanity 变绿只能证明 API 符合性；kubelet/sidecar/CRD/调度问题要在轻量 K8s 里另测；多节点 fencing/节点故障只在多 VM 里测。
- **版本对齐**：cri-tools `v1.38.0`（2026-12-16）、csi-test `v5.7.0`（2026-12-23）、k3s/k0s `v1.37.4`（2026-12）、kind `v0.33.0`、k3d `v5.9.0`、external-snapshotter 与 K8s 版本对应；CI 中固定版本，不要永远 latest。
- **工具定位**：csi-sanity 官方定位是补充测试，不能替代真实 kubelet e2e；hostpath 驱动是 demo/CI 用，不能当生产实现参考；critest 会独占 runtime，测试期间不要跑 kubelet 或业务容器。
- **k3s/k0s 默认组件**：VolumeSnapshot CRD/snapshot-controller 需单独装；`ReadWriteOncePod` 仅支持 CSI 卷；WSL 的 swap、内核参数、`/mnt/d` 9p 文件系统、Docker 共存问题要留意。
- **未验证**：本文为方案整理；本机 WSL 仅做只读环境检查，未实际安装或运行 critest/csi-sanity/k3s/k0s/kind；GitHub Actions 上 critest 的具体权限依赖 runner 镜像，需要实测。

---

## 8. 来源

**CRI**

- cri-tools 仓库与文档：<https://github.com/kubernetes-sigs/cri-tools>
- CRI Validation Testing（含 critest 安装、参数、独占要求）：<https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/validation.md>
- CRI Benchmarking：<https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/benchmark.md>
- critest/validation 源码（PodSandbox/网络假设、端口常量）：`pkg/validate/networking.go`、`pkg/validate/consts.go`
- cri-tools release v1.38.0（2026-12-16）<https://github.com/kubernetes-sigs/cri-tools/releases>
- cri-dockerd critest 脚本：cri-tools `hack/run-cri-dockerd-critest.sh`、`hack/install-cri-dockerd.sh`
- Kubernetes kubelet CRI 概念：<https://kubernetes.io/docs/concepts/architecture/cri/>

**CSI**

- csi-test 仓库：<https://github.com/kubernetes-csi/csi-test>；release v5.7.0（2026-12-23）
- csi-sanity 使用说明：<https://github.com/kubernetes-csi/csi-test/blob/master/cmd/csi-sanity/README.md>
- pkg/sanity 说明：<https://github.com/kubernetes-csi/csi-test/blob/master/pkg/sanity/README.md>
- csi-sanity 参数与默认配置：`cmd/csi-sanity/main.go`、`pkg/sanity/sanity.go`（2026-12 查看）
- csi-driver-host-path：<https://github.com/kubernetes-csi/csi-driver-host-path>；`cmd/hostpathplugin/main.go`
- gocsi csc：<https://github.com/rexray/gocsi/tree/master/csc>
- Kubernetes Volume Snapshots：<https://kubernetes.io/docs/concepts/storage/volume-snapshots/>
- Kubernetes Persistent Volumes 访问模式（ReadWriteOncePod）：<https://kubernetes.io/docs/concepts/storage/persistent-volumes/>
- external-snapshotter：<https://github.com/kubernetes-csi/external-snapshotter>

**轻量 K8s 与本地环境**

- k0s Quick Start（`install controller --single`）：<https://docs.k0sproject.io/stable/install/>
- k3s 安装：<https://docs.k3s.io/installation>；release v1.37.4+k3s1（2026-12-16）
- kind 配置（extraMounts）：<https://kind.sigs.k8s.io/docs/user/configuration/>；release v0.33.0
- k3d：<https://k3d.io/>；release v5.9.0
- kwok：<https://kwok.sigs.k8s.io/>
- 本机 WSL2 只读检查（2026-12-27）：Ubuntu-22.04，内核 6.18.40.1-microsoft-standard-WSL2，Docker 27.3.1，systemd，`/etc/containerd/config.toml` `disabled_plugins = ["cri"]`，无 CNI 配置/二进制，无 `/dev/nbd*`（`nbd.ko` 存在未加载），`/dev/kvm` 存在，Swap 4.0Gi，6 vCPU / 11 GiB。

---

## 附录：最短检查清单

| 想验证什么 | 最低成本工具 | 需不需要 K8s |
|---|---|---|
| CRI runtime/shim 是否符合 CRI、生命周期/镜像/exec/性能 | `critest` + `crictl` + 独立 containerd/CRI-O + 最小 CNI | 不需要 |
| CSI 驱动 RPC 是否符合规范（含快照、NodeStage/NodePublish、mount/block） | `csi-sanity` + 驱动进程；手工用 `csc` | 不需要 |
| CSI 与 kubelet/sidecar/VolumeSnapshot/PVC/Pod 的集成 | 单节点 k0s/k3s 原生（或 kind/k3d） | 需要，但单节点即可 |
| NBD + 特权 node plugin + 挂载传播 + `/dev/nbd*` | 原生 k3s/k0s in WSL2/VM | 需要，单节点起步 |
| 节点故障/分区 fencing/旧写者隔离 | 3 台 Linux VM（k3s） | 需要多节点 |
| 每次提交回归 | GitHub Actions：csi-sanity + critest + kind 冒烟 | 协议层不需要，集成冒烟需要 |
