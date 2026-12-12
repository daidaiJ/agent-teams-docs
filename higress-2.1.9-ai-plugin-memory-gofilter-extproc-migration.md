# Higress v2.1.9 AI 网关插件内存问题、golang-filter 与 ext_proc 迁移决策

> 文档版本: v1.0
> 日期: 2026-12-12
> 状态: 源码核对 + 上游 issue/竞品调研
> 适用范围: Higress v2.1.9（Istio 1.19 / Envoy 1.27）、WasmPlugin、golang-filter、ext_proc
> 关联文档: [Higress 2.2.3：WASM 内存遗留问题、只读 ext_proc 与 Body 改写插件实践](./higress-2.2.3-wasm-memory-extproc-body-practices.md)
> 说明: 未在真实生产集群压测的结论会标注“需实测”；issue 状态为 2026-12-12 调研快照，后续可能变化。

---

## 0. 结论

- **`ai-proxy` 和 `ai-statistics` 不是编译进 Envoy 的“内核插件”，而是普通的 `WasmPlugin` CR。** v2.1.9 里“基本没法去掉/关闭”的感受，主要来自 Higress Console 的自动创建逻辑、AI 路由对 `ai-proxy` 的功能依赖，以及对 `ai-statistics` 的可观测性依赖，不是运行时硬编码。
- **`ai-proxy` 在 Console 2.1.9 中是 global、`internal=true` 的 WasmPlugin 实例**，保存 AI Provider 时自动创建。它承担 Provider 配置、鉴权、路径改写、协议转换和流式格式转换，删掉后 AI 路由会失去核心能力。
- **`ai-statistics` 是每个 AI Route 自动创建的 route-scoped 实例**，Console 2.1.9 默认写入三条属性：`question`（请求体）、`answer`（`response_streaming_body`，`append`）、`answer`（`response_body`）。其中流式 `answer` 会让插件把整段 SSE 回答累积在 Wasm 内存里，并在拼接时产生 O(n²) 复制，是 v2.1.9 最危险的一处默认配置。
- **v2.1.9 的内存问题 = Wasm 运行时放大 + 插件实现热点 + 按路由创建 CR 的乘法效应。** Wasm 运行时部分包括“每个 CR × 每个 worker 一个 V8 VM”“线性内存只增不减”“1000 请求才重建”；插件部分包括 100 MB Body 缓冲、全量 Body 转字符串和 Debug 日志、SSE 全量累积、`strValue +=` 的 O(n²) 拼接；按路由创建 `ai-statistics` 则把 VM 数量从“插件数”放大到“AI 路由数”。
- **golang-filter `.so` 能消除 V8 VM 层面的放大，并支持原生 Go 流式处理，但它不是 `ai-proxy` 的 drop-in 替代。** 它共享 Envoy 进程、需要重建网关镜像、Envoy 指标只能在配置期定义，也没有 `WasmPlugin` 的 `matchRules` 和 CR 热更新。它适合“Wasm 沙箱做不到”的能力，例如真流式重试、自定义上游选择、MCP 长连接；不适合整包重写 `ai-proxy`。
- **`ai-statistics` 用 ext_proc 写，在“只读观测”这个定位上更友好。** 它把解析放到独立 Go 进程，避开 V8 线性内存和每 CR 一个 VM 的问题，能自然导出任意标签的 Prometheus/OTel 指标，也能增量解析 SSE。但 **v2.1.9 的 Envoy 1.27 没有 `observability_mode`（Envoy 1.30+ 才有）**，只能用阻塞式 ext_proc；SSE 每个 chunk 一次 gRPC 往返，延迟和吞吐代价明显。要享受“友好”，需要先升级到 2.2.3+（Envoy 1.36）。
- **“只有不适合迁移成 Go ext_proc 的才用 Wasm 或 go filter `.so`”这个方向大致对，但过于二分。** 更准确的规则是：只读、可接受一次网络跳、需要外部系统或任意标签指标 → ext_proc；在请求关键路径、低延迟、需要 Envoy 路由/集群状态/热更新 → Wasm；Wasm 沙箱做不到（真流式重试、goroutine/net/http、自定义上游选择）→ golang-filter。**按功能拆，不要按插件整包迁移。**
- **v2.1.9 的最小止血**：删掉 `ai-statistics` 的流式 `answer` 属性（保留 token/耗时 metrics），必要时禁用不需要 Q&A 日志的路由级 `ai-statistics`；限制请求/响应体大小；修补 `ai-proxy` 的全量 Debug 日志和无条件字符串复制；升级到 2.1.10+ 获得 200 MB 重建阈值，最终升到 2.2.3+。

---

## 1. 版本与事实基线

### 1.1 v2.1.9 的运行时基线

| 项目 | 事实 | 证据 |
|---|---|---|
| Envoy 基线 | `higress-group/envoy` 的 `envoy-1.27` 分支 | v2.1.9 `.gitmodules` |
| Istio 基线 | Istio 1.19.5 | v2.1.9 `go.mod` 中 `istio.io/api v1.19.5-...` |
| ext_proc `observability_mode` | **不支持**，该字段在 Envoy 1.30 才出现 | Envoy v1.27 的 `ext_proc.proto` 中没有该字段；v1.36 有 |
| ext_proc 其他能力 | 支持 `STREAMED` / `BUFFERED` / `BUFFERED_PARTIAL` | Envoy v1.27 `processing_mode.proto` |
| `ai-proxy` 主动重建 | `WithRebuildAfterRequests(1000)` | v2.1.9 `ai-proxy/main.go:104` |
| `ai-statistics` 主动重建 | `WithRebuildAfterRequests(1000)` | v2.1.9 `ai-statistics/main.go:31` |
| 2.1.10 / 2.1.11 的新增 | 增加 `WithRebuildMaxMemBytes(200*1024*1024)` | 对应 tag 的 `main.go:105` / `main.go:32` |
| 2.2.3 的运行时改进 | Envoy 1.36、移除按请求数重建、MCP 超 200 MiB 重建、活跃流感知重建、空闲 VM 回收 | 见关联文档第 1、2 节 |

### 1.2 Console 2.1.9 的自动创建行为

| 插件 | 作用域 | `internal` | 触发时机 | 关键代码 |
|---|---|---|---|---|
| `ai-proxy` | GLOBAL | `true` | 新增/更新 AI Provider 时，若不存在则创建 | `LlmProviderServiceImpl.addOrUpdate()` |
| `ai-statistics` | ROUTE | `false` | 新增/更新 AI Route（含 fallback route）时，若该路由不存在则创建 | `AiRouteServiceImpl.writeAiRouteResources()` → `writeAiStatisticsResources()` |

> `ai-proxy` 的默认实例是 GLOBAL；`LlmProviderServiceImpl.delete()` 还会清理 SERVICE 级 `ai-proxy` 实例，说明某些场景可能创建服务级实例。实际 VM 数量以 `kubectl get wasmplugin -A` 为准，不要只按“一个全局插件”估算。

`writeAiStatisticsResources()` 的默认配置（Console 2.1.9）：

```java
Map<String, Object> questionAttribute = AiStatisticsConfig.buildAttribute(
    "question", ValueSource.REQUEST_BODY, "messages.@reverse.0.content", null, true, null);
Map<String, Object> streamingAnswerAttribute = AiStatisticsConfig.buildAttribute(
    "answer", ValueSource.RESPONSE_STREAMING_BODY, "choices.0.delta.content", Rule.APPEND, true, null);
Map<String, Object> nonStreamingAnswerAttribute = AiStatisticsConfig.buildAttribute(
    "answer", ValueSource.RESPONSE_BODY, "choices.0.message.content", null, true, null);
```

这段默认配置同时意味着：

1. 每个 AI Route 都有自己的 `ai-statistics` WasmPlugin CR；
2. 每个 CR 都会让 Envoy 在每个 worker 上实例化一个 V8 VM；
3. 只要配置了 `response_streaming_body`，`shouldBufferStreamingBody` 就为 `true`，插件会累积整段 SSE 回答。

### 1.3 “关不掉”到底卡在哪

| 说法 | 实际情况 |
|---|---|
| “`ai-proxy` 是 Envoy 内置插件，删不掉” | 它是 WasmPlugin CR。技术上可以删除或改写，但 Console 把它设为 `internal=true`，普通插件页面看不到；删除后 AI 路由失去 Provider 配置和协议转换能力 |
| “`ai-statistics` 是强依赖，不能关” | 它是 route-scoped WasmPlugin，可以禁用；关掉不影响转发，只影响 Q&A 日志、token/耗时指标和链路追踪。Console 新建路由时会自动补建；已存在但被禁用的实例不会被重新启用 |
| “AI 网关场景必须同时开两个插件” | 流量转发只需要 `ai-proxy`（以及 `model-router`/`model-mapper` 等按需插件）；`ai-statistics` 是可观测性插件，不是转发依赖 |
| “删掉 `ai-proxy` 也能自己写路由” | 可以，但你要自己实现 Provider 鉴权、路径改写、OpenAI/Claude/Gemini/Bedrock 等协议转换和流式格式转换，工作量接近一个独立 AI 网关 |

**结论：** 先把“产品耦合”与“运行时依赖”分开。`ai-statistics` 可以瘦身或关闭；`ai-proxy` 不能简单删除，除非用外部 AI 网关或自研 ext_proc 服务替代它的全部功能。

---

## 2. 内存从哪里来

### 2.1 Wasm 运行时放大

1. **每个 WasmPlugin CR 在每个 worker 上各有一个 VM。** Higress 生成的 `vm_config` 没有设置 `vm_id`，同一个模块被多个 CR 引用时不会共享 VM。社区实测 #5344：19 个 WasmPlugin CR，`wasm.envoy.wasm.runtime.v8.active=84`，约等于“每 CR × 每 worker 一个 VM”。
2. **V8 线性内存只增不减。** Go GC 能把对象回收进 VM 内部堆，但 VM 不会把线性内存还给 OS；只有 VM 被重建或销毁，内存才真正释放。维护者在 #3920、#3917 都明确说明过这一点。
3. **主动重建受“当前代是否还有活跃流”约束。** 长连接、SSE、慢上传会让 Envoy 跳过重建；旧代要等引用它的流结束后才能销毁。日志对应 `wasm vm proactive rebuild skipped: current generation has N active streams`。
4. **v2.1.9 只按请求数重建（1000 次），没有内存阈值。** 2.1.10/2.1.11 增加 200 MB 阈值，但阈值在请求头阶段检查；单次大 Body 或持续 SSE 仍可能在两次检查之间把 VM 打到 OOM（#5364）。
5. **重建不等于 RSS 一定下降。** V8/分配器/THP 可能保留已释放的页；#3917 的实测是重建已触发但 Envoy RSS 没回落。判断是否泄漏要看“重建完成且网关空闲后的 RSS”，不能只看 `rebuild_total`。

**乘法效应：** 如果只有 `ai-proxy` 一个全局 CR，VM 数量是“worker 数 × 1”；Console 给 50 个 AI Route 各建一个 `ai-statistics`，VM 数量就变成“worker 数 × 50”。这通常比单个插件的分配热点更致命，因为每个 VM 都有 V8 基线开销和只增不减的线性内存。

### 2.2 `ai-statistics` 的实现热点

| 代码位置（v2.1.9） | 行为 | 内存影响 |
|---|---|---|
| `main.go:36` | `defaultMaxBodyBytes = 100 * 1024 * 1024` | 单请求 Body 上限 100 MB |
| `main.go:307` | `ctx.SetRequestBodyBufferLimit(defaultMaxBodyBytes)` | 大 prompt 会把整个请求体读进 Wasm 内存，最坏 100 MB/并发请求 |
| `main.go:379` | 非 `text/event-stream` 响应调用 `ctx.BufferResponseBody()` | 非流式响应整体缓冲；没有显式设置响应体上限 |
| `main.go:395-402` | `streamingBodyBuffer = append(streamingBodyBuffer, data...)` | 只要配置了 `response_streaming_body` 属性，就累积整段 SSE 回答；线性内存高水位随回答长度增长 |
| `main.go:633` | `strValue += jsonObj.String()` | `RuleAppend` 下逐 chunk 字符串拼接，复杂度 O(n²)，长回答会产生大量临时对象 |
| Console 默认属性 | `answer` 来自 `response_streaming_body`，`rule=append` | 上述累积和 O(n²) 拼接在**每个 AI Route** 上默认开启 |

这里的关键不是“插件一定会泄漏”，而是“只要回答足够长或并发足够多，线性内存高水位就会被打上去，而且不会自动下降”。

### 2.3 `ai-proxy` 的实现热点

| 代码位置（v2.1.9） | 行为 | 内存影响 |
|---|---|---|
| `main.go:262` | `ctx.SetRequestBodyBufferLimit(defaultMaxBodyBytes)` | 请求体整体缓冲，最坏 100 MB |
| `main.go:574` | 非 SSE 响应 `ctx.SetResponseBodyBufferLimit(defaultMaxBodyBytes)` | 响应体整体缓冲，最坏 100 MB |
| `provider/custom_setting.go:124-137` | `strBody := string(body)`，循环后 `return []byte(strBody)` | 即使没有任何 custom setting，也会做一次完整 `[]byte → string → []byte` 复制 |
| `main.go:295` | `log.Debugf("[onHttpRequestBody] newBody=%s", newBody)` | 每个请求把完整请求体转成字符串并格式化，即使 Debug 日志未输出 |
| `main.go:383` | `log.Debugf("[onStreamingResponseBody] ... chunk: %s", string(chunk))` | 每个 SSE chunk 都转字符串并格式化 |
| `provider/request_helper.go:40,49,77` | `log.Debugf("request body: %s", string(body))` / `response body` | 全量 Body 复制 + 格式化 |
| `provider/vertex.go:191` | `log.Infof("[vertexProvider] receive chunk body: %s", string(chunk))` | Info 级别，默认会输出；每个 streaming chunk 一次 |
| `provider/triton.go:178` | 同上 | 同上 |
| `provider/claude_to_openai.go` | 全量 `json.Unmarshal` / `json.Marshal` | Claude 协议转换时，请求/响应体会被整体反序列化和重新序列化，峰值可达 Body 的 2～3 倍 |

`ReplaceByCustomSettings` 的问题很典型：函数签名接收 `[]byte`，内部先转 `string`，最后再转回 `[]byte`。Go 的 `[]byte → string` 和 `string → []byte` 都会复制；在 100 MB Body 上，这就是数百 MB 的瞬时分配。即便配置里一个 custom setting 都没有，这个复制仍然发生。

### 2.4 日志 SDK 的隐蔽分配

`wasm-go` 的 `DefaultLog.logFormat()` 会先做一次 `fmt.Sprintf` 加前缀，再调用 `proxywasm.LogDebugf()`；后者在 `hostcall.go` 里又做一次 `fmt.Sprintf`，然后才调用 host 的 `ProxyLog`。host 的日志级别检查发生在这两次格式化之后。

这意味着：

- 把 Envoy/插件的日志级别调到 `info`，**不会**避免 `log.Debugf` 的参数格式化和字符串复制；
- 上面这些全量 Body 的 `Debugf` 调用，在 Debug 关闭时仍然会产生大分配；
- 上游 #4657 记录的就是这个问题。

因此，“把日志级别调高”只能减少输出量，不能消除分配。要真正降低内存，需要改代码：在调用 `Debugf` 前判断级别，或者直接删除全量 Body 日志。

### 2.5 2.1.10/2.1.11 与 2.2.3 的改进边界

| 版本 | 改进 | 仍存在的问题 |
|---|---|---|
| 2.1.9 | — | 只有 1000 请求重建；无内存阈值；SSE 可长期阻止重建 |
| 2.1.10 / 2.1.11 | 增加 200 MB 内存阈值重建 | 阈值只在请求头阶段检查；单次大 Body/长 SSE 仍可 OOM；重建仍受活跃流约束 |
| 2.2.3 | Envoy 1.36；移除按请求数重建；MCP 超 200 MiB 重建；活跃流感知重建；空闲 VM 回收 | 每 CR 一个 VM、线性内存不归还 OS、单次大 Body 打爆 1 GiB、长连接阻止重建等问题仍在；插件实现的分配热点不会自动消失 |

**结论：** 升级能降低“重建抖动”和“空闲 VM 占用”，但不能替代插件侧的 Body 上限、避免全量复制、SSE 增量解析。把升级当成唯一解法，问题会在下一次长回答或大 Body 上复现。

---

## 3. 社区反馈的插件问题地图

> 下表是 2026-12-12 的调研快照。带 `*` 的状态未在当天逐条复核，引用前请以 issue 当前状态为准。关联文档已经详细分析过 #3920、#3917、#5364、#5377 等运行时问题，这里更关注“哪些插件有长期内存/分配问题”。

### 3.1 `ai-proxy`

| Issue | 现象 | 根因/结论 | 状态 | 对 v2.1.9 的意义 |
|---|---|---|---|---|
| [#5347](https://github.com/higress-group/higress/issues/5347) | OOM，堆栈落在全量 `sjson`/`stripClaudeInternalMessageFields` | 单次请求内对完整 Body 做多次字符串/JSON 重建 | open* | v2.1.9 的 Claude 转换路径同样存在全量反序列化 |
| [#5364](https://github.com/higress-group/higress/issues/5364) | 约 1 GiB OOM，大量 `wasm_fail_stream` 503；`FAIL_OPEN` 后仍持续失败 | 单次请求中的全量字符串/JSON 复制；200 MB 阈值只在请求头阶段检查 | open | 2.1.10+ 的阈值不能完全避免；需要 Body cap + 恢复策略 |
| [#4850](https://github.com/higress-group/higress/issues/4850) | 频繁配置更新后出现 VM 泄漏特征，静默 fail-open 404 | 配置更新触发 VM churn；旧代回收不及时 | open* | Console 频繁改 AI Route/Provider 时会放大 |
| [#5555](https://github.com/higress-group/higress/issues/5555) | Claude 转换的复杂度随消息数 × Body 大小增长 | 逐消息处理导致重复扫描/重建 | open* | 长对话 + 大 Body 的组合风险 |
| [#3920](https://github.com/higress-group/higress/issues/3920) | Envoy RSS 4.3 GB，`/memory` 约 754 MB；`active=198`、`created=504` | 按请求数重建造成 VM churn；长连接拖住旧代；线性内存不归还 OS | closed（机制级） | v2.1.9 的 1000 请求重建策略正是问题来源之一 |
| [#3931](https://github.com/higress-group/higress/issues/3931) | AI 网关周期性内存死亡 | 长回答/大 Body/VM 重建叠加 | open* | 需要按流量形态做容量与 Body 上限 |
| [#3068](https://github.com/higress-group/higress/issues/3068) | 2.1.3 起 Envoy RSS 持续增长 | 运行时 + 插件分配 | 历史反馈 | 说明问题跨版本存在，不是 2.1.9 独有 |

### 3.2 `ai-statistics`

| Issue | 现象 | 根因/结论 | 状态 | 对 v2.1.9 的意义 |
|---|---|---|---|---|
| [#3814](https://github.com/higress-group/higress/issues/3814) | v2.2.1 流式 LLM 响应导致 Wasm OOM（`1060929536 in use`），503 `wasm_fail_stream` | SSE 全量累积 + 线性内存高水位 | closed | 与 v2.1.9 的 `response_streaming_body` 累积是同一类问题 |
| [#3819](https://github.com/higress-group/higress/issues/3819) | v2.1.9 请求超过 100 MB 返回 413 | `defaultMaxBodyBytes` 硬上限 | open | 大 prompt 场景会直接失败；需要在上游拆分/截断 |
| [#2733](https://github.com/higress-group/higress/issues/2733) | 流式响应的分配和线性内存高水位 | 插件累积 + V8 不归还 | open* | 解释了“回答越长，RSS 越高” |
| [#5090](https://github.com/higress-group/higress/issues/5090) | `RuleAppend` 的 O(n²) 拼接提案 | `strValue +=` 逐 chunk 复制 | open | v2.1.9 `main.go:633` 即此实现 |
| [#5349](https://github.com/higress-group/higress/issues/5349) | SSE 缓存切换请求 | 流式统计/缓存边界 | open* | 说明社区仍在讨论流式处理方式 |
| [#4248](https://github.com/higress-group/higress/issues/4248) / [#4249](https://github.com/higress-group/higress/issues/4249) | SSE event framer | 流式分帧 | closed | 可作为增量解析的参考 |
| [#4146](https://github.com/higress-group/higress/issues/4146) | token 计数问题 | usage 解析 | closed | 统计准确性依赖 provider 的 usage 字段 |

### 3.3 其他 AI 插件

| 插件 | Issue | 现象 | 根因/结论 | 状态 |
|---|---|---|---|---|
| `ai-data-masking` | [#4157](https://github.com/higress-group/higress/issues/4157) | 开启后立即 OOM，即使没有请求流量；2 核 2 GB 主机上内存约 30 MB/s 增长 | 插件初始化/Body/正则处理的大分配 | open |
| `ai-prompt-decorator` | [#5351](https://github.com/higress-group/higress/issues/5351) | 逐消息 `sjson.SetRaw` 追加，复杂度 O(消息数 × 请求体)；1600 条消息/约 1.1 MB 时耗时 2.739 s、分配约 1.9 GB | 与 #5347 同类的全量重建 | open |
| MCP | [#3917](https://github.com/higress-group/higress/issues/3917) | `tools/call` 返回 10～50 MiB，Envoy anonymous RSS 持续上涨；空闲 10 分钟不回落 | 大 Body 全量缓冲 + Wasm 线性内存 | open |
| MCP | [#4507](https://github.com/higress-group/higress/issues/4507) | 2.2.3 `nacos-mcp-registry` 直接 POST initialize 触发 OOM/SIGABRT | 初始化路径的大分配/崩溃 | open |
| MCP | [#4237](https://github.com/higress-group/higress/issues/4237) | DB MCP POST 崩溃 Envoy | 插件异常导致进程级故障 | closed |
| `ai-cache` | [#5408](https://github.com/higress-group/higress/issues/5408) | 缓存答案以引号结尾时产生非法 JSON | 序列化/转义 | open* |
| `ai-cache` | [#5478](https://github.com/higress-group/higress/issues/5478) | SSE 最后一个包缺少分隔符，可能不写缓存 | 流式边界处理 | open* |
| `ai-cache` | [#5476](https://github.com/higress-group/higress/issues/5476) | Redis GET 同步派发失败可能挂起请求 | 同步调用/超时 | open* |
| `ai-cache` | [#5410](https://github.com/higress-group/higress/issues/5410) | JSON 转义设计问题 | 序列化 | open* |
| `ai-json-resp` | [#4976](https://github.com/higress-group/higress/issues/4976) | nil dereference | 空值处理 | open* |
| `ai-history` | [#5526](https://github.com/higress-group/higress/issues/5526) / [#5527](https://github.com/higress-group/higress/issues/5527) | 转义后的答案无法还原 | 转义/反序列化 | open* |
| `ai-history` | [#5468](https://github.com/higress-group/higress/issues/5468) | SSE 最后一个包可能未持久化 | 流式边界 | open* |
| `ai-load-balancer` | [#3407](https://github.com/higress-group/higress/issues/3407) | “not easy to use” | 配置/可用性 | open* |
| `ai-load-balancer` | [#5346](https://github.com/higress-group/higress/issues/5346) | 有界采样设计 | 负载均衡策略 | open* |
| `transformer` | [#587](https://github.com/higress-group/higress/issues/587) | Wasm 插件优化计划 | 请求/响应 Transformer | open* |
| `ai-token-ratelimit` | [#4067](https://github.com/higress-group/higress/issues/4067) | 配置后始终连不上 Redis | 配置/连接 | open* |
| `ai-token-ratelimit` | [#5271](https://github.com/higress-group/higress/issues/5271) | SSE 跨 chunk 的 usage 可能漏计 token | 流式 usage 解析 | closed |

### 3.4 运行时与架构层

| Issue | 现象 | 根因/结论 | 状态 |
|---|---|---|---|
| [#5058](https://github.com/higress-group/higress/issues/5058) | ExtProc CR 提案 | 描述 Wasm VM 重建风暴、重建期间插件静默跳过、503 `wasm_fail_stream`、进程级隔离需求 | closed |
| [#5053](https://github.com/higress-group/higress/issues/5053) | 请求经过两次 filter chain 导致 413 | 过滤器链/路由重复 | open* |
| [#4748](https://github.com/higress-group/higress/issues/4748) | RuntimeError 恢复/FAIL_RELOAD | trap 后 VM 不自动恢复 | open* |
| [#4064](https://github.com/higress-group/higress/issues/4064) | Wasm 插件 CPU 死循环 | 沙箱缺少抢占/超时 | open* |
| [#5344](https://github.com/higress-group/higress/issues/5344) | 4300 条 Ingress、19 个 WasmPlugin CR，RSS 7.4 GB；40 小时 `created=920` vs `active=84` | 未设置 `vm_id`，每 CR 独立 VM；路由变更风暴触发全量重建 | open |
| [#4032](https://github.com/higress-group/higress/issues/4032) | 预期 24 个 active VM，实际 32，created 40 | main thread、ECDS 重载代际、启动期重建 | open |
| [#5377](https://github.com/higress-group/higress/issues/5377) / [#5378](https://github.com/higress-group/higress/issues/5378) / [#5379](https://github.com/higress-group/higress/issues/5379) | 主动重建后旧代 shared queue 收不到通知，暂停请求直到客户端超时 | `SharedQueue::enqueue` 按 `vm_key` 找“最新 VM”，不是注册队列的那一代 | open |
| [#598](https://github.com/higress-group/higress/issues/598) | 缺少 Go 插件内存安全 e2e | 测试缺口 | open |
| [#5514](https://github.com/higress-group/higress/issues/5514) / [#5515](https://github.com/higress-group/higress/issues/5515) | 大 Body 复制提案/设计 | 全量复制优化 | open* |
| [#3706](https://github.com/higress-group/higress/issues/3706) | auth-key 插件崩溃 | 插件异常 | — |

**共性规律：**

- 真正导致网关级 OOM 的，通常不是“某个小对象泄漏”，而是**单次请求把大 Body 复制多次**，或者**长 SSE 把线性内存高水位打上去**；
- `ai-statistics` 的问题更偏“累积 + O(n²)”，`ai-proxy` 的问题更偏“全量转换 + 全量日志 + 无条件复制”；
- `ai-data-masking`、`ai-prompt-decorator`、MCP 的问题说明：即使没有 100 MB Body，正则、逐消息重建、大工具响应也能打出大分配；
- 运行时问题（#5344、#5377、#4032）会把插件问题放大成“VM 数量/代际”问题，单靠改插件代码解决不了。

---

## 4. golang-filter `.so` 能不能替代

### 4.1 它是什么

`plugins/golang-filter` 是 Envoy 原生的 Golang HTTP Filter，编译成 `.so`，由 Envoy 在进程内加载。它不是 Wasm，不经过 V8，直接使用 Go runtime、goroutine 和 `net/http`。v2.1.9 的 `main.go` 只注册了两个 filter：

```go
envoyHttp.RegisterHttpFilterFactoryAndConfigParser(mcp_session.Name, mcp_session.FilterFactory, &mcp_session.Parser{})
envoyHttp.RegisterHttpFilterFactoryAndConfigParser(mcp_server.Name, mcp_server.FilterFactory, &mcp_server.Parser{})
```

要让 `.so` 承载 AI 插件，需要在 `main.go` 注册新的 filter，重新编译 `golang-filter.so`，并重建/更新网关镜像；配置通过 EnvoyFilter 的 `typed_config` 下发，不是 `WasmPlugin` CR。

### 4.2 能力对比

| 能力 | Wasm（proxy-wasm） | golang-filter `.so` | ext_proc |
|---|---|---|---|
| 执行位置 | Envoy 进程内，V8 VM | Envoy 进程内，原生 Go | 独立进程，gRPC |
| 请求/响应 Body 流式处理 | 支持，但易累积 | 支持，原生 Go | 支持 `STREAMED` |
| 真流式重试（边收边重试） | 困难；`SendHttpResponse` 只能整包 | 支持 | 可在服务内做，但多一跳 |
| goroutine / `net/http` / 长连接 | 沙箱受限 | 原生支持 | 原生支持 |
| 自定义上游主机选择 | `GetUpstreamHosts` 等 | `SetUpstreamOverrideHost` | 只能改 Header/路由，不能直接选主机 |
| 动态指标标签 | `DefineMetric` 可按请求创建 | Envoy 指标只能在配置期定义 | 服务自己导出 Prometheus/OTel，标签自由 |
| 路由/集群信息 | Wasm host API 可读 | 部分可读（如 `GetRouteName`） | 通过 Header/attributes 间接获取 |
| 配置热更新 | `WasmPlugin` CR 热更新 | EnvoyFilter + 重启/重载；`.so` 不能热替换 | 服务滚动更新；EnvoyFilter 改配置 |
| 失败隔离 | VM 级，仍在 Envoy 进程内 | 共享 Envoy 进程 | 独立进程，可 fail-open |
| 部署复杂度 | 低（CRD） | 高（编译、镜像、EnvoyFilter） | 中高（新服务、gRPC、HA） |
| 单请求延迟 | 最低（进程内） | 最低（进程内） | 多一次网络跳 + 序列化 |

### 4.3 它解决了什么，没解决什么

**解决：**

- 没有 V8 线性内存高水位，没有“每 CR 一个 VM”的乘法效应；
- Go GC 可以回收对象，内存行为更接近普通 Go 服务；
- 可以原生地增量解析 SSE、使用 `bufio.Scanner`/`json.Decoder`，避免整段字符串累积；
- 可以在 filter 内发起同步 HTTP 请求、维护长连接、做真正的流式重试；
- 可以用 `SetUpstreamOverrideHost` 做自定义负载均衡；
- 可以用 `InjectData` 往流里注入数据（MCP SSE 已经这么做）。

**没解决：**

- **仍然共享 Envoy 进程。** filter 里的 Go 堆泄漏/OOM 会直接推高 Envoy RSS，甚至杀掉网关；失败域没有变成独立进程。
- **需要重建镜像。** 新增/修改 filter 要重新编译 `.so` 并发布网关镜像；不像 `WasmPlugin` CR 那样热更新。
- **配置不热。** 通过 EnvoyFilter 下发，修改通常要触发 xDS 更新；没有 `WasmPlugin` 的 `matchRules` 那种按路由匹配的声明式配置。
- **Envoy 指标只能在配置期定义。** `DefineCounterMetric`/`DefineGaugeMetric` 属于 `ConfigCallbacks`，不能在请求期按 route/model/consumer 动态建标签；要动态指标只能自己导出到 Prometheus/OTel，或写 access log。
- **没有 `GetUpstreamHosts`。** 不能用 Wasm 那套集群/端点 API；自定义上游选择要用 `SetUpstreamOverrideHost`，能力不同。
- **不是 `ai-proxy` 的 drop-in。** `ai-proxy` 支持约 30 家 Provider、多种协议转换、鉴权、路径改写、流式格式转换；用 go filter 重写等于重做一个 AI 网关。

### 4.4 按插件的替代判断

| 插件/能力 | 是否适合 go filter | 理由 |
|---|---|---|
| `ai-proxy` | **不适合整包替代** | Provider 矩阵和协议转换太大；只适合把某个狭窄 Provider/路径单独拿出来做实验 |
| `ai-statistics` | **部分适合** | 进程内流式解析有优势，但动态指标受 Envoy 指标 API 限制；ext_proc 在只读场景更自然 |
| `ai-load-balancer` | **适合** | `SetUpstreamOverrideHost` 正好覆盖自定义上游选择 |
| 流式重试 | **适合** | Wasm 的 `SendHttpResponse` 只能整包，真流式重试需要原生流 |
| MCP | **适合/已在用** | v2.1.9 的 `mcp-session`、`mcp-server` 就是 golang-filter；长连接、SSE、原生 HTTP 都合适 |
| `ai-data-masking` / `ai-prompt-decorator` | **先修插件分配，再谈迁移** | 问题是全量 Body/逐消息重建；迁移到 go filter 若仍全量复制，照样 OOM |
| `ai-cache` / `ai-quota` / `ai-token-ratelimit` | **优先外部服务或 ext_proc** | 需要 Redis/配额中心；Wasm Redis 客户端可用，go filter 不是唯一选择 |
| `model-router` | **Wasm 更合适** | 需要改 Header/路由，在链路内，配置简单 |

**结论：** go filter 是“Wasm 做不到时的补充”，不是“Wasm 的通用替代”。把它当成 `ai-proxy` 的替代品，会把一个插件问题变成一个网关产品问题。

---

## 5. `ai-statistics` 用 ext_proc 写是不是更友好

### 5.1 先看定位：它是只读观测，不是在链路内做决策

`ai-statistics` 做的是：

- 从请求体提取 model、question、consumer 等属性；
- 从响应体/SSE 提取 answer、usage、首 token 时间、总耗时；
- 写 metrics（token 计数、耗时）、日志（Q&A）、链路追踪属性。

它不修改请求/响应，不参与路由、鉴权、限流。这个定位天然适合 ext_proc 的“旁路观察”模式。

### 5.2 版本门槛：v2.1.9 没有 `observability_mode`

| 模式 | Envoy 版本 | 行为 | 代价 |
|---|---|---|---|
| 普通 ext_proc（`BUFFERED`） | Envoy 1.27 支持 | Envoy 缓冲完整 Body，等处理器响应后再继续 | 大 Body 内存高；延迟高；处理器慢会阻塞 |
| 普通 ext_proc（`STREAMED`） | Envoy 1.27 支持 | 每个 chunk 发给处理器，等响应后继续 | 每 chunk 一次 gRPC 往返；SSE 高 QPS 下延迟/CPU 明显 |
| `observability_mode` | **1.30+** | 发送数据但不暂停 filter chain，忽略处理器响应 | 不阻塞业务；但 Envoy 1.36 的 proto 明确警告 flow control 尚未就绪，处理器慢可能被压垮 |

v2.1.9 使用 Envoy 1.27，**只能走前两种阻塞模式**。这意味着：

- 对非流式请求，`BUFFERED` 简单，但 100 MB Body 会在 Envoy 里再缓冲一份；
- 对 SSE，`STREAMED` 每个 chunk 都要等处理器响应，给首 token 延迟和吞吐带来额外开销；
- 处理器超时/失败会直接影响请求（除非 `failure_mode_allow: true`，但那样统计会丢）。

所以，**在 v2.1.9 上把 `ai-statistics` 改写成 ext_proc，不会自动更友好**；它只是把内存问题从 V8 移到了另一个进程，同时增加了每 chunk 的 gRPC 成本。要获得“友好”，前提是升级到 2.2.3+（Envoy 1.36）并使用 `observability_mode`。

### 5.3 ext_proc 写 `ai-statistics` 的优势

1. **进程隔离。** 统计服务 OOM/崩溃不会直接杀掉 Envoy；在 `observability_mode` 下，处理器不响应也不影响业务请求。
2. **没有 V8 线性内存。** Go runtime 的 GC 可以回收对象；不需要“每 CR 一个 VM”，也不会因为 SSE 长连接把线性内存高水位永久打上去。
3. **原生流式解析。** 用 `bufio.Reader`/`json.Decoder` 增量解析 SSE，边收边提取 `usage`、首 token 时间、token 数；不需要 `strValue +=` 这种 O(n²) 拼接。
4. **指标标签自由。** 统计服务可以直接导出 Prometheus/OTel，按 route、model、consumer、status 任意打标签；不受 Envoy Go filter “指标只能在配置期定义”的限制。
5. **外部系统集成。** 可以直接写 Kafka、ClickHouse、Langfuse、OTel Collector，或做采样、脱敏、限流；Wasm 里做这些要受 hostcall 和沙箱限制。
6. **独立扩缩容和发布。** 统计服务可以单独扩容、滚动发布、做灰度；不需要重建网关镜像，也不需要改 `WasmPlugin` CR。
7. **内存可观测。** 标准 Go pprof、GC 指标、RSS、队列长度都能直接看；排查比 V8 线性内存容易。

### 5.4 ext_proc 写 `ai-statistics` 的代价

1. **多一次网络跳。** 每个请求（以及每个 SSE chunk）都要经过 gRPC；对高 QPS、低延迟的 AI 网关，这是实打实的成本。
2. **gRPC/protobuf 序列化。** Body 要被复制进 `ProcessingRequest`；SSE 的很多小 chunk 会放大 protobuf 开销。需要在服务端做批量/采样，避免每 token 一次处理。
3. **Envoy 侧仍要复制 Body。** `STREAMED` 只是避免整段缓冲，不是零拷贝；Envoy 仍要把 chunk 送出去。`observability_mode` 也不改变这一点。
4. **Flow control 不成熟。** Envoy 1.36 的 proto 明确警告：observability mode 的流控还没准备好，处理器慢时可能被快速发送方压垮。统计服务必须能跟上，或者主动丢样本/关流。
5. **拿不到 Envoy 的 span 属性。** Wasm 的 `SetProperty(traceSpanTag)` 可以直接写 Envoy/ARMS 的 span；ext_proc 是独立进程，只能自己发 OTel span，或把信息写进 Header/日志，再由其他组件关联。链路追踪的拓扑会变化。
6. **Console 兼容性。** Console 的 AI 路由页面会使用 `ai-statistics` 产出的日志/指标（`ai_log`、token/耗时等）；如果直接禁用插件、换成自定义 ext_proc，需要复刻这些 schema，否则页面上的 token/耗时/Q&A 会缺失。具体依赖字段按 Console 版本核对。
7. **部署复杂度。** 多一个 gRPC 服务、证书/端口、健康检查、HA、限流、灰度；对只想要“统计”的团队，可能过重。

### 5.5 v2.1.9 上的实际建议

| 目标 | 建议 |
|---|---|
| 只想消除 `ai-statistics` 的内存放大 | **不要改写 ext_proc**。删掉流式 `answer` 属性，保留 token/耗时 metrics；必要时禁用不需要 Q&A 的路由级插件 |
| 想要 Q&A 日志/审计，且能升级 | 升级到 2.2.3+，用 ext_proc `observability_mode` 做旁路解析；`ai-statistics` 只保留最小 metrics 配置，或完全替换 |
| 必须留在 2.1.9，且 QPS 不高 | 可以试一个本地 sidecar ext_proc（`STREAMED` + 快速响应 + `failure_mode_allow: true`），但必须压测首 token 延迟和 CPU；不作为默认方案 |
| 必须留在 2.1.9，且 QPS 高 | 用 golang-filter 做进程内流式统计，或继续用瘦身后的 `ai-statistics`；不要每 chunk 走 ext_proc |
| 需要 Console 页面完全兼容 | 保留 `ai-statistics` 的 metrics 配置，ext_proc 只做补充（Q&A 采样、审计、外部系统），不要直接替换 |

### 5.6 一个可落地的混合架构

```text
Client
  │
  ▼
Envoy (Higress)
  ├─ ai-proxy (Wasm, 保留 Provider/协议转换)
  ├─ ai-statistics (Wasm, 只保留 token/耗时 metrics，去掉 response_streaming_body)
  └─ ext_proc (observability_mode, 2.2.3+)
        │
        ├─ 增量解析 SSE，提取 usage/首 token 时间
        ├─ 采样 Q&A 日志 → Kafka/ClickHouse/OTel
        └─ 导出 Prometheus/OTel 指标（route/model/consumer）
```

这样：

- `ai-proxy` 继续承担它擅长的协议转换；
- `ai-statistics` 不再累积整段回答，只保留 Console 需要的 metrics；
- ext_proc 承担“重 Body 解析、外部系统、任意标签”的观测职责；
- 即使 ext_proc 挂掉，业务流量也不受影响（observability mode + fail-open）。

### 5.7 ext_proc 服务的实现要点

如果决定写这个 Go 服务，注意以下约束：

1. **不要累积完整回答。** 用 `bufio.Scanner` 按行解析 SSE，维护“当前 event 的 data 行”，提取 `usage`、`delta.content` 的长度/ token 估算；日志只保留采样片段（例如前 4 KB + 后 4 KB）。
2. **请求体只解析必要字段。** 用 `json.Decoder` 流式读取 `model`、`messages` 的最后一条、`stream` 等字段；不要 `io.ReadAll` 100 MB。
3. **对每个 stream 维护状态。** 用 request ID/stream ID 做 key，记录 start time、first token time、chunk 数、usage；流结束/取消时清理，避免 map 泄漏。
4. **指标批量导出。** 不要每个 chunk 打一条日志/一次远程写；用本地聚合 + 定时 flush，或 Prometheus counter/histogram。
5. **限制并发和队列。** 统计服务要有最大并发 stream 数、每 stream 最大 buffer、丢弃策略；observability mode 的流控不完善，服务必须自我保护。
6. **设置合理的超时和 fail-open。** `failure_mode_allow: true`；阻塞模式下 `message_timeout` 要小（例如 100～200 ms），处理器慢时不要拖死业务；`observability_mode` 下该字段不适用。
7. **采样。** 不是所有请求都需要 Q&A 日志；按 route/tenant/百分比采样，避免日志量和存储成本失控。
8. **隐私与合规。** Q&A 可能含敏感信息；在服务内做脱敏/截断，不要把完整 prompt/answer 默认写入日志。

### 5.8 结论

- **“`ai-statistics` 用 ext_proc 写更友好”在“只读观测 + 2.2.3+ + observability_mode”三个条件同时成立时，是对的。** 它把内存和故障域从 Envoy/V8 里搬出去，给了 Go 生态和任意标签指标。
- **在 v2.1.9 上，这个结论不成立。** Envoy 1.27 没有 observability_mode，阻塞式 ext_proc 会给每个 SSE chunk 增加一次 gRPC 等待；先瘦身 Wasm 插件更划算。
- **即使升级，也不建议“一刀切”替换。** Console 的指标/日志 schema、Envoy span 属性、gRPC 开销都需要处理；混合架构（Wasm 保留 metrics + ext_proc 做重解析）通常更稳。

---

## 6. 迁移决策框架

### 6.1 对“只有不适合 ext_proc 的才用 Wasm/go filter”的修正

这个判断的方向是对的：**只读、旁路、重 Body、需要外部系统的逻辑，优先 ext_proc**。但把它当成“ext_proc 优先，剩下的才用 Wasm/go filter”会过头，原因有三：

1. **ext_proc 不是零成本。** 每个请求/chunk 多一次 gRPC 和 protobuf 复制；对低延迟、高 QPS 的入口，这个成本可能比 Wasm 的 VM 开销更高。
2. **ext_proc 拿不到 Envoy 的路由/集群状态。** 需要 `GetUpstreamHosts`、`SetUpstreamOverrideHost`、直接改路由/集群、短路本地回复的逻辑，仍然要在 Wasm 或 go filter 里做。
3. **Wasm 的热更新和 CRD 管理是优势。** `WasmPlugin` CR + `matchRules` + Console 管理，比 EnvoyFilter + 独立服务更适合频繁变更的策略插件。

更准确的说法是：

> **按功能定位选执行层，而不是按插件整包选。**
>
> - 只读观测、审计、Q&A、token 统计、外部系统写入 → ext_proc（2.2.3+ 用 observability_mode）。
> - 在请求关键路径、低延迟、需要改 Header/Body/路由、需要 Console 热更新 → Wasm。
> - Wasm 沙箱做不到（真流式重试、goroutine/net/http、自定义上游选择、长连接）→ golang-filter。
> - 鉴权/配额/限流优先用专门的 ext_authz / rate limit service，不要都塞进 ext_proc。

### 6.2 决策表

| 问题 | 选 ext_proc | 选 Wasm | 选 golang-filter |
|---|---|---|---|
| 是否只读观测？ | ✅ 首选 | 可以，但会占 VM | 可以，但共享进程 |
| 是否在请求关键路径？ | 谨慎（多一跳） | ✅ 首选 | ✅ 进程内 |
| 是否需要改 Body/Header/路由？ | 可以，但代价高 | ✅ 首选 | ✅ 可以 |
| 是否需要 Envoy 路由/集群/端点状态？ | ❌ 拿不到 | ✅ 有 host API | 部分 |
| 是否需要每请求动态标签指标？ | ✅ 自己导出 | ✅ `DefineMetric` | ❌ 配置期定义 |
| 是否需要热更新/Console 管理？ | ❌ 独立服务 | ✅ CRD | ❌ 重建镜像 |
| 是否能接受独立进程/额外部署？ | ✅ 这是优势 | ❌ 在 Envoy 内 | ❌ 在 Envoy 内 |
| 是否需要真流式重试/长连接？ | 可以，但多一跳 | ❌ 困难 | ✅ 首选 |
| 是否大 Body/长 SSE？ | ✅ 流式 + 进程隔离 | 需严格 Body cap | ✅ 流式 + 进程内 |
| 失败是否允许影响业务？ | 可 fail-open | VM 级，可能影响 | 进程级，可能影响 |

### 6.3 按插件的建议映射

| 插件/能力 | 建议执行层 | 备注 |
|---|---|---|
| `ai-proxy` | Wasm（现状） | 整包迁移成本高；要替换就用外部 AI 网关/独立 ext_proc 产品 |
| `ai-statistics` | Wasm 瘦身（2.1.9）→ ext_proc observability（2.2.3+） | 去掉流式 `answer`；保留 metrics 或复刻 schema |
| `ai-data-masking` | Wasm（小 Body）或 ext_proc（大 Body/重正则） | 先修插件的全量复制/正则分配 |
| `ai-prompt-decorator` | Wasm 或 ext_proc | 必须修 O(消息数 × Body) 的 `sjson` 重建 |
| `ai-cache` | Wasm（Redis）或外部缓存服务 | 读写都在链路内，ext_proc 多一跳 |
| `ai-quota` / `ai-token-ratelimit` | 外部 quota/rate limit 服务；Wasm Redis 次选 | 需要全局配额/原子计数 |
| `ai-load-balancer` | golang-filter 或 Wasm host API | `SetUpstreamOverrideHost` 是 go filter 的优势 |
| `model-router` | Wasm | 改 Header/路由，链路内 |
| MCP | golang-filter | 长连接/SSE/原生 HTTP |
| `ai-security-guard` | ext_proc 或 Wasm cluster client | 外部审核 API 适合独立服务 |
| `ai-history` | ext_proc 或 Wasm | body 解析 + 外部存储；注意 SSE 边界 |
| 流式重试 | golang-filter | Wasm 做不到真流式 |

### 6.4 反模式

- **把 `ai-proxy` 重写成 go filter `.so`。** 这是重做一个 AI 网关，不是内存优化。
- **把所有插件都搬到 ext_proc。** 每个请求多一跳，低延迟场景得不偿失。
- **在 Envoy < 1.30 上用 ext_proc 做统计。** 没有 observability_mode，阻塞式每 chunk 等待。
- **禁用 `ai-statistics` 却不替代 Console 指标。** AI 路由页面的 token/耗时/Q&A 会缺失。
- **以为换成 Go/ext_proc 就不会 OOM。** 如果仍然 `ReadAll` 100 MB、仍然全量字符串拼接，换语言照样炸。
- **忽略 Body 上限。** 任何执行层都需要入口限流/限体；100 MB Body 对哪个运行时都不友好。
- **以为“Go filter 没有内存泄漏”。** 原生 Go 泄漏会直接体现在 Envoy RSS 上，且没有 VM 重建兜底。

---

## 7. 竞品为什么没有同样的“插件痛点”

### 7.1 先纠正一个前提

竞品并不是“没有内存问题”。Kong、APISIX、LiteLLM 都有长期的内存/OOM issue。真正的区别是**失败域和插件模型**，不是“谁没有 bug”。

| 产品 | AI 插件运行方式 | 失败域 | 已知内存问题（示例） | 与 Higress 的差异 |
|---|---|---|---|---|
| Kong | AI Proxy 是 Kong Gateway 的 Lua 插件，跑在 OpenResty/Nginx worker 内 | 网关 worker 进程 | [#13553](https://github.com/Kong/kong/issues/13553) Kong 3.7.1 内存持续增长（open）；历史上还有多起 worker 内存增长 | 没有“每 CR 一个 Wasm VM”；插件共享 worker 堆；泄漏表现为 worker RSS，靠 worker 回收/重载缓解 |
| Apache APISIX | `ai-proxy` 等是 Lua 插件，跑在 OpenResty worker 内 | 网关 worker 进程 | [#14062](https://github.com/apache/apisix/issues/14062) 升级 3.12→3.18 后内存上涨（open）；[#13768](https://github.com/apache/apisix/issues/13768) 内存泄漏（closed） | 同样是原生 Lua 插件，不是每 CR 一个 Wasm VM；有 Wasm/外部插件 runner，但 AI 插件不是默认走 Wasm |
| LiteLLM | 独立 Python 代理进程 | 独立进程 | [#46435](https://github.com/BerriAI/litellm/issues/46435) 持续并发下 spend-log 写入崩溃、代理内存无界增长（open）；[#27954](https://github.com/BerriAI/litellm/issues/27954) 长时间运行 RAM 高（open） | 失败域完全独立；网关/代理可以分开重启、扩容 |
| Agent Router（原 Envoy AI Gateway） | Envoy 负责转发，AI 逻辑在独立的 External Processor（Go 进程）中，通过 ext_proc 交互 | 独立 ext_proc 进程 + Envoy | 其架构同样要面对 ext_proc 的 CPU/内存/流控挑战，以及每 chunk 的 gRPC 开销 | 进程隔离；Envoy 只负责“carry”，AI 处理在外部进程；不是每 CR 一个 V8 VM |
| Higress | AI 插件是 WasmPlugin，跑在 Envoy 内的 V8 VM | Envoy 进程 + 每 CR/worker VM | #3920、#5364、#3814、#4157、#5351、#3917 等 | 每 CR × 每 worker 一个 VM；线性内存只增不减；重建受活跃流约束；插件 bug 直接推高 Envoy RSS，可能 `wasm_fail_stream` 503 |

### 7.2 为什么竞品“看起来”没有这个痛点

1. **Kong/APISIX 的 AI 插件是原生 Lua 插件，不是“每个 CR 一个 VM”。** 它们共享 worker 的 Lua VM/堆，插件数量增加不会线性增加 VM 数量；泄漏是进程级的，通常通过 worker 回收、滚动重启、限流来兜底。
2. **LiteLLM 是独立进程。** 它的内存问题不会直接杀死 Envoy；可以单独重启/扩容，失败域隔离。
3. **Agent Router 把 AI 逻辑放到 ext_proc 进程。** Envoy 只做转发，AI 转换/统计在独立 Go 进程；进程隔离，ext_proc 可以独立扩缩容。代价是每请求/chunk 的 gRPC 开销和额外的部署复杂度。
4. **Higress 的默认架构把 AI 逻辑放进 Envoy 内的 Wasm VM。** 这带来了低延迟、CRD 热更新、统一网关的优势，也带来了 V8 线性内存、每 CR VM、重建约束的代价。插件实现再不注意全量复制/累积，就会直接打到 Envoy RSS。

### 7.3 结论

- 竞品有内存 bug，但**没有 Higress 这种“每 CR × 每 worker 一个 V8 VM + 线性内存不归还 + 重建受长连接约束”的结构性放大**。
- 这不是说竞品更安全，而是说它们的**失败域**不同：Lua worker、独立 Python 进程、独立 ext_proc 进程，通常不会把整个网关拖进同一种 Wasm OOM。
- 如果 Higress 要把 AI 观测类插件做成“可独立失败”的形态，ext_proc（2.2.3+ observability_mode）是最接近 Agent Router 的路线；如果要保留低延迟和 CRD 管理，Wasm 仍然是主路径，但必须加 Body 上限、避免全量复制、修 O(n²)。

---

## 8. 推荐路线

### 8.1 v2.1.9 立即止血（不改代码/不升级也能做）

1. **删掉 `ai-statistics` 的流式 `answer` 属性。** 只保留 `question` 和非流式 `answer`，或者只保留 token/耗时 metrics。这样 `shouldBufferStreamingBody=false`，不再累积整段 SSE，也不再触发 O(n²) 拼接。
2. **按路由评估是否需要 Q&A 日志。** 不需要的路由直接禁用 route-scoped `ai-statistics`；需要 token 指标但不需要 Q&A 的，保留 metrics、去掉 answer 属性。
3. **限制请求体。** 在入口层/上层 LB 设置请求体上限，避免 100 MB prompt 进入 Wasm；对超限请求返回 413，而不是让插件 OOM。
4. **限制 SSE 连接时长和回答长度。** 对超长回答做截断/采样；避免单个 SSE 连接长期持有旧代 VM。
5. **修 `ai-proxy` 的热点。** 如果维护自定义构建：
   - `ReplaceByCustomSettings` 在 `len(settings)==0` 时直接 `return body, nil`；
   - 删除/级别保护全量 Body 的 `log.Debugf`；
   - 删除 Vertex/Triton 的 Info 级 chunk 日志，或改为 Debug + 级别保护；
   - 对大 Body 设置更小的 buffer limit，或按 API 区分。
6. **不要指望调高日志级别。** v2.1.9 的 `wasm-go` 日志包装在 host 级别检查前就做了 `fmt.Sprintf`；要改代码，不是改配置。
7. **加内存护栏。** 网关容器设置 memory limit + 多副本 + PDB；监控 `wasm_fail_stream`、`plugin_vm_memory`、`active/created`、进程 RSS；OOM 时自动重启并保留现场。
8. **减少 route-scoped `ai-statistics` 的 CR 数量。** 如果 Console 允许，合并路由/复用插件配置；至少避免“每个路由一个 CR”在几十个 AI 路由上无脑放大。手动合并成 global + `matchRules` 属于进阶操作，需确认 Console 不会重建。

### 8.2 短期升级

| 版本 | 收益 | 建议 |
|---|---|---|
| 2.1.10 / 2.1.11 | 200 MB 内存阈值重建 | 比 2.1.9 好，但仍不是根因修复；可作为低风险升级 |
| 2.2.3+ | Envoy 1.36；移除按请求数重建；MCP 200 MiB 重建；活跃流感知重建；空闲 VM 回收；ext_proc observability_mode | **推荐基线**；升级前回归 AI 插件配置和 Console 行为 |
| 2.2.5/main | 更多运行时修复 | 关注 #5377 等 shared queue 问题是否修复；未修复前仍需监控重建后的挂起请求 |

升级不能替代：
- 删除 `ai-statistics` 的流式 `answer`；
- `ai-proxy` 的全量日志/复制修复；
- 入口 Body 上限；
- 对长 SSE 的连接管理。

### 8.3 中期架构

1. **`ai-statistics` 瘦身。** 保留 metrics（token/耗时），把 Q&A 日志、审计、外部系统写入交给 ext_proc（2.2.3+ observability_mode）。
2. **ext_proc 统计服务。** 独立 Go 服务，增量解析 SSE，导出 Prometheus/OTel，采样写 Kafka/ClickHouse；设置并发/队列/内存上限；fail-open。
3. **`ai-proxy` 保持 Wasm。** 除非你要替换整个 AI 网关，否则不要重写；把 Provider 协议转换留在 Wasm，把观测/审计移到 ext_proc。
4. **需要自定义上游选择/真流式重试时用 golang-filter。** 例如 `ai-load-balancer`、流式重试、MCP；不要用它重写 `ai-proxy`。
5. **鉴权/配额/限流用专门组件。** ext_authz、rate limit service、Redis 配额服务，比把逻辑塞进 ext_proc 更合适。

### 8.4 长期/上游

- `ai-statistics`：用增量 SSE 解析替代全量 `streamingBodyBuffer`；`RuleAppend` 用 `strings.Builder` 或预分配；增加响应体上限；对 Q&A 日志做采样/截断。
- `ai-proxy`：`ReplaceByCustomSettings` 空配置快速返回；避免 `[]byte → string → []byte`；全量 Body 日志改为级别保护/采样；Claude 转换避免逐消息全量重建；对大 Body 做上限。
- Wasm 运行时：按模块内容哈希设置 `vm_id` 共享 VM（#5344）；重建后 shared queue 代际修复（#5377）；trap 后自动恢复（#4748）；完善内存 e2e（#598）。
- 控制面：减少配置更新引发的全量重建；对 route-scoped 插件做合并/共享；提供“插件内存/VM 数”可观测指标。

---

## 9. 监控与验收

### 9.1 关键指标

| 层面 | 指标 | 用途 |
|---|---|---|
| Envoy/Wasm | `wasm.envoy.wasm.runtime.v8.active`、`created` | 判断 VM 数量是否符合“插件数 × worker 数”；created 持续增长说明重建/churn |
| Envoy/Wasm | `plugin_vm_memory`（以实际 stats 名为准） | 单 VM 线性内存；观察高水位 |
| Envoy/Wasm | `wasm_fail_stream` | 插件 trap/失败导致 503 的直接信号 |
| Envoy/Wasm | `rebuild_total`、`rebuild_skipped` | 重建频率与被活跃流跳过的次数 |
| 进程 | container working set / RSS / `/memory` | 判断真实内存；Wasm 线性内存不归还时 RSS 高 |
| ext_proc | gRPC stream 数、处理延迟 p99、失败数、队列长度、进程 RSS/GC | 判断统计服务是否成为瓶颈 |
| 业务 | 首 token 延迟、总延迟、413/503 比例 | 判断瘦身/迁移是否伤害体验 |

### 9.2 压测场景

1. **长 SSE**：100 并发、每条 4k token 回答，持续 30 分钟；观察 `ai-statistics` 线性内存、Envoy RSS、`wasm_fail_stream`。
2. **大 Body**：1 MB / 10 MB / 100 MB 非流式请求各若干；观察 413、OOM、P99。
3. **多路由**：50 个 AI Route，每个都有 route-scoped `ai-statistics`；观察 VM 数量/RSS 基线。
4. **配置抖动**：频繁更新 AI Route/Provider，观察 VM `created` 和旧代回收。
5. **ext_proc 故障**：杀掉统计服务，确认 observability mode 下业务不受影响；普通模式确认 fail-open 行为。
6. **24 小时 soak**：混合流量，观察 RSS 是否在空闲后回落；区分“高水位”与“真泄漏”。

### 9.3 验收标准（建议）

- 压测期间无 `wasm_fail_stream` 导致的 5xx；
- 空闲 10 分钟后 Envoy RSS 回落到基线附近（允许分配器保留部分页）；
- `active` VM 数量与“插件 CR 数 × worker 数”同阶，`created` 不持续无界增长；
- 删除流式 `answer` 后，长 SSE 不再推动 `ai-statistics` 线性内存单调上涨；
- ext_proc 服务被杀掉时，业务 5xx 不增加（observability mode + fail-open）；
- P99 首 token 延迟增加在可接受范围内（ext_proc 方案需单独定阈值）。

---

## 10. 参考资料

### Higress 源码（v2.1.9）

- `plugins/wasm-go/extensions/ai-statistics/main.go`：100 MB Body 上限、`WithRebuildAfterRequests(1000)`、`BufferResponseBody`、SSE 累积、`RuleAppend` 拼接。
- `plugins/wasm-go/extensions/ai-proxy/main.go`：100 MB 请求/响应缓冲、`WithRebuildAfterRequests(1000)`、全量 Body/chunk Debug 日志。
- `plugins/wasm-go/extensions/ai-proxy/provider/custom_setting.go`：`ReplaceByCustomSettings` 的无条件 `[]byte → string → []byte`。
- `plugins/wasm-go/extensions/ai-proxy/provider/request_helper.go`、`vertex.go`、`triton.go`、`claude_to_openai.go`：全量 Body 日志/转换。
- `plugins/golang-filter/main.go`：v2.1.9 只注册 `mcp-session`、`mcp-server`。
- `.gitmodules`：`envoy/envoy` 指向 `envoy-1.27`；`go.mod`：Istio 1.19.5。

### Higress Console（v2.1.9）

- `backend/sdk/src/main/java/com/alibaba/higress/sdk/service/ai/AiRouteServiceImpl.java`：`writeAiRouteResources()`、`writeAiStatisticsResources()`、默认三条属性。
- `backend/sdk/src/main/java/com/alibaba/higress/sdk/service/ai/LlmProviderServiceImpl.java`：`ai-proxy` global、`internal=true` 自动创建。
- `backend/sdk/src/main/java/com/alibaba/higress/sdk/constant/plugin/BuiltInPluginName.java`：插件名常量。

### 上游 issue/PR

- `ai-proxy`：#5347、#5364、#4850、#5555、#3920、#3931、#3068。
- `ai-statistics`：#3814、#3819、#2733、#5090、#5349、#4248、#4249、#4146。
- 其他 AI 插件：#4157、#5351、#3917、#4507、#4237、#5408、#5478、#5476、#5410、#4976、#5526、#5527、#5468、#3407、#5346、#587、#4067、#5271。
- 运行时/架构：#5058、#5053、#4748、#4064、#5344、#4032、#5377、#5378、#5379、#598、#5514、#5515、#3706、#4657（proxy-wasm-go-sdk 的 `LogDebugf` 分配问题）。

### Envoy / ext_proc

- Envoy v1.27 `ext_proc.proto`、`processing_mode.proto`：支持 `STREAMED`/`BUFFERED`/`BUFFERED_PARTIAL`，无 `observability_mode`。
- Envoy v1.36 `ext_proc.proto`：`observability_mode` 仅支持 `STREAMED`/`NONE`；处理器不应返回响应；`message_timeout` 不适用；flow control 尚未就绪（envoyproxy/envoy#33319）。

### 竞品

- Kong AI Proxy 文档：`https://developer.konghq.com/plugins/ai-proxy/`；Kong #13553。
- Apache APISIX `ai-proxy` 文档：`https://apisix.apache.org/docs/apisix/plugins/ai-proxy/`；APISIX #14062、#13768。
- LiteLLM：#46435、#27954。
- Agent Router（原 Envoy AI Gateway）：`https://theagentrouter.ai/docs`，数据面文档明确 External Processor 是独立的 AI 处理服务，Envoy 负责转发。

### 关联文档

- [Higress 2.2.3：WASM 内存遗留问题、只读 ext_proc 与 Body 改写插件实践](./higress-2.2.3-wasm-memory-extproc-body-practices.md)：2.2.3 的 Envoy 基线、VM 回收补丁、`observability_mode` 细节、Body 改写选型。

---

## 11. 未核实项

- Console 的 AI 路由页面具体读取哪些 `ai-statistics` 日志字段/指标名；替换前需要按实际 Console 版本核对，否则页面统计会缺失。
- v2.1.9 网关镜像是否默认编译了 `envoy.filters.http.ext_proc`；需要在实际镜像上 `envoy --version` / config dump 验证。
- v2.1.9（Envoy 1.27）阻塞式 ext_proc + SSE `STREAMED` 的实际 P99 延迟/CPU；需在目标集群压测。
- ext_proc `observability_mode` 在高 QPS SSE 下的 flow control 表现；Envoy 1.36 的 proto 已警告流控未就绪，需实测服务和 Envoy 的队列/内存。
- 各 issue 的当前状态；本文档为 2026-12-12 快照，带 `*` 的条目未逐条复核。
- 2.2.3 的 VM 回收补丁在“长 SSE + 频繁配置更新”组合下的实际 RSS 回落效果；需结合关联文档的验收清单实测。
