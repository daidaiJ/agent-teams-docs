# hudsucker（Rust）作为 Agent 沙箱 MITM 凭证替换与网络访问控制网关数据面的可行性评估

> 文档版本: v1.0
> 日期: 2026-12-21
> 状态: Draft（源码评估，未做运行时分压测）
> 评估对象: `hudsucker` 0.25.0（https://github.com/omjadas/hudsucker）
> 关联背景: 业务背景与约束见 OpenSandbox 仓库 `MEMORY.md`；送流/选流与主体识别机制调研见该仓库 `wiki/opensandbox-egress-steering-to-node-proxy.md`、`wiki/opensandbox-k8s-networkpolicy-vs-egress-sidecar.md`

---

## 1. 结论摘要

**在"DaemonSet 共享数据面 + 正向代理/CONNECT 接入 + 按规则路由或 403 拒绝"的缩小范围内，hudsucker 可行，不需要 fork 或自写透明接入层。** 它的 `HttpHandler`、`WebSocketHandler`、`CertificateAuthority` 和自定义 connector 已经覆盖动态按 SNI 签证书、请求/响应改写、规则拒绝与上游路由。

**在原始设想的完整形态（init 容器 iptables 透明转发 + 不可绕过网关 + 凭证替换 + 可选 mTLS 双向 Pod 验证）下，hudsucker 不能直接作为数据面替换现有 Go/goproxy 实现。** 主要缺口是：

1. 没有透明接入（无 CONNECT 的 TLS/HTTP 重定向流量）；`InternalProxy` 为 `pub(crate)`，无法从外部喂入已接受的透明连接。
2. 请求上下文只有 `client_addr`，缺少原始目的、SNI/客户端认证结果和租户/策略扩展字段；`CertificateAuthority::gen_server_config` 只拿到 authority（SNI 或 CONNECT 目标）。
3. 没有内置管理面（动态规则、指标、限流、健康摘流），需在 Go 控制面与自定义 handler 中自建。
4. 透明路径下双向 mTLS 不成立；默认 CA 固定 `with_no_client_auth()`，代理监听器也没有入站 TLS 可用于代理级客户端证书认证。

若现有 goproxy 数据面已稳定工作，替换为 Rust 的收益主要在每节点单进程的资源效率与尾延迟，需用真实流量基准证明；TLS 握手与证书签发通常是主要成本，语言切换本身不解决该成本。

---

## 2. 目标架构与评估范围

### 2.1 设想的架构

- **控制面（Go）**：业务层鉴权、配额、编排、审计；通过 admission webhook 向沙箱 Pod 注入初始化配置。
- **Pod 初始化**：init 容器注入私有 CA 信任、代理配置，及可能的 iptables 规则，把沙箱出网流量牵引到节点网关。
- **数据面（DaemonSet）**：每节点一份共享网关，执行 L7 规则匹配、凭证替换/注入、网络访问控制，违规返回 403。
- **信任与身份**：集群内私有 CA 签发叶证书；可选做 Pod 到网关的 mTLS 双向验证。

### 2.2 场景约束（来自 OpenSandbox 业务背景）

- 多部门/多团队 Agent 运行在内网 K8s 集群，节点 CPU/内存有限，服务用户数优先于会话时长。
- 租户控制（用户 → 部门 → namespace、配额、审计）在业务层，不使用 server 的 `[tenants]` 功能。
- 池化模式是主路径（Pool + BatchSandbox + taskTemplate）：Pod 提前创建、用完即焚；同一 Pod 可能先后服务不同用户，Pod 身份到用户的映射依赖分配时的控制面记录与注入信息。
- 避免每沙箱 egress sidecar 增加常驻内存；网络隔离使用 NetworkPolicy/nft 作为外栅栏。
- 内网/离线部署，私有镜像仓库与私有 CA。

### 2.3 评估口径

| 范围 | 结论 |
|---|---|
| 正向代理 + `CONNECT` 任意 SNI 的 TLS 终止 + 规则路由/403 | **直接可行** |
| 透明重定向（iptables REDIRECT/TPROXY、无 CONNECT） | **需要自写透明前端或 fork** |
| 凭证替换/注入、响应脱敏 | handler 能力足够，匹配引擎与安全语义需自建 |
| 动态策略与观测 | 自建，从 Go 控制面下发快照 |
| 透明路径双向 mTLS | **不成立**，v1 不建议 |
| HTTP/2、gRPC、非 HTTP TLS、QUIC | 不在 hudsucker 默认能力边界内 |

---

## 3. goproxy 与 hudsucker 能力对照

| 能力 | goproxy（现有 Go 数据面） | hudsucker 0.25.0 | 影响 |
|---|---|---|---|
| 透明接入（REDIRECT/TPROXY、`SO_ORIGINAL_DST`） | 有 `AlwaysMitm`、`HandleConnect`、`HijackConnect` 可接管连接 | 仅支持正向代理请求和 `CONNECT`；`InternalProxy` 是 `pub(crate)` | 最大缺口；透明流量要么另写前端，要么改用显式代理 |
| 请求/响应改写 | `OnRequest`/`OnResponse`，可 hijack | `HttpHandler::handle_request/handle_response/handle_error`，body 流式 | 足够；改 body 需限长缓冲、按 content-type 处理编码 |
| WebSocket | 需 hijack 手写 | 内建 `WebSocketHandler` | hudsucker 更省事 |
| HTTP/2 / gRPC | 不原生 MITM，通常隧道 | 有 `http2` feature，但上游请求被 `normalize_request` 强制成 HTTP/1.1；默认 server 以 `.http1()` 构建 | 不应开启 `http2` feature；gRPC/h2 不在范围 |
| 自定义上游路由 | `Transport`/`DialContext` 完全可控 | `with_http_connector`/`with_rustls_connector` 可控上游；但非拦截 `CONNECT` 直接 `TcpStream::connect(authority)`，绕过 connector | 隧道路径需显式拒绝或改源码 |
| 请求上下文 | 可取完整请求及自定义上下文 | `HttpContext` 只有 `client_addr` | 透明/多租户扩展需 fork 或分层设计 |
| 证书签发 | 按代理实例配置 CA | `RcgenAuthority` 按 authority 缓存 `ServerConfig`（moka），默认叶证书 365 天；`with_no_client_auth()` | 单节点单 CA 可直接用；短 TTL/多 CA/IP SAN/客户端认证需自定义 CA |
| 管理面 | 库，无内置管理面 | 库，无 admin API、指标、限流、动态配置 | 全部自建 |
| 社区活跃度 | 成熟 | 约 397 star、17 open issues，2026-10 仍在提交 | 引入内部安全关键依赖需接受版本维护与审计成本 |

源码核对点（`hudsucker` 0.25.0，2026-12-21 拉取）：

- `Cargo.toml`：edition 2024，rust-version 1.86.0；hyper 1.7、hyper-util 0.1.3、tokio-rustls 0.26.3、rcgen 0.14、moka 0.12、hyper-tungstenite 0.30。
- `src/proxy/mod.rs`：`start()` 用 `ServerBuilder` 配置 `.http1()`，按连接 spawn 任务。
- `src/proxy/internal.rs`：`process_connect` 先读前 4 字节，按 `GET ` 走 WebSocket 或 `\x16\x03` 走 TLS MITM；`should_intercept_connect=false` 时直接 TCP 双向拷贝；`serve_stream` 将内部请求的 scheme/authority 设为 CONNECT 的 authority；`normalize_request` 移除 `Host` 头并强制 HTTP/1.1。
- `src/proxy/builder.rs`：支持自定义 connector、listener、server builder、graceful shutdown。
- `src/certificate_authority/rcgen_authority.rs`：`gen_cert` 使用 `CertificateParams::default()`，把 `authority.host()` 作为 CN 和唯一 DNS SAN，不生成 IP SAN；缓存 TTL 约半年；`ServerConfig` 固定 `with_no_client_auth()`；开启 `http2` feature 时 ALPN 会广告 `h2`。
- `src/lib.rs`：`HttpContext { client_addr }`；`CertificateAuthority::gen_server_config(&Authority)`；`HttpHandler::handle_request` 可返回 `RequestOrResponse::Response`。

---

## 4. DaemonSet 数据面层评估

### 4.1 范围缩小后的可行性（当前目标）

用户明确的底线能力是"对任意 SNI 做 TLS 终止和正向代理，特定规则路由请求或 403 拒绝"。该范围与 hudsucker 现有 API 对齐：

1. **任意 SNI TLS 终止**：客户端 `CONNECT host:443` 后，hudsucker 读取 ClientHello，`should_intercept_tls` 做策略判断，`gen_server_config` 按 SNI（缺失时回退 CONNECT authority）现签叶证书并缓存，随后以 HTTP/1.1 解析 MITM 内部请求。无需 fork。
2. **规则与 403**：`handle_request` 在 `CONNECT` 阶段和内部 HTTP 请求阶段都会被调用；命中拒绝规则时直接返回 `RequestOrResponse::Response(403)`，请求不会发往上游。规则匹配可用目标 scheme + authority + path/method，配合控制面下发的策略快照。
3. **路由**：改写请求 URI authority 可改变默认转发目标；需要固定上游地址、上游私有 CA、上游客户端证书或连接池控制时，用 `with_http_connector` 自定义 `Connect`。
4. **热更新**：handler 内持有 `Arc<ArcSwap<PolicySnapshot>>`，由 Go 控制面 watch/订阅更新；请求路径无需同步 RPC。
5. **主体**：DaemonSet 接收的 TCP 连接源地址即 `ctx.client_addr`；Pod 出网到节点网关不做 SNAT 时可作为 Pod IP，结合控制面当前 allocation 映射到用户/沙箱。

最小 handler 示意：

```rust
async fn handle_request(&mut self, ctx: &HttpContext, req: Request<Body>) -> RequestOrResponse {
    let dest = req.uri().authority().map(|a| a.as_str().to_string());
    if !self.policy.allows(ctx.client_addr.ip(), dest.as_deref(), req.uri().path()) {
        return Response::builder()
            .status(403)
            .body(Body::empty())
            .unwrap()
            .into();
    }
    req.into()
}
```

### 4.2 接入形态与送流

**前提：流量以正向代理请求或 `CONNECT` 进入 DaemonSet。** 对无 CONNECT 的透明重定向流量，hudsucker 无法直接解析（它期待 absolute-form 请求或 CONNECT），且 `InternalProxy` 不可外部复用。

| 形态 | 做法 | 原始目的 | 主体 | 评价 |
|---|---|---|---|---|
| 显式代理 | init 容器注入 `HTTP(S)_PROXY` 与 CA | CONNECT authority / absolute URI | 源 IP = Pod IP | hudsucker 直接可用；不强制，不走代理的二进制可绕过，需外栅栏 |
| 节点侧选流 + TPROXY | DaemonSet 在 host netns 用 nft/iptables TPROXY（或 eBPF mark + TPROXY）把目标 Pod 80/443 送入网关端口；监听 socket 需 `IP_TRANSPARENT` | 由 TPROXY 保留 | Pod IP | 安全边界强；但仍需自写透明 TLS 终止前端，hudsucker 不直接接收这种流 |
| Pod 内 DNAT 到节点网关 | init 容器把 80/443 DNAT 到 `status.hostIP:网关端口` | DNAT 在 Pod netns 完成后通常已丢失原始目的，主机侧 `SO_ORIGINAL_DST` 不再可用 | Pod IP | 不能直接用 `Host`/SNI 回退原始目的，否则直连 IP、非标端口会拨错上游；需 PoC 核实或加封装 |
| Pod 内只打 fwmark，节点侧 TPROXY | init 容器只做 mark，不 DNAT；节点侧按 mark/source 做 TPROXY 与策略路由 | 保留 | Pod IP | 可行的折中，仍需节点侧规则与 `IP_TRANSPARENT` 接收，hudsucker 透明接入缺口仍在 |

说明：

- OpenSandbox 仓库 `wiki/opensandbox-egress-steering-to-node-proxy.md` 中描述的 "准节点级" `gateway_mitm.go` 在 Pod netns prerouting 做 DNAT 后依赖 `SO_ORIGINAL_DST`，其成立前提是网关与规则实际处于同一 netns 语义下；迁移到节点 DaemonSet 前必须核对规则所在 netns 与 conntrack 可见性，不能直接假定跨 netns 成立。
- 送流与选流分离：NetworkPolicy 默认拒绝，只允许 Pod 访问网关；即使代理不可用，流量应被阻断而不是直连外网。init 容器放在 Pod 内且仅给 init 容器 `NET_ADMIN`，应用容器不应持有 `NET_ADMIN`，否则可删除/篡改 iptables 规则。
- 透明入口若启用，需要额外处理：TLS ClientHello 解析、ALPN、HTTP/2 与 gRPC、直连 IP、非标准端口、QUIC/UDP 443、DoH、IPv6、防源 IP 伪造。

### 4.3 规则、403 与失败语义

- 匹配维度：目标 host/port/path/method、源 Pod IP（映射到当前 allocation）、规则优先级与默认拒绝。
- 拒绝：`handle_request` 返回 403 Response；对不允许的 CONNECT 在隧道建立前拒绝；非 443、非 HTTP 的 CONNECT 建议一律 403。
- 默认 `handle_error` 返回 502；应在自定义 handler 中统一失败语义（策略缺失、快照过期、凭证不可用、上游错误均拒绝，避免无凭证透传）。
- 策略快照未加载或版本不匹配时 fail-closed，不允许退化为直通。
- 池化 Pod 复用：用户身份不能只从 Pod IP 静态推导，需要控制面 allocation epoch/token；Pod IP → allocation 映射需处理过期与 IP 复用。
- 防源 IP 伪造：仅凭 Pod IP 做主体时，节点侧要有反欺骗（rp_filter/CNI 强制/显式过滤），否则同节点恶意 Pod 可伪造其他 Pod 源 IP。
- 非拦截 `CONNECT`（`should_intercept_connect=false`）走 `TcpStream::connect(authority)`，绕过自定义 connector，不能用于需要策略控制的上游；隧道白名单需严格限制或直接关闭。

### 4.4 证书与信任

- **私有 CA 注入**：init 容器可注入 CA 文件和环境变量，但需覆盖运行时不统一：Java 需导入 cacerts、Node 用 `NODE_EXTRA_CA_CERTS`、Python/curl/Go 各有变量；静态编译 Rust 二进制或自带 trust store 的工具可能忽略注入；带证书钉扎的客户端会直接拒绝。这属于预期失败，应可观测并计入接入配额。
- **单节点 CA**：`CertificateAuthority` 只拿 authority，拿不到 Pod IP/租户；共享 DaemonSet 最简方案是每节点一份 CA，由该节点 init 容器注入同一节点 CA。密钥只驻留节点内存，不入沙箱。
- **短 TTL 与轮换**：默认 `RcgenAuthority` 叶证书 365 天且缓存约半年，建议自定义 CA 实现短 TTL、内存缓存、私钥轮换；轮换时运行中池化 Pod 的信任库更新需有策略（预热 Pod 注入顺序与续期/重启）。
- **IP 字面量目标**：默认实现对 authority 一律写 DNS SAN，CONNECT 到 IP 时证书 SAN 是 `DnsName("1.2.3.4")`，许多客户端按 IP SAN 校验会失败。需支持 IP 目标时自定义 CA 按 host 类型写 IP SAN。
- **上游 TLS**：默认 rustls connector 使用 webpki 根证书且无客户端证书；访问私有 PKI 上游或需要上游 mTLS 时用自定义 connector。

### 4.5 凭证替换与网络授权

- hudsucker 的 handler 足以实现按规则 header/query/body 替换与响应脱敏，但匹配引擎、body 大小上限、内容编码处理、凭证版本校验（revision/TOCTOU）、拒绝客户端自带 `Authorization` 外泄、日志脱敏均需自建。
- 策略与凭证从 Go 控制面以快照 + 增量订阅下发；请求路径避免同步控制面 RPC。
- 网络层授权（L4/域名沙箱放行）与凭证层授权（L7 按 route 注入）保持两条独立边界，避免一个规则系统同时决定网络可达性和凭证暴露。
- 非 HTTP TLS（数据库、SMTP 等）不在 hudsucker 能力内：要么在 CONNECT/端口层拒绝，要么另行实现 SNI 直通转发（且直通会失去内容审计能力）。

### 4.6 双向 mTLS（可选 Pod 验证）

透明 MITM 场景下客户端 TLS 对端是被伪造的上游主机名，沙箱内通用应用不会携带 Pod 客户端证书；`RcgenAuthority` 固定 `with_no_client_auth()`，hudsucker 的代理监听器也没有入站 TLS，因此代理级客户端证书认证无法直接实现。

可选替代：

- 控制面 ↔ DaemonSet 使用 mTLS。
- Pod 侧使用 Pod IP（防伪造）+ 分配时下发的短期 token/占位符 env + NetworkPolicy 外栅栏。
- 每 Pod 轻量转发器/sidecar 做 mTLS，或使用集群 CNI 原生能力（如 Cilium 的 mutual auth/SPIFFE）。
- 显式代理外层加 TLS + 客户端证书需要客户端与数据面同时改造，语言客户端支持参差，不建议 v1。

### 4.7 HTTP/2、gRPC 与其他协议边界

- 若开启 `http2` feature，`RcgenAuthority` 会将 `h2` 加入 ALPN，但默认 server 仅为 HTTP/1.1、上游请求也被强制为 HTTP/1.1，存在协商不一致风险；建议关闭该 feature，仅承诺 HTTP/1.1 语义的 HTTP(S)/WebSocket。
- gRPC 与 WebSocket over HTTP/2 不在范围；需要时重新选型（fork 改造或换用成熟 L7 数据面）。
- QUIC/UDP 443、DoH、直连 IP、非 HTTP 协议需要外栅栏阻断或由其他组件处理，不能依赖 HTTP 代理兜底。

---

## 5. 风险与未验证项

- 以上为源码级评估，未写运行时代码、未做压测；并发连接数、内存占用、P99 延迟、证书签发/缓存开销均未实测。
- 未验证内核/CNI 差异下的 TPROXY/anti-spoof 行为；送流方案落地前需按验收判据做 PoC。
- 未验证 gVisor 环境（iptables nat/TPROXY 不兼容），若集群启用 gVisor 需换方案。
- 未验证各类客户端（浏览器、curl、Python requests、Go、Node、Java、Rust）对注入 CA 与 IP SAN 的接受情况。
- hudsucker 分支/版本维护、上游响应速度、安全公告处理流程未评估。

---

## 6. 建议的最小 PoC 与验收判据

围绕已确认的吸收标准，PoC 建议：

1. DaemonSet 运行 hudsucker（关闭 `http2` feature），显式代理接入，init 容器注入 CA 与 `HTTP(S)_PROXY`。
2. `CONNECT` 任意域名/随机 SNI，完成 TLS 终止并转发；命中拒绝规则返回 403；验证 SSE/大 body 流式透传。
3. 自定义 CA：短 TTL、cache 扩容、IP 字面量目标 SAN 验证。
4. 自定义 connector：上游私有 CA、上游客户端证书、固定上游 IP。
5. 透明送流（若必须）：按第 4.2 节选 TPROXY/fwmark 路线，先验证原始目的保留、源 IP、直连 IP、非标端口、IPv6、防伪造。
6. 压测：单节点多 Pod 并发 CONNECT/HTTPS 请求，记录内存、CPU、P99、证书缓存命中率。

验收判据：

| 判据 | 验证方式 |
|---|---|
| 任意 SNI 终止 | 随机域名 CONNECT + 客户端信任私有 CA 后请求成功 |
| 规则 403 | 命中拒绝规则返回 403，且不产生上游连接 |
| 原始目的正确 | 直连 IP、非标准端口、HTTPS 三类请求均拨对上游（透明路径必测） |
| 不可绕过 | 无代理环境变量、直连 IP、DoH、QUIC、IPv6 均被外栅栏拦截 |
| 失败语义 | 策略快照缺失/网关故障时拒绝，不直连 |
| 多租户隔离 | A 沙箱请求不会触发 B 沙箱的绑定或凭证 |
| 资源 | 每节点 P99、内存、并发连接数在预算内 |
