# Higress 2.2.3：WASM 内存遗留问题、只读 ext_proc 与 Body 改写插件实践

> 文档版本: v1.0
> 日期: 2026-12-12
> 状态: 上游 issue/PR 调研 + Higress 源码核对
> 适用范围: Higress 2.2.3（Envoy 1.36）、WasmPlugin、ext_proc、golang-filter
> 说明: 未在真实生产集群做压测的结论会标注“需实测”。

---

## 0. 结论

- **2.2.3 的网关实际基于 Envoy 1.36，不是 1.32。** `ext_proc.observability_mode` 从 Envoy 1.30 就已提供，1.32 和 1.36 都支持，所以“只读 ext_proc”在版本能力上没有障碍；真正需要关注的是语义限制和流量开销。
- **WASM 的“内存遗留”主要不是 Go 代码里的传统泄漏，而是 WASM 线性内存只增不减、VM 代际回收不及时、以及每个 WasmPlugin CR 独立实例化 VM 三者叠加的结果。** 上游 #3920 已被维护者定性为运行时机制约束，而不是普通 leak。
- **2.2.3 带上了关键的缓解补丁：** 移除按请求数触发的主动重建（#3923）、MCP filter 超过 200 MiB 触发重建（#3922）、Envoy 侧按“当前代是否仍有活跃流”决定是否重建（higress-group/envoy#23）、以及空闲 VM 定时回收和内存阈值回收（higress-group/envoy#24）。这些补丁降低重建抖动、加速空闲代回收，但不能根治“每 CR 一个 VM”“单次大 Body 直接打爆 1 GiB”“长连接阻止重建”这三类问题。
- **只读需求用 `observability_mode: true` 是正确方向，但只适合“观察/审计/旁路”。** 它不暂停 filter chain、不等待处理器响应、忽略处理器的返回，因此不能用于鉴权、拦截、限流或改写；需要这些能力时必须用普通 ext_proc 或 WASM。
- **对 LLM SLA 观测，ext_proc observability 技术上能覆盖你列的指标，但不建议作为唯一采集面。** Higress 的 `ai-statistics` 已经提供 model、input/output token、首 token 时延、总时延、失败计数等指标；access log 提供带宽、状态码和 `response_code_details`；vLLM 指标提供真正的上游排队数。ext_proc 更适合补充 Body 级自定义属性、协议特例和审计，并且必须采样和限流。
- **需要修改请求/响应 Body 的插件，优先按 Body 大小和流量形态选型：** 小 Body、低延迟、协议适配 → WASM；大 Body、流式、复杂转换 → ext_proc（BUFFERED/STREAMED）；必须 in-process 且能维护 `.so` → golang-filter；只读审计 → ext_proc observability。无论哪条路线，**Body 硬上限、避免全量复制、控制每插件 VM 数量**都是第一优先级。

---

## 1. 版本前提：2.2.3 到底用的是哪个 Envoy

| 项目 | 事实 | 证据 |
|---|---|---|
| Higress 2.2.3 的 Envoy 基线 | `higress-group/envoy:envoy-1.36`，即 Envoy 1.36 分支 | PR [#3987](https://github.com/higress-group/higress/pull/3987) 明确写到 submodule 在 `higress-group/envoy:envoy-1.36`；v2.2.3 release notes 列出该 PR |
| 2.2.3 是否包含 VM 回收优化 | 包含 `higress-group/envoy#23` 和 `#24` | PR [#3987](https://github.com/higress-group/higress/pull/3987) 包含 #23；PR [#4017](https://github.com/higress-group/higress/pull/4017) 包含 #24 |
| ext_proc observability 的引入版本 | Envoy 1.30 起存在；1.29 的 proto 中还没有该字段 | Envoy v1.29.0 的 `ext_proc.proto` 无 `observability_mode`；v1.30.0 起有 |
| Higress 是否有独立 ExtProc CRD | 当前代码中没有看到独立的 ExtProc CRD；ext_proc 通过 EnvoyFilter 注入，InferencePool 场景由控制面生成 | `pkg/ingress` 中只有 InferencePool 的 `enableExtProc`；`hgctl` 的 bootstrap 扩展清单包含 `envoy.filters.http.ext_proc` |
| ext_proc 是否编译进网关 | 是。`hgctl` 生成的 bootstrap 扩展清单同时列了 `envoy.ext_proc` 和 `envoy.filters.http.ext_proc` | `hgctl/cmd/hgctl/config/testdata/config/output/out.bootstrap.yaml` |

**结论：** 不需要为了“Envoy 1.32 的 observability filter”专门找 1.32；2.2.3 的 1.36 已经包含该能力。需要验证的是网关镜像里 ext_proc 是否被裁剪，以及 EnvoyFilter 的插入位置是否正确。

---

## 2. WASM 插件内存遗留问题

### 2.1 机制模型

理解下面四层，后面的现象都能对上：

1. **每个 WasmPlugin CR 对应一个 ECDS Wasm 资源，每个 worker 线程（以及 main thread）各有一个 VM。** 当前 Higress 生成的 `vm_config` 没有设置 `vm_id`，所以同一个模块被多个 CR 引用时不会共享 VM。上游 #5344 的实测是 19 个 CR、`wasm.envoy.wasm.runtime.v8.active=84`，约等于“每 CR × 每 worker 一个 VM”。
2. **V8/WASM 线性内存只增不减。** Go GC 回收的对象会回到 VM 内部的堆，但 VM 不会把线性内存还给 OS；只有 VM 被重建或销毁，内存才真正释放。维护者在 #3920 和 #3917 都明确说明了这一点。
3. **主动重建受“当前代是否还有活跃流”约束。** 如果有长连接、SSE、慢上传等 in-flight 请求持有当前代，Envoy 会跳过主动重建；旧代也必须等引用它的流结束后才能销毁。日志里对应 `wasm vm proactive rebuild skipped: current generation has N active streams`。
4. **重建只重置 VM 内部状态，不等于进程 RSS 一定下降。** V8/分配器/THP 可能保留已释放的页；#3917 的实测是重建已经触发，但 Envoy RSS 没有回落。判断“是否泄漏”要看重建完成且网关空闲后的 RSS，而不是只看 `rebuild_total`。

### 2.2 上游已知问题清单

| Issue/PR | 现象 | 根因/结论 | 状态与对 2.2.3 的意义 |
|---|---|---|---|
| [#3920](https://github.com/higress-group/higress/issues/3920) | all-in-one 中 Envoy RSS 4.3 GB，`/memory` 只有约 754 MB；`active=198`、`created=504`；改 ai-proxy 配置后内存下降 | 按请求数重建造成 VM churn；旧代被 in-flight 请求/长连接拖住；WASM 线性内存不归还 OS。维护者最终定性为运行时机制约束 | 已关闭为 mechanism-level；2.2.3 带入 Envoy #23/#24。仍需监控 `active/created`，并控制长连接 |
| [#4032](https://github.com/higress-group/higress/issues/4032) | 2.2.3、8 个插件、`concurrency=2`，预期 24 个 active VM，实际 32，created 40 | 没有维护者解释；可能与 main thread、ECDS 重载代际、启动期重建有关 | 仍 open。不要只用“插件数 × (worker+1)”做精确容量承诺，按 1.5～2 倍留余量并实测 |
| [#5344](https://github.com/higress-group/higress/issues/5344) | 4300 条 Ingress、19 个 WasmPlugin CR，网关 RSS 7.4 GB；40 小时 `created=920` vs `active=84` | ECDS 资源未设置 `vm_id`，每 CR 独立 VM；路由变更风暴触发全量重建 | 仍 open；提案按模块内容哈希设置 `vm_id`，截至 2026-12-12 未见合并。**不要把一个插件拆成大量小 CR** |
| [#3917](https://github.com/higress-group/higress/issues/3917) | MCP `tools/call` 返回 10～50 MiB，Envoy anonymous RSS 持续上涨；空闲 10 分钟不回落 | 大 Body 全量缓冲 + WASM 线性内存；#3922 增加 200 MiB 重建，但重建不保证 RSS 下降 | 仍 open；2.2.3 含 #3922。仍需要响应体大小上限 |
| [#5364](https://github.com/higress-group/higress/issues/5364) | ai-proxy 在约 1 GiB 时 OOM，`wasm_fail_stream` 大量 503；`FAIL_OPEN` 后仍持续失败 | 单次请求中的全量字符串/JSON 复制；200 MiB 阈值只在请求头阶段检查；运行时 trap 后 VM 不自动恢复 | 仍 open；2.2.3 移除按请求数重建，但没有硬性 Body 上限。需要 Body cap + 恢复/重启策略 |
| [#4157](https://github.com/higress-group/higress/issues/4157) | ai-data-masking 开启后立即 OOM | 插件侧 Body/正则处理导致大分配 | 仍 open；属于插件实现问题，升级网关不一定解决 |
| [#5377](https://github.com/higress-group/higress/issues/5377) / [#5378](https://github.com/higress-group/higress/issues/5378) / [#5379](https://github.com/higress-group/higress/issues/5379) | 主动重建后，旧代注册的 shared queue 收不到通知，暂停的请求直到客户端超时 | `proxy-wasm-cpp-host` 的 `SharedQueue::enqueue` 按 `vm_key` 找“最新 VM”，而不是注册队列的那一代 | 仍 open，2.2.5/main 已复现；2.2.3 使用同一 host 代码路径，需关注。设计/提案已开 |
| [#598](https://github.com/higress-group/higress/issues/598) | 缺少 Go 插件内存安全 e2e | 长期存在的测试缺口 | open；不要把“单测通过”当成内存安全证明 |
| [#4657](https://github.com/higress-group/higress/issues/4657) | `LogDebugf` 在 debug 关闭时仍格式化参数 | 参数构造发生在调用前，可能产生大分配 | open；Body 转 string 的 debug 日志要特别小心 |

### 2.3 2.2.3 带来的实际变化

| 变更 | 作用 | 不能解决什么 |
|---|---|---|
| #3923 移除 `WithRebuildAfterRequests(1000)` | 减少稳定流量下的 VM 重建抖动 | 不减少单次请求的峰值分配；不解决 1 GiB 上限 |
| #3922 MCP filter 超过 200 MiB 触发重建 | 给 MCP 大响应一个兜底 | 重建不保证 RSS 回落；单次 50 MiB 响应仍可能把水位推高 |
| Envoy #23 按活跃代决定主动重建 | 旧代还活着但当前代空闲时，允许重建当前代；两代都活跃时才跳过 | 长连接一直不断时仍然无法重建 |
| Envoy #24 空闲 VM 定时回收 + `envoy.wasm.reclaim.memory_threshold_bytes` | 不用等下一个请求就能回收空闲 VM；超过阈值触发 `rebuild_memory_total`；增加回收延迟统计 | 不改变“每 CR 独立 VM”的模型；不提供硬性 Body 上限 |

**一句话：2.2.3 把“无谓重建”和“空闲代不回收”两个问题压下去了，但“VM 数量随 CR 数量增长”“单请求大分配”“长连接阻止回收”仍然需要配置和插件实现来兜底。**

### 2.4 观测与排查 runbook

#### 必看指标

```bash
curl -s 'http://127.0.0.1:15000/stats?filter=wasm.envoy.wasm.runtime.v8' \
  | egrep 'active|created|rebuild|recover|crash|memory_size'
```

| 指标 | 含义 | 异常信号 |
|---|---|---|
| `wasm.envoy.wasm.runtime.v8.active` | 当前存活的 V8 VM 数 | 持续上涨；远高于“插件数 × (worker+1)” |
| `wasm.envoy.wasm.runtime.v8.created` | 累计创建 VM 数 | 与 active 差距持续拉大，说明代际在堆积或回收慢 |
| `...plugin.<ns>.<name>.worker_N.memory_size` | 每个 worker 上该插件的线性内存 | 接近 1 GiB；单个 worker 明显高于其他 worker |
| `...rebuild_total` / `rebuild_memory_total` / `rebuild_periodic_total` | 重建次数及触发原因 | 短时间快速增长；`rebuild_memory_total` 持续增长 |
| `...crash_total` / `recover_total` / `recover_error` | 运行时崩溃与恢复 | `crash_total > 0`；`recover_error > 0` |
| `...vm_reload_success` / `vm_reload_failure` | FAIL_RELOAD 路径 | failure 增长 |

#### 进程级内存

```bash
curl -s http://127.0.0.1:15000/memory
ps -o pid,rss,vsz,cmd -p <envoy-pid>
grep -E 'Rss:|Anonymous:|AnonHugePages:|Private_Dirty:' /proc/<envoy-pid>/smaps_rollup
```

`/memory` 的 `total_physical_bytes` 明显小于 RSS 时，差额通常在分配器/THP/未归还页，不一定是 WASM 泄漏。判断顺序：

1. `active` 是否持续上涨；
2. `created - active` 是否持续扩大；
3. 重建完成后空闲一段时间，RSS 是否回落；
4. 如果重建完成且空闲后 RSS 仍不回落，再怀疑 host/allocator 或具体插件的长期引用。

#### 关键日志

```bash
egrep 'wasm vm requested rebuild|wasm vm rebuild success|old wasm vm handle is still in use|proactive rebuild skipped|~Wasm|RuntimeError|wasm_fail_stream' gateway.log
```

- `old wasm vm handle is still in use`：旧代还被请求/流持有。
- `proactive rebuild skipped: current generation has N active streams`：当前代仍有活跃流，重建被跳过。
- `RuntimeError` + `wasm_fail_stream`：VM trap，后续请求可能持续 503，直到恢复或 Pod 替换。

#### 检查 ECDS 的 `vm_config`

```bash
curl -s http://127.0.0.1:15000/config_dump \
  | jq '.. | objects | select(has("vm_config")) | .vm_config' \
  | head -80
```

重点看是否设置了 `vm_id`。当前 Higress 默认不设置；如果同一个模块被多个 CR 引用，VM 不会共享。

### 2.5 2.2.3 的治理清单

| 措施 | 建议 | 说明 |
|---|---|---|
| 控制插件 CR 数量 | 一个插件尽量一个 CR，用 `matchRules` 表达路由差异 | 每多一个 CR，就多一份“每 worker 一个 VM”的内存 |
| 控制 `concurrency` | 按 CPU 和内存反推，不要盲目给大 | VM 数约等于“插件数 × (concurrency + 1)”，内存按乘法增长 |
| 设置网关内存 limit | 按“单 VM 峰值 × VM 数 + Envoy 基线 + 余量”估算 | 8 个插件 × 3 个 VM × 20～90 MB 已经是 0.5～2 GB 量级 |
| Body 硬上限 | 每个 Body 插件都要有 `maxBodyBytes`，超限 413 | 200 MiB 重建阈值不能替代单请求硬上限 |
| 长连接 | 评估 SSE/上传的最长持续时间；必要时设置最大连接时长/空闲超时 | 长连接会阻止主动重建；不要为了回收而随意断开业务 SSE |
| 重建阈值 | 保留 200 MiB 级别阈值，但不要设得过低 | 过低会引入重建 churn；过高会让单 VM 逼近 1 GiB |
| 失败策略 | 非关键转换用 `FAIL_OPEN`，同时告警 `crash_total` / `wasm_fail_stream` | `FAIL_OPEN` 不保证 VM 自动恢复；必要时重启 Pod 或触发重建 |
| 版本 | 2.2.3 是包含关键补丁的基线；如不受版本约束，评估 2.2.8 | 截至 2026-12-12 最新为 2.2.8；升级前对照 release notes 和 #5377 状态 |

---

## 3. 只读 ext_proc：`observability_mode` 是不是最佳实践

### 3.1 结论

**是，但限定在“只观察、不决策、不改写”的场景。** Envoy 的 `observability_mode` 就是为“把请求/响应副本发给外部处理器做观察”设计的：它采用 “Send and Go”，不暂停 filter chain，忽略处理器返回，因此不会因为处理器慢或挂掉而阻塞业务请求。对只读审计、旁路分析、Body 采样、DLP 观察这类需求，它比普通 ext_proc 更合适。

如果需求里包含“根据读取结果放行/拒绝/改写”，那它就不是只读需求，应该用普通 ext_proc（同步、可返回响应）或 WASM/ext_authz。

**针对你列的 LLM SLA：**“每个 model id 的排队数、延迟、错误率、带宽、TTFT、TPS、错误码分布、输入/输出 token 分布”都属于“边缘可观测”指标，ext_proc observability 理论上都能算。但“能算”不等于“该用它算”：这些指标里有相当一部分 `ai-statistics` 已经做得更便宜、更稳定；ext_proc 更适合做 Body 级扩展，而不是替代内置遥测。

### 3.2 语义与限制（Envoy 1.30+）

| 语义 | 说明 |
|---|---|
| 不暂停 filter chain | “Send and Go”，请求继续往下走；处理器响应被忽略 |
| 只支持 STREAMED Body | `request_body_mode` / `response_body_mode` 设为 `BUFFERED` 会被忽略；`NONE` 仍然有效 |
| 处理器不应返回响应 | 返回也会被忽略；处理器可以主动关闭 stream 表示不再需要数据 |
| `message_timeout` 不生效 | 因为不等待响应；用 `deferred_close_timeout` 约束 gRPC stream 的延迟关闭 |
| 默认延迟关闭 5s | `deferred_close_timeout` 默认 5000 ms；客户端到后端流结束后，gRPC stream 可能还会保留一段时间 |
| 没有流控 | Envoy 1.32/1.36 的 proto 明确警告：流控仍在开发中（envoyproxy/envoy#33319），处理器慢时可能被压垮 |
| 每路由只能禁用/改 processing mode | `ExtProcPerRoute` 只有 `disabled` 和 `overrides.processing_mode` 等；没有 per-route 的 `observability_mode` 开关 |
| `failure_mode_allow` 仍建议 true | gRPC stream 无法建立/提前关闭时继续业务；只读场景没有理由让它影响流量 |

### 3.3 适用与不适用

**适用：**

- 请求/响应 Body 的审计、采样、旁路归档；
- 外部安全/合规系统做“观察告警”，不参与放行决策；
- 线上问题复现：把特定路由的流量副本送给分析服务；
- 需要 Body 内容，但 access log/OTel 只覆盖 header/status/latency 的场景。

**不适用：**

- 鉴权、授权、限流、拦截、重定向；
- 请求/响应 Body 改写；
- 需要“处理器返回结果后再继续”的同步策略；
- 对每个请求都做重 CPU 分析且没有采样/背压的高 RPS 场景。

**更便宜的替代：**

- 只要 header/status/latency：access log + OTel metrics/traces，不要上 ext_proc；
- 只要 header 级策略：WASM 或原生 filter；
- 需要 in-process 读 Body：golang-filter，避免 gRPC 网络 hop。

### 3.4 LLM SLA 指标映射：ext_proc 能做什么，谁更适合做

先把指标定义和采集面拆开。下面的“ext_proc 可采集”指 observability 模式下能在处理器里算出来，不代表推荐用它做唯一来源。

| SLA 指标 | 定义 | ext_proc observability | 更合适的来源 | 备注 |
|---|---|---|---|---|
| model id | 请求 JSON 的 `model`，或 Gemini 路径里的模型名 | 可以。请求 Body 重组后取 `model`；放在 ai-proxy 之后取“实际发往上游的模型”，之前取“客户端请求的模型” | `ai-statistics` 已内置请求 model 提取，并记录 `ai_model` 维度 | 先明确要“客户端模型”还是“路由后的上游模型” |
| 排队数 | 等待被模型服务处理的请求数 | **只能算网关侧 in-flight**，看不到模型服务内部 waiting queue | vLLM 的 `vllm:num_requests_waiting` / `vllm:num_requests_running`；外部 API 用并发/限流头做代理指标 | vLLM 指标是 per-pod；一 pod 一 model 才能直接当 per-model，多模型/LoRA 需做 pod→model 映射。`ai-load-balancer` 读取这些指标用于选端点，网关指标导出需另接 vLLM/Prometheus |
| 延迟 | 请求到响应结束的总时长 | 可以。request headers/body 到 response end | access log 的 `duration`；`ai-statistics` 的 `llm_service_duration` | 非流式请求的“总时长”就是主要延迟 |
| TTFT | 首个**内容 token** 的时间 | 可以。需跳过 role-only、usage-only、空 delta 的 SSE chunk | `ai-statistics` 的 `llm_first_token_duration` | 内置实现按“首个 streaming body chunk”计时，严格 TTFT 要按 content delta 修正 |
| TPS | 输出 token 数 / 生成时间 | 可以。需拿到 output token 和首/末内容 chunk 时间 | 由 `ai-statistics` 的 output token + duration 派生；或日志后计算 | 先定义分母：`last_content - first_content` 还是总时长 |
| 错误率 | 失败请求数 / 总请求数 | 可以。HTTP status + SSE error 事件 + 错误 Body | access log 状态码；`ai-statistics` 的 `llm_failure_count` | 流式 200 后报错必须解析 SSE，不能只看状态码 |
| 错误码分布 | 4xx/5xx、`response_code_details`、供应商 error code | 可以。解析响应 Body/SSE 的 `error.code` / `error.type` | access log 的 `response_code`、`response_code_details`；错误 Body 进日志 | 供应商错误码不统一，需要按 provider 做映射 |
| 占用带宽 | 请求/响应 Body 字节数 | 可以。累计 chunk 字节 | access log 的 `bytes_received` / `bytes_sent` | access log 更便宜；注意压缩前后口径 |
| 输入 token 分布 | prompt tokens 的分布 | 可以。优先取 usage；缺失时 tokenizer 估算 | `ai-statistics` 的 `input_token`（counter）+ 日志；分布用日志/直方图 | usage 最准；估算要打 `token_source=tokenizer` 标签 |
| 输出 token 分布 | completion tokens 的分布 | 可以。流式末尾 usage 或 tokenizer 累计 | `ai-statistics` 的 `output_token`（counter）+ 日志；分布用日志/直方图 | OpenAI 流式需要 `stream_options.include_usage=true` |
| 并发数 | 网关侧同时处理的请求数 | 可以。request 开始 +1，stream end -1 | 由 access log/网关指标派生；ext_proc 也能算 | 这是“网关并发”，不是“模型排队” |

**关键结论：**

1. **标准 LLM SLA（model/token/TTFT/总时长/失败计数）优先用 `ai-statistics`。** 它在 WASM 内执行，不需要把每个 SSE chunk 复制到外部 gRPC 服务；README 明确给出 `route_upstream_model_consumer_metric_*` 指标和 `ai_log` 字段。
2. **带宽、状态码、`response_code_details` 优先用 access log。** ext_proc 再算一遍是重复劳动。
3. **真正的“排队数”要去模型服务侧取。** 网关只能看到自己已经转发出去的 in-flight；vLLM 的 waiting/running 才是模型侧的队列。`ai-load-balancer` 的 `endpoint_metrics` 已经解析这些指标用于选端点，但没有把它们导出成网关指标。
4. **ext_proc 的价值在“Body 级自定义维度”**：例如按 prompt 分类、租户、业务标签、自定义协议字段、审计归档，或者 `ai-statistics` 尚未覆盖的供应商协议。把它当“统一 SLA 采集器”会重复实现 SSE framing、token 统计、指标导出和背压。

### 3.5 如果坚持用 ext_proc 做 LLM SLA：处理器设计

ext_proc 的 gRPC stream 是按 HTTP stream 建立的，处理器可以在一条 stream 内把 request 和 response 关联起来。一个可用的处理器至少要有下面的状态机。

#### 3.5.1 每条 stream 的状态

```go
type StreamState struct {
    StartTime        time.Time
    RequestBodyEnd   time.Time
    Model            string
    RequestBytes     int64
    ResponseBytes    int64
    StatusCode       int
    FirstContentAt   time.Time
    LastContentAt    time.Time
    InputTokens      int64
    OutputTokens     int64
    TokenSource      string // usage | tokenizer
    ErrorCode        string
    StreamError      bool
}
```

消息顺序不是永远“请求 Body 全部结束才来响应头”：上游可能提前返回 4xx/5xx，response headers 会先到。状态机要允许：

- request headers → request body chunks → response headers → response body chunks → trailers；
- request body 未结束时收到 response headers（早失败）；
- response body 结束后仍有 trailers；
- gRPC stream 提前关闭/超时，必须清理状态，避免处理器自身内存泄漏。

#### 3.5.2 SSE framing

LLM 流式响应不是“一个 chunk 一个完整事件”。必须按 SSE 规则重组：

- 以空行（`\n\n`）分隔事件；
- 一个事件可以有多行 `data:`，需要拼接；
- 忽略注释行（`:` 开头）和 keepalive；
- 识别 `data: [DONE]`；
- 识别 `data: {"error": ...}` 或 `event: error`；
- 跳过 role-only、usage-only、空 `delta.content` 的 chunk，避免 TTFT 偏早；
- 处理跨 chunk 截断的 JSON/SSE 行。

Higress `ai-statistics` 的 `sse_framer.go` 就是为这个问题写的，可以直接参考它的边界处理；这也是“为什么不要轻易自己写 ext_proc LLM 采集器”的原因之一。

#### 3.5.3 TTFT / TPS / token 口径

| 指标 | 推荐口径 | 备注 |
|---|---|---|
| TTFT | `FirstContentAt - RequestBodyEnd` | 排除客户端上传耗时；如果要用户体感，改用 `StartTime` |
| 总延迟 | `LastContentAt - StartTime` | 非流式请求 `FirstContentAt == LastContentAt` |
| TPS | `OutputTokens / (LastContentAt - FirstContentAt)` | 分母是生成窗口；也可同时记录 `OutputTokens / (LastContentAt - StartTime)` 作为端到端 TPS |
| 输入 token | 优先 `usage.prompt_tokens` / `usage.input_tokens`；缺失时 tokenizer | 打 `token_source` 标签，避免把估算值当精确值 |
| 输出 token | 优先 `usage.completion_tokens` / `usage.output_tokens`；缺失时 tokenizer | OpenAI 流式需 `stream_options.include_usage=true`；ai-proxy 默认注入，但会尊重显式 false |

#### 3.5.4 指标 schema

建议用直方图而不是只有 counter，才能看分布：

```text
llm_requests_total{model, provider, route, status, error_code}
llm_request_duration_seconds{model, stream}          # histogram
llm_ttft_seconds{model, stream}                      # histogram
llm_tps{model}                                       # histogram
llm_input_tokens{model, token_source}                # histogram
llm_output_tokens{model, token_source}               # histogram
llm_inflight_requests{model}                         # gauge
llm_bandwidth_bytes_total{model, direction}          # counter
llm_stream_errors_total{model, error_code}           # counter
```

注意事项：

- **基数控制：** `model` 可能很多，尤其带版本号/租户后缀；把长尾归并到 `other`，不要把 prompt、request id、user id 放进标签。
- **队列 gauge 的语义：** 在 request headers 时 +1，在 stream end/错误/超时时 -1；这是“网关 in-flight”，不是模型 waiting queue。
- **超时清理：** 给每条 stream 状态设置 TTL；gRPC stream 异常断开时要能回收，否则处理器自己会内存泄漏。
- **背压：** `observability_mode` 没有流控，处理器必须限制并发 stream 数、单 stream 状态大小和导出队列长度；超限时丢弃采样而不是无限堆积。
- **导出：** 用 OTel metrics/Prometheus exporter，批量导出；不要每个 chunk 发一次远程写。

#### 3.5.5 过滤器顺序

这是最容易出错的地方：

- ext_proc 放在 **ai-proxy 之后**：看到的是 ai-proxy 转换后的上游协议和实际 model，适合统计“模型服务实际收到的请求”。
- ext_proc 放在 **ai-proxy 之前**：看到的是客户端原始协议和请求 model，适合统计“客户端意图”。
- 如果 ai-proxy 会改写 Body/协议，放在它之前或之后会得到完全不同的 token 统计和错误码；必须二选一并在文档里写清楚。
- 不要再把 ext_proc 放在另一个 Body 改写 filter 之后还期望看到客户端原文；filter 链是流水线，看到的是前序处理后的结果。

### 3.6 推荐架构：`ai-statistics` 为主，ext_proc 为辅

```text
Client
  │
  ▼
Higress Gateway
  ├─ ai-proxy            # 协议转换、model 映射、注入 stream_options.include_usage
  ├─ ai-statistics       # WASM，进程内；model/token/TTFT/总时长/失败计数
  ├─ ext_proc observability（可选，采样）  # Body 级自定义属性/审计
  └─ access log / OTel   # 状态码、response_code_details、bytes
  │
  ▼
Model Service (vLLM / TGI / 外部 API)
  └─ vLLM metrics: vllm:num_requests_waiting / running
        │
        ▼
   Prometheus / OTel Collector / ClickHouse / Loki / Grafana
```

分工建议：

| 层 | 负责 | 不负责 |
|---|---|---|
| `ai-statistics` | model、input/output token、TTFT、总时长、失败计数、`ai_log` | 上游排队数、错误码细分、带宽 |
| access log / OTel | 状态码、`response_code_details`、bytes、trace | Body 内容、token 细节 |
| vLLM / 模型服务指标 | waiting/running queue、KV cache、GPU 利用率 | 网关侧路由/租户维度 |
| ext_proc observability | Body 级自定义属性、协议特例、审计、采样后的深度分析 | 全量标准指标、鉴权/拦截 |

`ai-statistics` 的关键配置建议：

```yaml
use_default_response_attributes: true   # 生产高并发推荐；不缓冲流式响应体
# 需要完整 messages/answer 时才用 use_default_attributes: true
```

注意：`ai-statistics` 当前指标是 **counter**，代码里还有 `TODO: add more metrics in Gauge and Histogram format`。上游 #4446 已经提出原生 Histogram + In-flight Gauge 的增量方案（见 3.7）；在它落地前，要看输入/输出 token 分布、TTFT 分布，有两个选择：

1. 把 `ai_log` 落到 Loki/ClickHouse/ES，用日志做 histogram/quantile；
2. 扩展 `ai-statistics` 或另写一个 WASM 插件，输出 Prometheus histogram。

如果只想要“平均值”，现有 counter 足够；如果要 P50/P95/P99 分布，必须有直方图或明细日志。

**建议的看板/告警：**

- 每 model：QPS、in-flight、waiting/running queue、TTFT P50/P95/P99、总延迟 P95/P99、TPS、输入/输出 token P50/P95、错误率、4xx/5xx/429 分布、字节数。
- 告警：TTFT P95 超阈值、错误率突增、429 突增、waiting queue 持续高位、TPS 明显下降、单 model token 成本异常。
- 基数：model 维度做白名单/归并；不要把 prompt/request id 放进指标标签。

### 3.7 上游提案 #4446：原生 Histogram + In-flight Gauge

> 提案：[higress-group/higress#4446](https://github.com/higress-group/higress/issues/4446)
> 状态：open Proposal；截至 2026-12-12 没有关联 Design、TASK 或 PR，按 `AGENTS.md` 的 issue-spec 门禁尚未进入实现。

#### 3.7.1 要解决的问题

当前 `ai-statistics` 的 TTFT 和总时长只有“累计值 + 计数”两个 counter：`llm_first_token_duration`、`llm_service_duration`、`llm_stream_duration_count`、`llm_duration_count`。这能算平均值和速率，但没有原生 P50/P95/P99 分布，也没有“当前有多少 AI 请求正在处理”的瞬时值。

#4446 的目标是加三个原生指标，同时保持现有 counter 的名称和更新行为不变：

| 新指标 | 类型 | 单位 | 说明 |
|---|---|---|---|
| `llm_first_token_duration_histogram` | Histogram | 毫秒 | 每个流式响应记录一次 TTFT |
| `llm_service_duration_histogram` | Histogram | 毫秒 | 流式/非流式响应各记录一次总时长 |
| `llm_in_flight_requests` | Gauge | 请求数 | 当前已进入插件、尚未结束的 AI 请求 |

指标名继续复用现有的 `route.<route>.upstream.<cluster>.model.<model>.consumer.<consumer>.metric.<name>` 布局，维度仍是 route / cluster / model / consumer，不引入自定义 label。

#### 3.7.2 生命周期与边界

#4446 对 Gauge 的配对要求很严格：

1. 请求解析出 model、拿到完整 metric 维度后，定义或复用对应 Gauge，`+1`，并在请求 context 记下“已加”标记和 Gauge handle。
2. 正常完成、流式完成、错误、local reply、客户端 abort，都统一在 `ProcessStreamDone` 里 `-1`。这个回调在 HTTP context 销毁前执行，是可靠的最终扣减点。
3. 只有真正加过的请求才扣减；被 path 规则跳过、没走到加点的请求不扣减，避免 Gauge 变成负数。
4. 每个请求最多加一次、最多减一次；需要幂等标记，防止重复回调导致多减。
5. Histogram 只在有观测值时记录：非流式请求只记总时长，不记 TTFT；流式请求在首个有效 token 时记 TTFT，在结束时记总时长。

提案明确保留现有 counter：同一请求序列下，`llm_first_token_duration`、`llm_service_duration`、`llm_stream_duration_count`、`llm_duration_count` 的名称和值不变。新指标用独立后缀，避免 Envoy 把同一个名字定义成两种 metric 类型。

#### 3.7.3 实现要点

当前固定的 SDK 已经具备所需 host call：

```go
gauge := proxywasm.DefineGaugeMetric(name)
gauge.Add(1)
gauge.Add(-1)

hist := proxywasm.DefineHistogramMetric(name)
hist.Record(value) // uint64
```

实现时建议：

- `AIStatisticsConfig` 增加 `gaugeMetrics map[string]proxywasm.MetricGauge` 和 `histogramMetrics map[string]proxywasm.MetricHistogram`，与现有 `counterMetrics` 一样按生成后的指标名缓存。
- 增加 `addGauge`、`recordHistogram` 之类的 helper；metric 定义/更新失败要留在现有的 observability fail-open 边界内，不能影响请求/响应 Body。
- `DefineHistogramMetric` 只定义名字，不定义 bucket。Envoy 的 bucket 通过 bootstrap 的 `stats_config.histogram_bucket_settings` 按指标名配置；不配置时使用 Envoy 默认 bucket。TTFT、总时长、token 数、TPS 的建议 bucket 不同，需要分别配。
- 单位要和现有 counter 对齐：#4446 用毫秒；如果下游按 Prometheus 惯例想要秒，可以在指标名上写 `_milliseconds`，或用 recording rule 转成秒，避免“名字是秒、值是毫秒”的歧义。
- TPS 是小数，而 `MetricHistogram.Record` 只接受 `uint64`；后续如果加 TPS histogram，需要放大成整数（例如 milli-TPS）并在文档里写清楚。
- Gauge 只有 `Add(int64)`，没有 CAS；并发请求各自加/减自己的 1，最终值由 Envoy 线程本地聚合，不能把它当强一致队列长度。
- 新 histogram 会让 series 数量按“维度组合 × bucket 数”增长；model 维度必须先做基数控制，长尾归并到 `other`。

#### 3.7.4 验证计划

#4446 的验收标准可以直接作为实现后的测试矩阵：

- 现有 counter 名称和值在相同请求/响应序列下不变。
- 流式响应：一条 TTFT histogram 观测 + 一条总时长 histogram 观测。
- 非流式响应：一条总时长 histogram 观测，零条 TTFT 观测。
- 每个合格请求 Gauge `+1` 一次，stream 完成 `-1` 一次；错误、local reply、abort 不遗留、不多减。
- 被 path 规则跳过的请求不产生 Gauge 增减和 histogram 观测。
- 并发请求下 Gauge 最终回到 0；metric handle 按名称缓存，不重复定义。
- 新指标仍只使用 route/cluster/model/consumer 维度，不引入 session ID 或用户自定义值。

#### 3.7.5 与 #4553 的关系

#4446 是“先加 latency histogram + in-flight gauge”的聚焦增量；更大的 [#4553](https://github.com/higress-group/higress/issues/4553) 提案要统一 GenAI telemetry 与 cost/budget 语义，定义共享的 model / route / consumer / token / cache / retry / cost 上下文，并要求 `ai-statistics` 输出 Counter + Histogram + Gauge。两个提案都还是 open Proposal；#4446 的指标设计应作为 #4553 共享 contract 的一个子集，避免后面重复改名。

#### 3.7.6 在 #4446 之上继续细化

如果目标是“把监控粒度细化”，可以在 #4446 之后追加：

| 类型 | 指标 | 说明 |
|---|---|---|
| Histogram | `llm_tps` | 输出 token / 生成时长；小数放大成整数 |
| Histogram | `llm_input_tokens` / `llm_output_tokens` | token 分布；优先 usage，缺失才 tokenizer |
| Histogram | `llm_request_bytes` / `llm_response_bytes` | 带宽分布；也可继续用 access log |
| Counter | `llm_errors_total{model,status,error_code}` | 错误码分布；错误码要映射成有限枚举 |
| Gauge | `llm_in_flight_requests{model,route,consumer}` | 网关侧并发；模型侧排队仍取 vLLM `num_requests_waiting` |

这些扩展要单独走 Design/TASK，不建议和 #4446 的“最小可用”范围混在一个 PR 里。

### 3.8 配置骨架

下面只给 `ExternalProcessor` 的核心字段，实际通过 `EnvoyFilter` 插入到 HTTP filter chain（`INSERT_BEFORE` `envoy.filters.http.router`）。cluster 必须是 HTTP/2，并且要避免 ext_proc 的 gRPC 流量再次经过同一个 ext_proc filter（否则会递归）。

```yaml
typed_config:
  "@type": type.googleapis.com/envoy.extensions.filters.http.ext_proc.v3.ExternalProcessor
  grpc_service:
    envoy_grpc:
      cluster_name: ext-proc-observability
    timeout: 1s
  failure_mode_allow: true
  observability_mode: true
  processing_mode:
    request_header_mode: SEND
    response_header_mode: SEND
    request_body_mode: STREAMED
    response_body_mode: STREAMED
    request_trailer_mode: SKIP
    response_trailer_mode: SKIP
  deferred_close_timeout: 5s
  stat_prefix: ext_proc_observability
```

配套 cluster 的关键点：

```yaml
name: ext-proc-observability
type: STRICT_DNS
connect_timeout: 1s
http2_protocol_options: {}
load_assignment:
  cluster_name: ext-proc-observability
  endpoints:
  - lb_endpoints:
    - endpoint:
        address:
          socket_address:
            address: ext-proc.default.svc.cluster.local
            port_value: 9000
```

如果只观察 header，把 `request_body_mode` / `response_body_mode` 设为 `NONE`，开销会小一个量级。只有确实需要 Body 时才用 `STREAMED`。

### 3.9 运维注意

- **采样与路由范围：** ext_proc 没有内置的 `filter_enabled` 采样字段；用 `ExtProcPerRoute.disabled` 把不需要的路由排除，或在处理器侧按 trace/header 采样。不要全站全量开 Body。
- **流控：** observability 模式没有背压，处理器必须自己快速消费或丢弃；处理器慢会堆积 gRPC stream 和内存。给处理器设置并发/队列上限。
- **压缩：** ext_proc 看到的是当前 Body 字节；如果上游是 gzip，需要先在 filter chain 里解压才能看到明文。解压会改变 Body 语义和 `Content-Encoding`，要单独验证。
- **健康检查/管理端口：** 排除健康检查、metrics、admin 路由，避免无意义流量。
- **失败语义：** 只读场景建议 `failure_mode_allow: true`；即使处理器挂了，业务也不应失败。需要验证处理器不可用时 P99 和错误率不变。
- **gRPC 服务自身：** 不要让它经过同一个 ext_proc filter；用独立 listener/port 或路由排除。

### 3.10 方案对比

| 方案 | 能看到 Body | 能改写 | 能阻塞/拒绝 | 额外网络 hop | 适用 |
|---|---|---|---|---|---|
| ext_proc `observability_mode` | 是（STREAMED） | 否 | 否 | 是（gRPC） | 只读审计、旁路分析 |
| ext_proc 普通模式 | 是（BUFFERED/STREAMED） | 是 | 是 | 是（gRPC） | 外部策略、Body 改写 |
| ai-statistics（内置 WASM） | 是（请求体 + 流式响应） | 否 | 否 | 否 | 标准 LLM SLA、token/TTFT/总时长/失败计数 |
| WASM 插件 | 是（受 buffer limit） | 是 | 是 | 否 | 小 Body、低延迟、协议适配 |
| golang-filter | 是（受 buffer limit） | 是 | 是 | 否 | in-process 复杂逻辑、大 Body |
| access log / OTel | 通常只有 header/status | 否 | 否 | 否 | 指标、追踪、审计元数据 |

`ai-statistics` 为了提取请求 model，会缓冲请求体，默认上限是 100 MiB；对多模态/超大 prompt 仍要控制。生产高并发建议 `use_default_response_attributes: true`，避免缓冲流式响应体。

---

## 4. 需要修改请求/响应 Body 的插件：最佳实践

### 4.1 先选型，再写代码

| 场景 | 推荐路线 | 理由 | 主要约束 |
|---|---|---|---|
| 小 Body（约 < 1 MiB）、JSON 字段变换、AI 协议适配、低延迟 | WASM 插件 | 在 Envoy worker 内执行，无网络 hop；生态和 CRD 成熟 | 线性内存不归还；必须设 Body 上限；避免全量复制 |
| 大 Body（多 MiB～百 MiB）、上传/下载、SSE 流式 | ext_proc（STREAMED）或 golang-filter | 避免把大 Body 放进 WASM 线性内存；流式处理 | ext_proc 有 gRPC hop 和超时/失败语义；golang-filter 要维护 `.so` |
| 需要完整 Body 做一次性改写 | ext_proc `BUFFERED` | 处理器拿到完整 Body，返回替换 Body | 内存放大；必须设 buffer limit；Content-Length 由 Envoy/处理器正确处理 |
| 只读审计/采样 | ext_proc `observability_mode` | 不阻塞、不改写、失败不影响业务 | 只能观察；无流控；有 gRPC 开销 |
| 仅 header 变换 | WASM 或原生 filter | 不需要 Body buffer | 不要误开 Body 读取 |

**一个常见误区：** 为了“统一处理”把 WASM 和 ext_proc 同时挂在一个路由上，两个都读 Body。这样会产生多次 buffer/copy，延迟和内存都会叠加。一个路由只保留一个 Body 处理主力。

### 4.2 WASM 插件路线

#### 4.2.1 必须设置 Body 硬上限

`ai-proxy` 的默认值是 100 MiB：

```go
defaultMaxBodyBytes uint32 = 100 * 1024 * 1024
```

这对于 1 GiB 的 VM 来说过高：一次请求里只要发生“原 Body + string 转换 + JSON 重建 + 响应副本”，就可能接近上限。建议按业务设置 1～16 MiB，文件上传/大模型长上下文走 ext_proc 或流式路径。

参考 `ai-proxy` 的防护方式：

```go
if hasRequestBody && hasRequestBodyHandler && requestContentLengthExceedsLimit(maxBodyBytes) {
    _ = proxywasm.SendHttpResponseWithDetail(
        http.StatusRequestEntityTooLarge,
        "request_payload_too_large",
        nil,
        []byte("request payload too large"),
        -1,
    )
    return types.ActionPause
}

ctx.SetRequestBodyBufferLimit(maxBodyBytes)
ctx.SetResponseBodyBufferLimit(maxBodyBytes)
```

注意 `Content-Length` 检查只能覆盖带长度的请求；chunked 请求没有 `Content-Length`，最终要靠 `SetRequestBodyBufferLimit` 兜底。两者都要有。

#### 4.2.2 避免 O(n²) 的全量重建

`ai-proxy` 的 `ReplaceByCustomSettings` 是典型风险：

```go
strBody := string(body)
for _, setting := range settings {
    strBody, err = sjson.SetRaw(strBody, setting.name, setting.value)
}
return []byte(strBody), err
```

每次 `sjson.SetRaw` 都可能复制整个 Body；settings 多、Body 大时是 O(settings × body)。#5364 的 OOM 栈里就出现了 `slicebytetostring` → `ReplaceByCustomSettings`。

更稳的做法：

- 只解析一次，改 typed struct / map，最后 `json.Marshal` 一次；
- 或者用 `sjson.SetBytes` 做单次修改，避免 string 和 []byte 来回转换；
- 必须多次修改时，先在 `[]byte` 上操作，最后统一写回；
- 对超大 Body 直接拒绝，不要“先读进来再想办法”。

#### 4.2.3 流式 Body 不要全量 Buffer

如果插件只需要逐块处理（SSE、日志脱敏、分块转换），用 streaming 回调，不要 `BufferResponseBody()`：

```go
wrapper.SetCtx(
    "my-plugin",
    wrapper.ParseConfigBy(parseConfig),
    wrapper.ProcessStreamingRequestBody(onStreamingRequest),
    wrapper.ProcessStreamingResponseBody(onStreamingResponse),
)
```

只有确实需要完整 Body 时才用 `ProcessRequestBody` / `ProcessResponseBody` + `BufferRequestBody()` / `BufferResponseBody()`。

#### 4.2.4 不要在热路径打印 Body

当前 `ai-proxy` 的部分 provider 仍有：

```go
log.Debugf("[Claude->OpenAI] Original Claude request body: %s", string(body))
```

即使日志级别关闭，`string(body)` 也可能已经发生；上游 #4657 仍在跟踪 `LogDebugf` 在 debug 关闭时格式化参数的问题。生产环境应：

- 默认关闭 Body 日志；
- 需要排障时按请求头/采样开关开启；
- 日志只打印长度、hash、截断后的前 N 字节；
- 不要把含 token/PII 的 Body 写进日志。

#### 4.2.5 控制 VM 数量和重建阈值

```go
wrapper.WithRebuildMaxMemBytes[Config](200 * 1024 * 1024)
```

这个阈值的作用是：在请求头阶段读取 `plugin_vm_memory`，超过阈值就设置 `wasm_need_rebuild`，由 Envoy 在合适时机重建。它**不是单次请求的硬限制**，也不能阻止 Body 阶段的一次大分配。正确组合是：

1. Body 硬上限（第一道闸）；
2. 避免 O(n²) 复制（降低峰值）；
3. 200 MiB 重建阈值（兜底）；
4. 控制 CR 数量和 `concurrency`（控制 VM 总数）；
5. 监控 `active/created/memory_size`（发现异常）。

#### 4.2.6 失败策略

- 非关键转换：`failStrategy: FAIL_OPEN`，并告警 `crash_total`、`wasm_fail_stream`；
- 安全关键：`FAIL_CLOSED`，但要接受处理器故障时业务失败；
- 运行时 trap 后，不要假设 `FAIL_OPEN` 会自动恢复 VM；#5364 的现象是 OOM 后持续 503，直到 Pod 替换。需要恢复机制/重建触发/滚动重启预案。

### 4.3 ext_proc 路线

#### 4.3.1 Body 模式选择

| 模式 | 行为 | 适用 | 风险 |
|---|---|---|---|
| `NONE` | 不发送 Body | 只改 header | 看不到 Body |
| `STREAMED` | 分块发送，处理器逐块返回 | 大 Body、SSE、上传/下载 | Content-Length 会被移除；处理器要处理分块边界 |
| `BUFFERED` | 完整 Body 一次发送 | 一次性 JSON 改写 | 内存放大；超过 buffer limit 会报错 |
| `BUFFERED_PARTIAL` | 最多发送到 buffer limit | 只想看前 N 字节 | 截断，不能做完整改写 |

`BUFFERED` + `SEND` header 模式下，处理器必须把 `Content-Length` 改成与改写后 Body 一致；否则 Envoy 会拒绝 mutation 并返回错误。`STREAMED`/`BUFFERED_PARTIAL` 以及 `BUFFERED` + `SKIP` header 模式下，Envoy 会移除 `Content-Length`，由 chunked 传输承担。

#### 4.3.2 关键配置

```yaml
observability_mode: false
failure_mode_allow: false        # 安全关键用 false；普通转换可 true
processing_mode:
  request_header_mode: SEND
  response_header_mode: SEND
  request_body_mode: BUFFERED    # 大 Body/SSE 改 STREAMED
  response_body_mode: BUFFERED
allow_mode_override: false       # 只有处理器确实要切换模式时才 true
message_timeout: 200ms           # 默认 200ms；按处理器 P99 调整
max_message_timeout: 1s          # 限制处理器 override 的上限
```

建议同时配置：

- `mutation_rules`：只允许处理器改白名单 header，防止意外改写 `:authority`、`host` 等；
- `forward_rules`：只把必要 header 发给处理器，减少数据面和隐私暴露；
- `stat_prefix`：区分多个 ext_proc filter；
- `filter_metadata`：需要把处理器结果写入 filter state 时使用。

#### 4.3.3 失败语义

- **安全/合规关键路径：** `failure_mode_allow: false`。处理器不可用时应拒绝请求，而不是放行。
- **非关键转换：** `failure_mode_allow: true`，并监控 ext_proc 的错误率和超时；不要让它成为新的故障点。
- **超时：** `message_timeout` 默认 200 ms，对跨网络/跨集群的处理器可能太短；按 P99 设置，但不要无限大。
- **重试：** ext_proc 自身没有“自动重试业务请求”的语义；处理器要幂等，失败由上层策略决定。

#### 4.3.4 处理器设计

- 无状态、幂等；不要依赖本地缓存做跨请求决策；
- 流式 gRPC，逐块处理，不要在处理 STREAMED 时把全部 Body 拼回一个 string；
- 有界队列/并发；处理器慢时尽快关闭 stream 或丢弃（observability 模式）；
- 记录 `x-request-id`、trace id，便于和网关日志对齐；
- 对 `Content-Encoding`、chunked、空 Body、超长 header 做显式测试。

### 4.4 golang-filter 路线

`plugins/golang-filter` 是 Envoy 的原生 Go HTTP filter，编译成 `.so`，不需要 WASM VM。它支持请求/响应 Body 修改：

```go
func (f *filter) DecodeData(buffer api.BufferInstance, endStream bool) api.StatusType {
    if !endStream {
        return api.StopAndBuffer
    }
    body := buffer.Bytes()
    // transform body
    if err := buffer.Set(newBody); err != nil {
        return api.Continue
    }
    return api.Continue
}
```

适用场景：

- 复杂 Go 逻辑、需要复用现有 Go 库；
- Body 较大，不希望进入 WASM 线性内存；
- 能接受自己构建/发布 `golang-filter.so`，并与网关镜像版本对齐。

代价：

- 需要维护 `.so` 构建和镜像发布；Higress 2.1.0+ 才支持；
- 代码在 Envoy worker 内执行，CPU 重逻辑会阻塞 worker；
- Go GC/内存仍然受进程级限制，不会自动隔离；
- 通过 EnvoyFilter 配置，不是 WasmPlugin CRD，运维模型不同。

### 4.5 反模式清单

- 对 SSE/大文件上传使用 `BUFFERED` 或 WASM 全量 Buffer；
- 在 1 GiB VM 上保留 100 MiB 默认 Body 上限；
- 用 `string(body)` + 循环 `sjson.SetRaw` 做多次修改；
- 在生产默认级别打印完整请求/响应 Body；
- 把一个插件拆成大量 WasmPlugin CR（每 CR 一套 VM）；
- 依赖“重建”来回收 RSS，而不设置 Body 上限；
- 只读需求用普通 ext_proc 同步阻塞，增加故障面；
- 只读需求用 `observability_mode` 做鉴权/拦截（它根本不看处理器返回）；
- 在同一个路由上叠加多个 Body buffer filter；
- 忽略 ext_proc 处理器慢/挂掉时的超时和背压。

---

## 5. 验收清单

### 5.1 版本与能力

- [ ] `envoy --version` 确认网关实际 Envoy 版本（2.2.3 应为 1.36 基线）。
- [ ] `config_dump` 确认 ext_proc filter 已插入，cluster 为 HTTP/2。
- [ ] `config_dump` 检查 ECDS `vm_config` 是否设置 `vm_id`；未设置时按“每 CR 独立 VM”做容量规划。
- [ ] 确认 ext_proc 的 gRPC 服务不会再次经过同一个 ext_proc filter。

### 5.2 WASM 内存

- [ ] 每个 Body 插件都有 `maxBodyBytes`，并测试 413 路径。
- [ ] 测试 chunked 请求（无 `Content-Length`）仍会被 buffer limit 拦住。
- [ ] 测试超大 JSON、SSE、长连接、并发请求下的 `memory_size` 和 RSS。
- [ ] 连续运行 1～24 小时，观察 `active`、`created`、`rebuild_*`、`crash_total`。
- [ ] 触发一次主动重建，确认空闲后 RSS 是否回落；不回落时记录为 allocator/THP 行为，不要误判为插件泄漏。
- [ ] 确认 `FAIL_OPEN` 下运行时 trap 的后续请求行为，并准备 Pod 重启/重建预案。

### 5.3 ext_proc

- [ ] 只读场景设置 `observability_mode: true`，Body 模式为 `STREAMED` 或 `NONE`。
- [ ] 处理器挂掉/变慢时，业务 P99 和错误率不变（只读模式）。
- [ ] 处理器返回响应时被忽略，不会意外改写流量。
- [ ] `deferred_close_timeout` 和处理器并发上限经过压测。
- [ ] 普通 ext_proc 的 `failure_mode_allow`、`message_timeout`、`mutation_rules` 按业务风险配置。
- [ ] BUFFERED 模式下验证 `Content-Length` 与改写后 Body 一致；STREAMED 模式下验证 chunked 边界。

### 5.4 Body 改写

- [ ] 小 Body 走 WASM，大 Body/SSE 走 ext_proc 或 golang-filter。
- [ ] 一个路由只有一个 Body 处理主力，没有多层 buffer 叠加。
- [ ] 处理器/插件对空 Body、压缩 Body、chunked、超长 header 都有测试。
- [ ] 失败路径（处理器超时、gRPC 断开、VM trap）有明确降级策略。

### 5.5 LLM SLA 观测

- [ ] 明确 model 口径：客户端请求 model、ai-proxy 路由后的上游 model、响应 usage 里的 model，三者对不上时以哪个为准。
- [ ] `ai-statistics` 的 `ai_model`、input/output token、`llm_first_token_duration`、`llm_service_duration`、`llm_failure_count` 已接入 Prometheus/日志。
- [ ] TTFT 跳过 role-only/usage-only/空 delta chunk；TPS 的分母口径已写入看板说明。
- [ ] token 来源有 `usage` / `tokenizer` 标记；没有 usage 的供应商有明确估算策略。
- [ ] 流式 200 后报错能通过 SSE error 事件计入错误率，而不是只看 HTTP 状态码。
- [ ] 输入/输出 token、TTFT、TPS 的分布有直方图或明细日志；只有 counter 时明确只能看均值/速率。
- [ ] 若按 #4446 实现：流式请求各产生一条 TTFT/总时长 histogram 观测；非流式只产生总时长观测；in-flight Gauge 在正常/错误/local reply/abort 路径都只减一次。
- [ ] histogram bucket 已在 Envoy `stats_config.histogram_bucket_settings` 配置，且指标名/单位（毫秒或秒）没有歧义。
- [ ] 新 histogram/gauge 与现有 counter 不重名；同一指标名没有被定义成两种 metric 类型。
- [ ] 新 histogram 的 series 数量（维度组合 × bucket 数）经过基数评估，model 长尾已归并。
- [ ] 排队数区分“网关 in-flight”和“模型服务 waiting queue”；后者来自 vLLM/TGI 指标。
- [ ] ext_proc 只读采集有采样、并发上限和 stream 状态 TTL；处理器异常不会反向影响业务。
- [ ] model 标签做了基数控制，没有把 prompt/request id/user id 放进指标标签。

---

## 6. 参考资料

### 上游 issue / PR

- Higress #3920：Envoy RSS 增长与 WASM VM 回收
  https://github.com/higress-group/higress/issues/3920
- Higress #4032：2.2.3 active/created VM 数量与预期不符
  https://github.com/higress-group/higress/issues/4032
- Higress #4446：ai-statistics 原生 TTFT/服务时长 Histogram 与 in-flight Gauge（open Proposal）
  https://github.com/higress-group/higress/issues/4446
- Higress #4553：统一 GenAI telemetry 与 cost/budget 语义（open Proposal）
  https://github.com/higress-group/higress/issues/4553
- Higress #5344：按模块摘要设置 `vm_id`，让多个 WasmPlugin CR 共享 VM
  https://github.com/higress-group/higress/issues/5344
- Higress #3917：MCP 大响应导致 Envoy anonymous RSS 增长
  https://github.com/higress-group/higress/issues/3917
- Higress #5364：ai-proxy WASM OOM 与 `wasm_fail_stream`
  https://github.com/higress-group/higress/issues/5364
- Higress #4157：ai-data-masking OOM
  https://github.com/higress-group/higress/issues/4157
- Higress #5377 / #5378 / #5379：主动重建后 shared queue 通知错代
  https://github.com/higress-group/higress/issues/5377
  https://github.com/higress-group/higress/issues/5378
  https://github.com/higress-group/higress/issues/5379
- Higress #598：Go 插件内存安全 e2e
  https://github.com/higress-group/higress/issues/598
- Higress #4657：`LogDebugf` 在 debug 关闭时仍格式化参数
  https://github.com/higress-group/higress/issues/4657
- Higress PR #3922：MCP filter 超过 200 MiB 重建
  https://github.com/higress-group/higress/pull/3922
- Higress PR #3923：移除按请求数重建
  https://github.com/higress-group/higress/pull/3923
- Higress PR #3987 / #4017：2.2.3 的 Envoy submodule 更新
  https://github.com/higress-group/higress/pull/3987
  https://github.com/higress-group/higress/pull/4017
- higress-group/envoy #23：按活跃代决定主动重建
  https://github.com/higress-group/envoy/pull/23
- higress-group/envoy #24：空闲 VM 主动回收
  https://github.com/higress-group/envoy/pull/24

### Envoy API

- `ext_proc.proto`（v1.36.0）：`observability_mode`、`deferred_close_timeout`、`failure_mode_allow`
  https://github.com/envoyproxy/envoy/blob/v1.36.0/api/envoy/extensions/filters/http/ext_proc/v3/ext_proc.proto
- `processing_mode.proto`（v1.36.0）：`STREAMED` / `BUFFERED` / `BUFFERED_PARTIAL` 与 Content-Length 语义
  https://github.com/envoyproxy/envoy/blob/v1.36.0/api/envoy/extensions/filters/http/ext_proc/v3/processing_mode.proto

### Higress 代码

- `pkg/ingress/config/ingress_config.go`：WasmPlugin 转换与事件处理
- `pkg/ingress/kube/gateway/istio/conversion.go`：InferencePool 的 `enableExtProc`
- `plugins/wasm-go/extensions/ai-proxy/main.go`：100 MiB Body 上限、buffer limit、重建阈值
- `plugins/wasm-go/extensions/ai-proxy/provider/custom_setting.go`：`ReplaceByCustomSettings` 的多次 `sjson.SetRaw`
- `plugins/wasm-go/extensions/ai-statistics/README.md`：model/token/TTFT/总时长/失败计数指标与 `ai_log` 字段
- `plugins/wasm-go/extensions/ai-statistics/main.go`：counter 指标、`llm_failure_count`、首 token 计时
- `plugins/wasm-go/extensions/ai-statistics/sse_framer.go`：跨 chunk 的 SSE 事件重组
- `plugins/wasm-go/extensions/ai-load-balancer/endpoint_metrics/backend/vllm/metrics.go`：vLLM `num_requests_waiting/running` 解析
- `plugins/wasm-go/extensions/transformer/main.go`：Body 转换插件，自身未设置 Body buffer 上限
- `plugins/golang-filter/README.md`：golang-filter 支持 Body 修改，2.1.0+
- `hgctl/cmd/hgctl/config/testdata/config/output/out.bootstrap.yaml`：ext_proc 扩展清单

---

## 7. 未核实项

- 2.2.3 在具体业务 Body 大小/并发下的峰值内存，需要在目标集群压测。
- #4032 的 32 vs 24 的精确解释，上游没有给出结论；本文只把它当作容量规划案例。
- #5377 在 2.2.3 上的复现情况；上游是在 2.2.5/main 上确认的，2.2.3 使用同一 host 代码路径，但未在本环境实测。
- #4446 / #4553 的审批与实现状态截至 2026-12-12：两者都是 open Proposal，没有关联 Design/TASK/PR；本文只整理提案内容，没有修改 `ai-statistics` 代码。
- Envoy histogram 的实际 bucket 导出效果取决于目标网关的 `stats_config.histogram_bucket_settings` 和 stats sink；本文未在目标集群验证 P50/P95/P99 的精度。
- ext_proc observability 模式在 Higress 默认 Helm 安装中的实际启用路径，需要用目标版本的 `config_dump` 验证；本文只确认了 Envoy 构建和 EnvoyFilter 能力。
