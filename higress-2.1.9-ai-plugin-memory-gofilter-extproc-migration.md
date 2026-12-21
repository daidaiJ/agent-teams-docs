# Higress v2.1.9 AI 网关插件内存问题、golang-filter 与 ext_proc 迁移决策

> 文档版本: v1.4
> 日期: 2026-12-12（2026-12-21 补充第 12 节 WAMR AOT 实测与压测矩阵、12.7 Ubuntu 节点四方案 POC 实测、12.8 长上下文 5M/10M/20M 大 Body 实测、12.9 Envoy 观测模式替换、12.10 社区方案、12.11 WAMR 2.4.4–2.4.6 升级验证与 key-auth 大 Body 对比、第 13 节社区治理方案收益矩阵与分场景推荐）
> 状态: 源码核对 + 上游 issue/竞品调研 + 远程节点实测 + 方案矩阵评估（13.2 先验评分已按 12.7 POC 结果校准备注）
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

---

## 12. WAMR AOT 迁移、pilot 透传与四方案压测矩阵（2026-12-21 实测补充）

### 12.1 结论摘要

- **v2.1.9 网关镜像自带 `envoy.wasm.runtime.wamr`。** 启动日志列出 `envoy.wasm.runtime.null, envoy.wasm.runtime.v8, envoy.wasm.runtime.wamr`，无需仅为“运行时存在”重编 Envoy。
- **v2.1.9 镜像里的 WAMR 是 2.0.0，不是最新版。** Envoy 构建链为：`istio/proxy@ced6d816` → `higress-group/envoy@a2c5a079` → `bazel/repository_locations.bzl` 中 `com_github_wamr = WAMR-2.0.0`；`higress-group/proxy-wasm-cpp-host@cde187ac`。2.2.0/2.2.3/2.2.5/2.2.8 的 proxy 子模块提交反查也指向同一 Envoy SHA 和 WAMR-2.0.0。
- **Higress Istio fork 已经有 WAMR AOT 探测的半成品代码，但没有接入 xDS 转换链路。** `higress-group/istio@3a661d92` 的 `pkg/wasm/convert.go` 定义了 `wamrRuntime = "envoy.wasm.runtime.wamr"`、`wamrAotPrefix = "wamr-aot-"`、`wamrAot = "wamr-aot"`、`wamrAotMaxVersion = "2.1.0"` 和 `containsWamrAotInCustomSection()`；该函数只被 `convert_test.go` 引用，生产路径 `convertWasmConfigFromRemoteToLocal()` 没有调用它，也没有写 `vm.Runtime` / `vm.AllowPrecompiled`。因此 **pilot 需要补的是“检测到 AOT section 后透传 runtime + allow_precompiled”**，而不是从零实现 AOT 识别。
- **v2.1.9 现有镜像可以跑 WAMR AOT，关键在 wamrc 产物而不是 C API 符号。** 镜像内 WAMR 2.0.0 已带 `wasm_runtime_quick_invoke_c_api_native`。此前 `missing native symbol`/SIGSEGV 的根因是 wamrc 2.0.0 官方产物内置 WASI native 符号，把 `wasi_snapshot_preview1.*` 编译成 native-signature direct call，与 Envoy 侧 wasm-c-api lambda 绑定 ABI 不匹配（WAMR issue #4539 同类现象）。用去掉 WASI 内置符号的 wamrc（`wamrc-nowasi`）+ `--invoke-c-api-import` 编译、再追加 `wamr-aot` custom section，原镜像即可加载 AOT：`key-auth` 18 VM active / `crash_total=0`，`ai-statistics` 小请求 200。**无需为补 C API 重建镜像。** 社区官方 recipe 见 Higress 官方 WAMR 文章（`wamrc --invoke-c-api-import` → `append_aot_to_wasm.py` → `runtime: wamr` + `allow_precompiled: true`）。
- **但 WAMR 2.0.0 对 Go wasm（BigGo）大 Body 有硬伤。** 同一 `ai-statistics.wasm` 在 WAMR 下：请求体 ≤896KiB 正常 200；≥1MiB 时 Go 运行时堆增长触发 `memory.grow`，与 WAMR app heap（EMS）冲突，日志 `[GC_ERROR]Heap is corrupted, heap migrate failed`、`Error: app heap is corrupted ... export malloc/free`，随后 Go 运行时 `runtime: out of memory: cannot allocate 4194304-byte block (4030464 in use)`。**JIT 模式**下表现为可捕获 wasm trap（`Exception: unreachable`），请求 503、进程存活；**AOT 模式**下 Go fatal 路径在 AOT 生成的原生代码中触发宿主 SIGSEGV（gdb：`Thread 38 "wrk:worker_15" received signal SIGSEGV`，rip `0x401b4d76`，调用栈含 `runtime.fatalthrow`/`switchToCrashStack0`），整个 Envoy 进程 exit 139。5/10/20MiB 长上下文场景因此无法在存量 2.1.9 WAMR 上取得压测数据；升级 WAMR 2.4.4/2.4.5/2.4.6 已验证不能修复该冲突（见 12.11），需 patch WAMR/关闭 app heap 或改插件编译方式（导出 malloc/free、TinyGo，待验证）。
- **WAMR 解释器模式可用，但启动慢。** 同一镜像里把 runtime 设为 `envoy.wasm.runtime.wamr` 并加载普通 `.wasm`（不启用 AOT），`key-auth`/`bot-detect` 都能正常初始化并提供服务；但独立测试中 18 个 VM 的启动约 16.8–19.5 秒，V8 约 1.36 秒，对滚动重启和 HPA 扩容是明显代价。
- **压测目标：** 以 `ai-proxy` 和 `ai-statistics` 两个核心插件为对象，横向比较 **Wasm(V8) / WAMR AOT / golang-filter / ext_proc** 四种承载方式，重点观察线性内存不归还、GC 后 RSS 不回落、SSE/Body 累积、VM 重建和长连接代际滞留等病态 case。矩阵见 12.4。

### 12.2 v2.1.9 实测记录（Ubuntu 24.04 + Docker，standalone Envoy）

**测试对象**

- 镜像：`higress-registry.cn-hangzhou.cr.aliyuncs.com/higress/gateway:2.1.9`
- Envoy：`1.27.7`，版本字符串 SCM 为 `istio/proxy@ced6d816`
- 插件：`plugins/key-auth:2.0.0`（Go）、`plugins/bot-detect:2.0.0`（C++ 风格 wasm 模块）
- 节点：Ubuntu 24.04 测试机（`10.254.254.105`），Docker 运行；使用静态 bootstrap 配置直接启动镜像内的 `envoy`，未接 Higress 控制面 xDS

**配置切换点（Envoy 层）**

```yaml
# http_filters 中的 envoy.filters.http.wasm 片段
config:
  name: <plugin-name>
  root_id: <plugin-name>
  vm_config:
    runtime: envoy.wasm.runtime.wamr        # 原默认：envoy.wasm.runtime.v8（省略 runtime 时按编译顺序选 V8）
    code:
      local:
        filename: /path/plugin.aot.wasm     # AOT 产物：wasm + 追加的 AOT 自定义 section
    allow_precompiled: true                 # 允许从自定义 section 取预编译 AOT
```

**AOT 工具链与版本约束**

| 工具 | 结果 |
|---|---|
| `wamrc 2.4.6`（WAMR 2.4.6） | 追加后加载报 `AOT module load failed: unknown binary version`；AOT 文件头版本 `05`，与 2.0.0 运行时不兼容 |
| `wamrc 1.2.2`（WAMR 1.2.2） | 追加后加载报 `AOT module load failed: unexpect end`；AOT 文件头版本 `03`，布局与 2.0.0 不匹配 |
| `wamrc 2.0.0`（`--invoke-c-api-import`） | 与镜像内 WAMR-2.0.0 文件格式匹配，能进 AOT 加载路径；但当前镜像在实例化时崩溃或缺少 native symbol |
| 纯 `.aot` 文件（不追加进 wasm） | 被 proxy-wasm host 的 wasm 解析阶段拒绝：`Failed to parse corrupted Wasm module`。必须使用 `.aot.wasm`（wasm 模块 + 追加 section） |

`wamrc 2.0.0` 的 `--invoke-c-api-import` 在帮助信息里不一定显眼，但源码 `wamr-compiler/main.c` 中存在且实测被接受。追加脚本使用 WAMR 仓库 `test-tools/append-aot-to-wasm/append_aot_to_wasm.py`，生成的 custom section 名为 `wamr-aot`；镜像内 `proxy-wasm-cpp-host` 的 `getPrecompiledSectionName()` 返回的就是 `"wamr-aot"`，加载时按 `precompiled[0]` 读取 padding 长度并跳过 padding。

命令示例（与镜像内 WAMR-2.0.0 对应）：

```bash
wamrc --invoke-c-api-import -o plugin.aot plugin.wasm
python3 append_aot_to_wasm.py --aot plugin.aot --wasm plugin.wasm -o plugin.aot.wasm
```

**实测现象**

| 用例 | 运行时/文件 | 启动 | 运行时统计 | 结果 |
|---|---|---|---|---|
| V8 + 原始 wasm | `v8` + `key-auth.wasm` / `bot-detect.wasm` | ~1.36 s | `wasm.envoy.wasm.runtime.v8.active=18`、`created=19` | 正常启动并处理请求 |
| WAMR 解释器 + 原始 wasm | `wamr` + `key-auth.wasm` / `bot-detect.wasm` | ~16.8–19.5 s | `wasm.envoy.wasm.runtime.wamr.active=18`、`created=19` | 正常启动并处理请求；启动慢约一个数量级 |
| WAMR AOT + 追加 `.aot.wasm` | `wamr` + `key-auth-200.aot.wasm` / `bot-detect-200.aot.wasm`，`allow_precompiled: true` | 约 1–2 s 内退出 | 无 | Go 与 C++ 风格插件均 `139`（SIGSEGV）；`--concurrency 1` 仍复现；日志停在配置加载后、无 WAMR 错误行 |
| WAMR AOT + `--xip` | `wamr` + 间接模式 AOT | 启动报错退出 | 无 | 默认 size-level 报 `relocation truncated to fit R_X86_64_PC32 failed`；`--size-level=0` 仍 `139` |
| WAMR AOT + `--invoke-c-api-import --xip --size-level=0` | `wamr` + AOT | 启动报错退出 | 无 | `AOT module load failed: missing native symbol: wasm_runtime_quick_invoke_c_api` |

说明：`active=18` 是该测试机 CPU 下 Envoy 默认 worker 数，不代表生产固定值；数字用于对比 V8/WAMR 同环境差异。standalone 测试验证了运行时与 AOT 加载链路，不代表完整 Higress 控制面路径已跑通。

**AOT 根因与修复（结论更正，2026-12-21 晚）**

上表 AOT 失败行是使用「官方 wamrc 2.0.0 + 未打补丁 wasm」的旧结果。gdb 定位显示：`wasi_snapshot_preview1.*` 导入被编成 native-signature direct call（`func_ptrs[idx](exec_env, ...)`，`aot_emit_function.c`），而 Envoy 2.1.9 的 wasm-c-api host 绑定期望 `(env, wasm_val_vec_t*, wasm_val_vec_t*)`，ABI 不匹配导致 SIGSEGV；这是 WAMR issue #4539 的已知问题（`wamrc` 以 `BUILD_WAMR_LIBC_WASI=1` 构建、运行时 `LIBC_WASI=0`）。

修复步骤（stock 2.1.9 镜像无需重建）：

1. 使用不带 WASI 内置符号的 wamrc（本机将二进制内 `wasi_unstable` / `wasi_snapshot_preview1` 各改名 1 处得到 `wamrc-nowasi`），加 `--invoke-c-api-import` 编译；
2. `append_aot_to_wasm.py` 追加 `wamr-aot` custom section；
3. Envoy 配置 `runtime: envoy.wasm.runtime.wamr` + `allow_precompiled: true`。

修复后实测：`key-auth` 启动约 4s，`wasm.envoy.wasm.runtime.wamr.active=18`、`crash_total=0`；`ai-statistics` AOT 小请求 200。

**新阻塞：WAMR 2.0.0 + Go wasm 大 Body 崩溃**

- `ai-statistics.wasm`（Go wasm，6.3MB）在 AOT 下请求体 ≤896KiB 返回 200；1MiB 返回 200 后 Envoy 进程 SIGSEGV（exit 139），5MiB 同样。
- JIT 模式下同一请求触发 Go 运行时 fatal（`runtime: out of memory: cannot allocate 4194304-byte block (4030464 in use)` / `fatal error: unlock of unlocked lock`），WAMR 先报 `[GC_ERROR]Heap is corrupted, heap migrate failed` 和 `Error: app heap is corrupted ... export malloc/free`；JIT 把随后的 `unreachable` 捕获为 wasm trap，请求 503、进程存活。
- AOT 原因：Go fatal 路径（`runtime.fatalthrow` → `switchToCrashStack0`）在 AOT 生成的 x86-64 代码中访问无效地址，成为宿主 SIGSEGV；Envoy 2.1.9 的 AOT 路径未将其转换为 wasm exception，整个 worker 进程退出 139。gdb 证据：`Thread 38 "wrk:worker_15" received signal SIGSEGV`，rip `0x401b4d76`（AOT code 区），栈帧含 `runtime.fatalthrow`、`switchToCrashStack0`。
- 注意手工配置 Wasm filter 的 `root_id`：实测这批 Go plugin 需要 `root_id: ""` 才会执行插件回调；填 `root_id: key-auth` 等非空值时 VM 能创建但插件逻辑静默不生效（请求直接放行 200、无 wasm log），会污染 bench 结果。Higress 控制面下发配置时需保持一致的 root_id。
- `key-auth`（仅 header 鉴权）在 WAMR AOT 下可正常工作（缺 key 401、带 key 200），5/10/20MiB 大 Body 透传也 200、`crash_total=0`（见 12.8.2）；但 `bot-detect` 在 WAMR AOT 下 root context 初始化（re2 正则初始化）即触发 `Heap is corrupted, heap migrate failed` 并 exit 139，无需请求体。说明 WAMR 2.0.0 对“未导出 malloc/free 的 wasm”的崩溃门槛因插件初始化/内存增长而异。
- JIT 启动：6.3MB `ai-statistics.wasm` 编译/初始化跑满单核 >3.5 分钟仍未 ready，观测上也难以接受。

需要与 pilot 透传分开处理：patch WAMR app heap 与 Go runtime 线性内存冲突（单纯升级到 2.4.x 已验证无效，见 12.11）、或改用 TinyGo/导出 malloc/free 的插件构建（待验证）。

### 12.3 pilot 需要补齐的 runtime + allow_precompiled 透传

**现状证据**

- Higress v2.1.9 的 `WasmPlugin` 转换入口：`pkg/ingress/config/ingress_config.go:999` `convertIstioWasmPlugin()`，只映射 URL、SHA、插件配置、匹配规则、failStrategy 等；Higress `api/extensions/v1alpha1/wasmplugin.proto` 与 Istio `extensions/v1alpha1` WasmPlugin API 都没有 `runtime` / `allow_precompiled` 字段。
- Envoy Wasm 配置由 Higress Istio fork 生成：`pilot/pkg/networking/core/v1alpha3/extension/wasmplugin.go` 的 `toEnvoyHTTPFilter()` 使用 `ConfigDiscovery` 下发 Wasm 配置；真正组装 `Wasm` 的 `VmConfig` 不在该文件设置 runtime/allow_precompiled。
- `higress-group/istio@3a661d92` `pkg/wasm/convert.go` 已有：
  - 常量 `wamrRuntime`、`wamrAotPrefix`、`wamrAot`、`wamrAotMaxVersion = "2.1.0"`；
  - `containsWamrAotInCustomSection(wasmModulePath)`：用 wazero 解析 wasm 自定义 section，识别 `wamr-aot` 或 `wamr-aot-<version>`（version < 2.1.0）并返回 true；
  - 但该函数在非测试代码中未被调用，`convertWasmConfigFromRemoteToLocal()` 只做远程下载→本地文件路径改写和内部 env 清理。

**建议的改动（按侵入性从小到大）**

1. **自动探测 + 透传（推荐，复用现有 helper）**
   - 在 `pkg/wasm/convert.go::convertWasmConfigFromRemoteToLocal()` 拿到下载后的本地文件路径 `f` 后，调用 `containsWamrAotInCustomSection(f)`；
   - 命中时设置 `vm.Runtime = wamrRuntime`、`vm.AllowPrecompiled = true`；未命中保持默认（V8）行为；
   - 需要同时确认 Envoy proto 中 `VmConfig.AllowPrecompiled` 字段在 v2.1.9 对应 go-control-plane 版本可用（`envoy/extensions/wasm/v3/wasm.proto` 字段 5，当前依赖版本已有），以及 `Runtime` 字段写值不会被后续 marshal 丢弃；
   - 在 `containsWamrAotInCustomSection` 中补充 AOT 版本与运行时版本的一致性校验，避免把 wamr 2.4.x 的 AOT 当成可用；`wamrAotMaxVersion = "2.1.0"` 只覆盖旧上限，不能替代“运行时内置 WAMR 版本”的精确约束。
2. **显式配置字段（可控灰度，需改 CRD/API）**
   - 在 Higress `WasmPlugin` CRD / Istio fork API 中增加类似 `vmConfig.runtime`（`v8`/`wamr`）与 `vmConfig.allowPrecompiled` 字段，或先支持注解（例如 `higress.io/wasm-runtime: wamr`、`higress.io/wasm-allow-precompiled: "true"`）由 `convertIstioWasmPlugin()` 透传到 Istio 内部模型；
   - 好处：可以按插件/路由灰度，不被自动探测误判；代价：CRD schema、Console 表单、校验与文档都要同步更新；
   - 注意 `oci://` 插件制品路径由 pilot `pkg/wasm` 下载并改写为本地文件，AOT 制品仍应走同一路径（`.aot.wasm`），不要绕开缓存/校验。
3. **临时实验路径（不改控制面）**
   - 通过 EnvoyFilter 对目标 Wasm filter 的 `typed_config` 打补丁，覆盖 `vm_config.runtime` / `allow_precompiled` / `code.local.filename`，并将 `.aot.wasm` 挂载到网关 Pod（`global.volumeWasmPlugins: true` + hostPath `/opt/plugins`，见 `helm/core/templates/_pod.tpl`）；
   - 适合验证 WAMR AOT 行为；正式迁移仍应落在 pilot 透传，避免每个插件手工维护 EnvoyFilter，且注意 WasmPlugin CR 生成的 filter 名称/ECDS 时序需核对。

**构建/发布链路配套**

- 插件构建：`wasm → wamrc（与网关 Envoy 内置 WAMR 版本一致）→ .aot → append AOT custom section → .aot.wasm`；把 wamrc 版本固定到 CI 镜像，与 gateway 镜像的 WAMR 版本联动升级。
- 灰度：先按单个插件/路由打开 AOT，确认 Envoy 有 `wasm.envoy.wasm.runtime.wamr.*` 指标、无 `wasm_fail_stream`/crash/rebuild 异常，再扩大范围。
- **前置阻塞（更正）**：存量 2.1.9 镜像本身能加载 AOT（wamrc 去 WASI 符号 + `--invoke-c-api-import` 后已验证）；真正前置阻塞是 pilot 未透传 `runtime`/`allow_precompiled`，以及 WAMR 对 Go wasm ≥1MiB 请求体的崩溃（见 12.2）。新镜像不能替代 pilot 透传；单纯升级 WAMR 2.4.x 也无效（12.11），需要 patch WAMR app heap 布局或改插件/架构。

### 12.4 四方案 × 两插件压测矩阵

目标：用同一套流量模型，对比 `ai-proxy` 与 `ai-statistics` 在 **Wasm(V8) / WAMR AOT / golang-filter / ext_proc** 下的内存行为与病态 case，为“哪些能力留 Wasm、哪些转 Go filter、哪些下沉 ext_proc”提供数据。

| 维度 | Wasm (V8，现状) | WAMR AOT | golang-filter `.so` | ext_proc |
|---|---|---|---|---|
| 执行位置 | Envoy 进程内，每 worker 一个 V8 VM | Envoy 进程内，每 worker 一个 WAMR VM（执行 AOT） | Envoy 进程内，原生 Go | 独立进程，gRPC 回调 |
| `ai-proxy` 可行性 | 现状基线；支持 Provider 配置/协议转换/流式转换 | 同一 Wasm 编译产物换运行时；先解决 12.2 的 AOT 加载问题 | 整包重写成本高；只适合做某个狭窄 Provider/路径验证；共享 Envoy 进程 | 可承载 Body 转换/协议转换，但增加一跳与流控复杂度；要限制大 Body/缓冲 |
| `ai-statistics` 可行性 | 现状基线；route-scoped CR 导致 VM 数放大，SSE 累积是热点 | 同一插件换运行时；主要验证线性内存上限/GC 表现是否优于 V8，启动时间是否可接受 | 部分适合：进程内增量解析 SSE、原生 Go GC；需新增 filter 并重编网关镜像 | 最自然：只读观测下沉为独立服务，可增量解析 SSE/JSON；v2.1.9 Envoy 1.27 无 observability_mode，只能阻塞式；2.2.3+ 可评估 observability_mode |
| 典型内存病态 | 线性内存只扩不缩；100MB Body 缓冲；SSE 全量累积；O(n²) 拼接；每路由每 worker VM | 同样受线性内存“只扩不缩”约束；另加 AOT 加载/启动、native symbol 兼容风险 | Go GC 可回收，但仍在 Envoy 进程内，堆峰值/泄漏直接抬 Envoy RSS；需防全量 body | 进程隔离，可独立扩缩容/限流；需防 gRPC 队列堆积、SSE 每 chunk 往返放大延迟、观测模式误用阻塞业务 |
| 动态指标 | Wasm host 指标有限 | 同 Wasm | Envoy 指标配置期定义，动态标签受限 | 服务侧 Prometheus/OTel 指标自由 |
| 热更新与隔离 | WasmPlugin CR 热更新；VM 级失败仍在 Envoy 进程 | 同 Wasm | EnvoyFilter/镜像级更新，`.so` 不热替换 | 服务滚动更新，进程级隔离，可 fail-open |
| 主要验证问题 | 基线 RSS/线性内存曲线；长 SSE/大 Body/配置抖动 | AOT 是否真正降低 RSS、启动与 CPU 是否可接受；AOT crash/重建是否稳定 | 去掉 V8 后的 RSS、GC 后回落、SSE 解析峰值；是否可接受重编镜像 | 额外延迟 p99、吞吐上限、失败隔离；observability_mode 在 Envoy 1.36 的流控表现 |

**统一压测场景（建议按插件分别跑，再跑组合）**

1. **长 SSE**：100 并发，每条 4k token 回答，持续 30 分钟；观察 `ai-statistics` 线性内存/Go 堆、Envoy RSS、`ai-proxy` 流式转换内存、`wasm_fail_stream`。
2. **大 Body**：1 MB / 10 MB / 100 MB 非流式请求各若干（按业务上限裁剪）；观察 100 MB 缓冲、`[]byte→string` 复制、413/OOM/延迟。
3. **多路由放大**：50 个 AI Route，每个都有 route-scoped `ai-statistics`；观察 VM 数量/RSS 基线（Wasm 系列）与 Go filter/ext_proc 的对照。
4. **配置抖动**：频繁更新 AI Route/Provider/WasmPlugin 配置；观察 `created`、`rebuild_total`、旧代 VM 是否滞留、RSS 是否随配置更新持续抬升。
5. **空闲回落**：压测结束后静置 10–30 分钟，观察 RSS/working set 是否回落到基线；区分“峰值保留”与“真实泄漏”。
6. **启动与扩容**：模拟滚动重启/HPA；记录首请求就绪时间与冷启动 RSS（WAMR 解释器/AOT、Go filter、ext_proc 各自）。
7. **故障注入**：杀掉 ext_proc 服务、触发 Wasm trap/VM crash、让 Go filter 返回错误；验证 fail-open/fail-closed、503 比例、Envoy 是否存活。

**关键指标**

- 进程：container working set、RSS、`/memory`（Envoy heap）、`wasm.envoy.wasm.runtime.{v8,wamr}.active/created`、插件级 `memory_size`/`crash_total`/`rebuild_total`/`recover_error`、`wasm_fail_stream`；
- 请求：SSE 首 token/尾延迟 p99、普通请求 P99、413/429/503/5xx、ext_proc gRPC 延迟与失败数、队列长度；
- 业务：token 统计准确性、审计日志完整性、AI Route/Provider 配置生效一致性；
- 资源：CPU、网络（ext_proc 序列化/传输开销）、重启期间请求失败率。

**验收基线（建议，压测前可按 SLO 调整）**

- 全场景无因插件/运行时导致的 `wasm_fail_stream` 或 5xx；
- 空闲 10 分钟后 RSS 回落至基线附近（允许分配器保留少量页），不随压测轮次单调上涨；
- 长 SSE 下 `ai-statistics` 线性内存/Go 堆有上界，不随 token 数线性累积；
- `active` VM 数量与“插件 CR 数 × worker 数”同阶，`created` 不持续无界增长；
- ext_proc 故障时业务 5xx 不增加（只读观测 fail-open）；
- WAMR AOT 压测前先通过 AOT 加载/实例化 smoke test（12.2 阻塞项清零）。

### 12.5 后续拆分方向：Wasm 请求头开关 + ext_proc 后台观测服务

在最新稳定版本（优先包含 Envoy 1.36 / `observability_mode` 的 2.2.3+）上，把全局观测、审计、统计类插件按“是否在请求关键路径做决策”拆成两层：

1. **Wasm（或 golang-filter）侧：只做请求头路由/开关**
   - 仅读取请求头、少量元数据，完成路由、Provider 选择、采样/开关判定；不缓冲 Body，不累积 SSE，不做全量日志拼接；
   - 在 Wasm 中用轻量匹配（避免大配置/大正则），需要的动态逻辑可放 golang-filter；观测类开关如需热更新，优先 Wasm 路由规则，Go filter 则接受 EnvoyFilter/镜像发布节奏。
2. **ext_proc 后台服务：观测/审计/统计**
   - 承接 `ai-statistics`、审计日志、token/成本统计等只读解析工作；独立进程、独立扩缩容和内存限制；
   - 对请求只读转发/采样，设置队列上限与丢弃策略，失败 fail-open，避免阻塞网关主链路；
   - 高版本 Envoy 可评估 `observability_mode`（只观察、不参与响应，注意 flow control 仍有限制）；Envoy 1.27 只能阻塞式 `STREAMED`，高并发 SSE 需先压测 gRPC 往返成本，必要时对 chunk 合并/采样转发；
   - Body/SSE 解析做增量与上限保护（最大缓存、最大事件长度、单连接超时），不再把整段 `answer` 放在网关侧。
3. **golang-filter 的位置**
   - 适合：需要进程内低延迟上下文、Envoy 路由/cluster 信息、或原生 Go 并发/长连接的窄功能（如请求头开关的复杂判定、MCP 长连接）；
   - 定位为 Wasm 的补充；共享 Envoy 进程意味着内存/崩溃域不隔离，上线前必须设置 `memory limit` + Overload Manager 水位保护（例如高水位关闭 keep-alive、更高水位拒绝新请求）和 RSS 斜率监控；
   - 不适合整包替代 `ai-proxy`，仍按“功能拆分”迁移。

### 12.6 本节新增待核实项

- 在 v2.1.9 完整 Higress 控制面（controller + pilot + gateway）中，EnvoyFilter 或修改后的 pilot 能否稳定覆盖 WasmPlugin 生成的 Wasm filter；需核对 filter 名称、ECDS 下发时序和热更新行为。
- WAMR 2.0.0 的 app heap 与 Go wasm 冲突修复方式：升级 WAMR（2.4.x/更高）后 AOT 格式需匹配新 wamrc；或验证插件侧导出 malloc/free / TinyGo 编译能否规避 ≥1MiB 请求体崩溃。
- WAMR AOT 长上下文（5/10/20MiB）与长 SSE 压测数据：被 ≥1MiB 崩溃阻塞；仅小请求 smoke test 通过。
- ext_proc 在 2.2.3+ 的 `observability_mode` 与流控表现、以及 `ai-proxy` 迁移到 ext_proc 的延迟/吞吐代价；2.1.9 单独替换 Envoy 1.36 二进制的 xDS 兼容性仍需完整控制面验证（见 12.9）。

### 12.7 Ubuntu 节点 POC 实测结果（2026-12-21，ai-statistics / ai-proxy）

**环境与负载**

- 节点：Ubuntu 24.04，16 核，62G 内存；Docker + 镜像 `higress-registry.cn-hangzhou.cr.aliyuncs.com/higress/gateway:2.1.9`（Envoy 1.27.7），`--entrypoint envoy --network host` 独立运行；未带完整 Higress 控制面/pilot。默认 16 worker，Wasm 统计 `active=18`、`created=19`。
- 上游：本机 Python mock OpenAI SSE 服务（`/v1/chat/completions`，`text/event-stream`，chunked）。
- 统一负载：48 请求/轮 × 3 轮，并发 48；每条响应 1200 个 SSE chunk × 2048B（约 2.5MB/响应）；每轮后采样 Envoy 容器 cgroup v2 的 `anon`/`file`，轮次结束后静置 10s 再采样一次。
- 脚本与产物：远程 `/tmp/poc/`（`poc_runner.py`、`mock_llm.py`、`loadgen.py`、`extproc/`、`gofilter/`、`results/*.json`、`logs/`）。核心命令：

```bash
python3 /tmp/poc/poc_runner.py --cases v8_slim,v8_append,v8_aiproxy,extproc,gofilter \
  --rounds 3 --requests 48 --concurrency 48 --chunks 1200 --chunk-size 2048 --idle 10
```

**实测结果（Envoy 容器 cgroup anon，单位 MB）**

| 方案 / 用例 | listener ready / first HTTP | anon 基线(预热后) | 第 1 轮 | 第 2 轮 | 第 3 轮 | 静置 10s | 失败 | p50 / RPS（3 轮范围） |
|---|---|---:|---:|---:|---:|---:|---:|---|
| Wasm V8 + `ai-statistics` slim（仅请求头 `consumer`） | 606 / 618 ms | 332.5 | 407.1 | 417.7 | 421.3 | 421.3 | 0 | 1405–1425 ms / 28.6–29.5 |
| Wasm V8 + `ai-statistics` append（`question` + `answer` append） | 560 / 570 ms | 349.6 | 992.2 | 1120.6 | 1161.4 | 1161.4 | 0 | 2962–3152 ms / 12.1–12.9 |
| Wasm V8 + `ai-proxy`（OpenAI 自定义 URL 透传 mock） | 847 / 861 ms | 523.4 | 524.9 | 525.9 | 526.9 | 526.9 | 0 | 1318–1533 ms / 25.3–26.9 |
| `ext_proc`（Go 独立进程，响应体 STREAMED，只做字节计数） | 285 / 302 ms | 18.7 | 35.4 | 39.7 | 42.3 | 42.3 | 0 | 1340–1442 ms / 27.3–29.1 |
| `golang-filter` `.so`（进程内 Go，只做字节计数） | 283 / 292 ms | 20.6 | 34.7 | 35.5 | 35.8 | 35.8 | 0 | 1343–1430 ms / 27.2–27.9 |

**补充观测**

- `ai-statistics` append 是明确的内存病态源：同等负载下 anon 从 349.6MB 涨到 1161.4MB（+811.8MB），静置 10s 未回落；p50 延迟约为 slim 的 2.1 倍，RPS 约为 slim 的 43%。slim 配置增长 88.8MB 后趋稳，但静置同样未回落（V8 线性内存只扩不缩）。
- `ai-proxy` 在该透传场景（openai provider + `openaiCustomUrl` 指向 mock）下内存稳定：522–527MB，3 轮仅 +3.5MB；p50 约 1.3–1.5s。注意这是透传 mock 的 smoke/POC，不代表所有 Provider 协议转换路径。
- `ext_proc` 独立进程 RSS 25.5MB（HWM 33.9MB）；与 Envoy 容器合计约 42MB + 26MB ≈ 68MB。Envoy 侧建立 16 条 HTTP/2 连接（每 worker 一条）；145 个流全部 `upstream_rq_200`，无 timeout/reset。POC 服务端统计到 145 个 stream、29,567 个 response body 回调、173,131 个 `data:` 事件（理论 145×1201=174,145，约 99.4%；字节级计数存在跨帧拆分漏计，生产实现需按行缓冲解析）。
- `golang-filter` 进程内 POC 预热响应头 `x-poc-go-filter: on` 正确；Envoy 容器 anon 稳定在 35–36MB。gofilter/ext_proc 的 POC 都只做流式字节计数，未实现 `ai-statistics` 的 JSON/SSE 解析、token 统计与日志字段，因此其内存/延迟数据只证明“运行时与进程模型”差异，不等价于完整功能迁移后的开销。
- 失败注入（ext_proc fail-open）：停掉 ext_proc 服务后，同一 Envoy 配置连续 3 次请求均 `200 OK`，耗时 10–12ms，响应无 `x-poc-ext-proc` 头；`failure_mode_allow: true` 生效。注：48 并发冷启动时曾出现 1 次 503，定位为本机 Python mock 的 listen backlog（默认 5）不足而非 ext_proc；将 mock `request_queue_size` 调到 512 并放宽 `message_timeout` 到 5s 后，3 轮 0 失败。
- 文件页缓存：append 用例中容器 cgroup `file` 从 0.01MB 逐轮涨到 1.50 → 2.99 → 4.48MB（静置后 `inactive_file` 仍为 4.47MB），对应 access log 写入（每条约 32KB，answer 字段带 `[truncated]` 标记；POC 使用的 `ai-statistics` 2.0.3 wasm 与本地 2.1.9 源码默认 `value_length_limit=4000` 的差异待单独核对）。这类文件页缓存可回收，但不会自动归还节点；和 Wasm 匿名内存（`anon`，不可被 page cache 回收）是两类不同问题。
- WAMR 基线（2026-12-21 晚更正）：同一 `ai-statistics.wasm`（6.3MB）解释器/JIT 启动极慢：解释器 150s 内未就绪，JIT 跑满单核 >3.5 分钟仍未 ready；AOT（wamrc-nowasi + 追加 section）约 4s 就绪，小请求 200，但请求体 ≥1MiB 时 Go wasm 触发 WAMR app heap 损坏，AOT 致 Envoy SIGSEGV（139）、JIT trap 返回 503（详见 12.2）。pilot 仍未透传 `runtime`/`allow_precompiled`。因此 WAMR AOT/JIT 在 5/10/20MiB 长上下文下无压测数据，不能给出内存结论。
- Overload Manager 验证：`envoy.resource_monitors.fixed_heap` + `shrink_heap` / `disable_http_keepalive` / `stop_accepting_requests` 在 2.1.9 Envoy 1.27 上 `--mode validate` 通过（YAML 中 `threshold` 需写成 `value: 0.9` 的 `ThresholdTrigger` 消息）。在 V8 append 大流量测试中（`max_heap_size_bytes=512MB`），容器 anon 从 328.8MB 涨到 955.6MB，但 `overload.envoy.resource_monitors.fixed_heap.pressure=17`，三个 action 均 `active=0`、`shrink_count=0`，`server.memory_allocated≈59MB`。说明 `fixed_heap` 只覆盖 Envoy allocator 可见内存，覆盖不到 V8 Wasm 线性内存，不能作为唯一内存保护。

**结论边界与待验证**

- 已验证（verified）：S1 插件瘦身（去掉流式累积）对内存和吞吐的改善最大；V8 + 流式 append 存在单调增长且静置不回落的内存遗留；`ai-proxy` 透传场景 V8 基线稳定；`ext_proc` / `golang-filter` 在运行时层面将容器内存从数百 MB 降到数十 MB；ext_proc fail-open；Overload Manager `fixed_heap` 配置可用但不能感知 Wasm 线性内存。
- 未验证（unverified）：生产环境 10–30 分钟以上静置是否回落；30 分钟长稳；多路由 / 配置抖动下 `created` / `rebuild_total` 放大；100MB 大 Body 非流式（413/OOM）；ext_proc 实现完整 `ai-statistics` 语义后的 CPU/延迟；2.2.3+ `observability_mode`；Kubernetes 节点级 page cache 归还（`memory.reclaim` 仅回收可回收页，对 Wasm anon 无效）；`wasm...plugin.ai-statistics.memory_size` 在该镜像 stats 中未出现（仅有 `active/created/crash/rebuild/recover` 与 cgroup 指标）。
- 单机 mock 与压测脚本和 Envoy 共享 16 核，延迟/吞吐只适合同环境相对比较；所有 p50 在 1.3–1.5s 附近也说明本负载受 mock/压测端影响较大。

### 12.8 长上下文大 Body POC（5M/10M/20M，mock LLM，2026-12-21）

**请求体构造**

- 参考 Grok 风格的超长会话历史，生成 3 份 OpenAI chat 格式请求体，均严格命中目标字节数：
  - `/tmp/poc/bodies/longctx_5m.json`：5 MiB（5,242,880B），684 条消息，227 轮 user/assistant/tool 历史；
  - `/tmp/poc/bodies/longctx_10m.json`：10 MiB（10,485,760B），1,404 条消息，467 轮；
  - `/tmp/poc/bodies/longctx_20m.json`：20 MiB（20,971,520B），2,841 条消息，946 轮。
- 每份历史包含 system、多轮 user/assistant、大量 `tool` 结果与一段长 history-context filler，末尾为短 user 提问；内容为合成文本，不含真实会话/敏感数据。
- **上游 provider 全部是本机 mock LLM（127.0.0.1:19090）**：`ai-proxy` 配置为 `provider.type=openai` + `openaiCustomUrl=http://127.0.0.1:19090/v1`，请求不离开本机、不调用任何真实 LLM API；mock 已支持 Content-Length 与 `Transfer-Encoding: chunked` 请求体读取（ai-proxy 会移除 Content-Length 改走 chunked，未处理 chunked 时会在大 body 下出现 503/截断）。
- 负载：每轮 8 请求、并发 8、2 轮；响应保持很小（20 chunk × 256B）以隔离请求体因素；每轮后与静置 5s 采样 Envoy cgroup anon。`ext_proc` 使用 `request_body_mode: STREAMED`；`golang-filter` 增加 `DecodeData` 流式计数（均不缓冲整段 body）。

**Envoy 容器 cgroup anon（MB，基线 → R1 → R2 → 静置 5s）与 p50 延迟**

| Body | 方案 | anon 基线 | R1 | R2 | 静置 5s | 净增 | p50 R1/R2 | 失败 |
|---|---|---:|---:|---:|---:|---:|---|---:|
| 5 MiB | V8 ai-statistics slim | 335.5 | 409.0 | 461.7 | 461.7 | +126.2 | 55.4 / 48.4 ms | 0 |
| 5 MiB | V8 ai-statistics append | 341.0 | 483.0 | 568.0 | 568.0 | +227.0 | 73.3 / 64.4 ms | 0 |
| 5 MiB | V8 ai-proxy | 497.8 | 719.0 | 844.9 | 844.9 | +347.1 | 182.7 / 168.5 ms | 0 |
| 5 MiB | ext_proc（STREAMED req/resp） | 18.7 | 53.3 | 61.4 | 61.4 | +42.8 | 43.1 / 39.5 ms | 0 |
| 5 MiB | golang-filter | 20.6 | 43.1 | 51.7 | 51.8 | +31.2 | 36.9 / 43.1 ms | 0 |
| 10 MiB | V8 ai-statistics slim | 329.7 | 500.0 | 598.4 | 598.4 | +268.7 | 88.1 / 77.9 ms | 0 |
| 10 MiB | V8 ai-statistics append | 337.0 | 590.1 | 735.3 | 735.3 | +398.3 | 108.5 / 145.3 ms | 0 |
| 10 MiB | V8 ai-proxy | 492.2 | 985.4 | 1177.5 | 1177.5 | +685.3 | 346.0 / 356.7 ms | 0 |
| 10 MiB | ext_proc | 18.6 | 53.3 | 67.5 | 67.5 | +48.9 | 64.4 / 63.5 ms | 0 |
| 10 MiB | golang-filter | 20.4 | 41.2 | 47.4 | 47.4 | +26.9 | 64.4 / 49.2 ms | 0 |
| 20 MiB | V8 ai-statistics slim | 329.9 | 619.2 | 713.6 | 713.6 | +383.7 | 207.9 / 238.6 ms | 0 |
| 20 MiB | V8 ai-statistics append | 332.6 | 717.6 | 954.3 | 954.3 | +621.7 | 281.4 / 549.6 ms | 0 |
| 20 MiB | V8 ai-proxy | 523.6 | 1063.1 | 1920.4 | 1920.4 | +1396.8 | 1690.5 / 848.7 ms | 0 |
| 20 MiB | ext_proc | 18.3 | 55.0 | 70.6 | 70.6 | +52.3 | 126.8 / 127.9 ms | 0 |
| 20 MiB | golang-filter | 20.1 | 44.8 | 51.1 | 50.7 | +30.5 | 105.5 / 124.2 ms | 0 |

**观察**

- 大 Body 比长 SSE 更陡：即使 `ai-statistics` slim 只配请求头属性，插件仍注册 `ProcessRequestBody` 并设置默认 100MB buffer limit，20MiB 下 Envoy anon 也涨 +384MB 且静置不回落；append 为 +622MB。
- `ai-proxy` 放大最明显：20MiB、8 并发 × 2 轮就从 524MB 涨到 1920MB（+1.4GB，约为本次请求体总量 16×20MiB=320MiB 的 4.4 倍量级），p50 0.85–1.69s、RPS 4.6–5.1；符合 Wasm 内多次缓冲/JSON 解析/重写与线性内存只扩不缩的预期。
- `ext_proc`（请求/响应体均 STREAMED）与 `golang-filter`（DecodeData/EncodeData 流式计数）在 5/10/20MiB 下 Envoy anon 仅 47–71MB / 47–52MB，均 0 失败；ext_proc 独立进程 RSS 27.8 → 29.5 → 36.9MB（HWM 48.8 → 60.0 → 67.3MB），随 body 增大略有增长但无整段累积。`ext_proc` 的 `req_body_msgs` 随尺寸为 123/211/396。
- 本轮所有用例 0 失败；结果 JSON 已按尺寸保存到 `/tmp/poc/results_{5m,10m,20m}/`。
- 限制：单机 mock + 合成历史，8 并发 × 2 轮，未测 100MiB、生产多路由、长稳、OOM 及容器 memory limit 触发行为；ext_proc/golang-filter 仍只做流式计数，未做完整 JSON/token 语义。

#### 12.8.1 128 请求 / 8 并发 × 2 轮：p50 / p95 / p99 与内存（2026-12-21 补测）

参数：`--requests 128 --concurrency 8 --rounds 2 --chunks 20 --chunk-size 256`，每轮前 warmup；数据在 `/tmp/poc/results_128_{5m,10m,20m}/` 与 `run128_*.log`（`results_128_*/extproc.json` 为旧残留，使用 `extproc_stream`）。单位：延迟 ms，内存为 Envoy 容器 cgroup `anon` MB。

| Body | 方案 | anon 基线 | R1 anon | R2 anon | 静置 5s | p50 R1/R2 | p95 R1/R2 | p99 R1/R2 | 失败 |
|---|---|---:|---:|---:|---:|---|---|---|---:|
| 5 MiB | V8 ai-statistics slim | 338.6 | 654.4 | 655.8 | 655.8 | 45.3 / 32.2 | 80.7 / 83.7 | 98.5 / 107.3 | 0 |
| 5 MiB | V8 ai-statistics append | 355.7 | 756.0 | 757.7 | 757.7 | 45.4 / 42.3 | 102.4 / 93.9 | 110.9 / 105.2 | 0 |
| 5 MiB | V8 ai-proxy | 510.5 | 1017.0 | 1019.9 | 1019.9 | 161.4 / 161.3 | 507.1 / 416.4 | 559.4 / 536.6 | 0 |
| 5 MiB | ext_proc（STREAMED） | 18.7 | 74.8 | 78.9 | 78.9 | 42.8 / 43.2 | 53.1 / 51.8 | 63.4 / 56.4 | 0 |
| 5 MiB | golang-filter | 20.6 | 62.3 | 62.5 | 62.5 | 41.8 / 40.2 | 58.1 / 48.8 | 94.2 / 53.0 | 0 |
| 10 MiB | V8 ai-statistics slim | 318.7 | 717.6 | 717.8 | 717.8 | 57.6 / 58.1 | 122.2 / 145.5 | 150.4 / 197.4 | 0 |
| 10 MiB | V8 ai-statistics append | 342.5 | 1065.0 | 1016.9 | 1016.9 | 84.5 / 74.9 | 187.4 / 206.8 | 201.5 / 222.5 | 0 |
| 10 MiB | V8 ai-proxy | 511.7 | 1531.4 | 1530.6 | 1530.6 | 307.4 / 304.6 | 826.8 / 838.8 | 1070.7 / 987.9 | 0 |
| 10 MiB | ext_proc（STREAMED） | 18.7 | 81.9 | 84.9 | 84.9 | 75.7 / 74.5 | 91.3 / 88.6 | 95.1 / 92.9 | 0 |
| 10 MiB | golang-filter | 20.5 | 60.3 | 62.7 | 62.7 | 68.1 / 59.5 | 85.0 / 72.3 | 278.5 / 264.5 | 0 |
| 20 MiB | V8 ai-statistics slim | 319.8 | 1097.9 | 1098.0 | 1098.0 | 125.1 / 103.1 | 285.7 / 261.1 | 384.4 / 343.9 | 0 |
| 20 MiB | V8 ai-statistics append | 336.1 | 1743.9 | 1746.0 | 1746.0 | 147.3 / 145.4 | 406.3 / 365.3 | 503.5 / 431.1 | 0 |
| 20 MiB | V8 ai-proxy | 511.7 | 2636.0 | 2656.4 | 2656.4 | 609.4 / 578.5 | 1274.7 / 1490.1 | 1622.8 / 1703.3 | 0 |
| 20 MiB | ext_proc（STREAMED） | 18.7 | 88.9 | 89.7 | 89.7 | 135.2 / 132.8 | 160.3 / 155.9 | 170.2 / 173.9 | 0 |
| 20 MiB | golang-filter | 20.5 | 62.8 | 65.5 | 65.5 | 118.1 / 114.6 | 135.8 / 132.8 | 155.0 / 142.3 | 0 |

- 结论与 8 并发结果一致：20MiB 下 V8 `ai-proxy` 静置 anon 2.66GB（p99 1.62–1.70s），`ai-statistics` slim/append 1.10/1.75GB；ext_proc 仅 89.7MB、golang-filter 65.5MB，p99 均 ≤174ms。
- WAMR JIT/AOT 未纳入 128 轮：`ai-statistics` 在 WAMR 2.0.0 下 ≥1MiB 请求体即崩溃（见 12.2），5/10/20MiB 全部不可用。

#### 12.8.2 不处理 Body 的 header-only 插件：V8 vs WAMR AOT（2026-12-21 补测）

插件：`key-auth`（Go wasm，1.11MB，仅 `onHttpRequestHeaders` 鉴权；缺 key 返回 401、带 `apikey: test-key` 返回 200；`root_id: ""`）。配置指向 mock_llm `/v1/chat/completions`（20 chunks × 256B SSE），warmup 32 请求；3 轮 × 256 请求 / 16 并发；大 Body 为 5MiB(16 请求/4 并发)、20MiB(8 请求/4 并发) 透传。同一 `gateway:2.1.9` 镜像、同一配置，仅切换 `runtime` 与 wasm 产物。结果文件 `/tmp/poc/bench_keyauth_{v8,wamr_aot}.json`。

| 指标 | V8 | WAMR AOT | 差异 |
|---|---:|---:|---|
| 启动就绪（ready） | 414.5ms | 320.7ms | AOT 快 ~23% |
| 首请求耗时 | 15.6ms | 17.2ms | 接近 |
| 静置 anon（3 轮后） | 104.1MB | 34.8MB | **AOT 省 ~67%** |
| RPS（3 轮） | 770 / 751 / 748 | 659 / 531 / 657 | AOT 约 -18%（单轮抖动大） |
| p50（3 轮） | 19.9 / 21.0 / 20.9ms | 23.5 / 29.7 / 24.0ms | AOT 慢 ~8–15% |
| p95（3 轮） | 25.3 / 25.4 / 25.3ms | 30.0 / 37.4 / 29.3ms | AOT 慢 ~16–45% |
| p99（3 轮） | 27.3 / 27.1 / 26.9ms | 31.8 / 39.7 / 31.3ms | AOT 慢 ~14–32% |
| TTFB p50（3 轮） | 6.6 / 8.1 / 7.9ms | 9.5 / 13.8 / 10.1ms | AOT 慢 ~2–3ms |
| 20MiB 大 Body 透传 | 8/8 200，anon 111.4MB | 8/8 200，anon 50.4MB | 均 0 失败、crash_total=0 |
| 5MiB 大 Body 透传 | 16/16 200，anon 107.1MB | 16/16 200，anon 47.2MB | 同上 |

- 结论：**header-only 插件用 WAMR AOT 可稳定工作**，内存只有 V8 的约 1/3，启动更快；代价是 p50/p99 增加约 15–20%、吞吐略低（本机同机压测含 mock 与 loadgen，延迟绝对值只作相对参考）。即使 20MiB Body 透传（插件不读 Body），AOT 也只涨 ~15MB anon，不触发 Go 大 Body 崩溃。
- 对照：同为 header-only 的 `bot-detect`（852KB，初始化 re2 正则）在 WAMR AOT 下启动即 `Heap is corrupted, heap migrate failed` → exit 139，无法进入压测；V8 正常。说明 WAMR AOT 适用范围取决于插件初始化/运行期是否触发未导出 malloc/free 的 wasm `memory.grow`。
- 大 Body 20MiB 透传已补 32 请求/8 并发 × 2 轮的 p50/p95/p99 对比，见 12.11；V8 与 WAMR AOT 延迟同档，WAMR anon 更低。
- 测量注意：`root_id` 必须置空，否则插件逻辑静默不执行（见 12.2），会测成“空 Wasm filter”数据；本轮已先验证 401/200 行为后再压测。

### 12.9 2.1.9 单独升级 Envoy 启用 ext_proc `observability_mode` 的可行性（2026-12-21 实测）

**结论：技术上可做，最小改动是自定义 gateway 镜像只替换 `/usr/local/bin/envoy`（保持 2.1.9 controller/pilot/pilot-agent/CRD 不变），但属于非官方支持组合，xDS 兼容性必须灰度验证。**

**版本与二进制事实**

| 项 | gateway:2.1.9 | gateway:2.2.3 |
|---|---|---|
| Envoy | 1.27.7（`ced6d816`） | 1.36.4（`4735dd6b`） |
| pilot-agent | 1.19-dev | 1.27-dev |
| 启动脚本 | `higress-proxy-start.sh` → `pilot-agent $*` | 同（`exec` 差异） |
| bootstrap 模板 | `envoy_bootstrap_tmpl.json` / lite md5 `bd889d1e…` / `b6c344cc…` | 与 2.1.9 字节级相同 |
| WAMR runtime | 有 `envoy.wasm.runtime.wamr` | **无**（仅 `null`/`v8`） |
| ext_proc | 有 filter，但无 `observability_mode` | 有 filter，支持 `observability_mode` |
| 其他扩展 | 有 `envoy.filters.http.squash`、opencensus/dynamic_ot tracer、trie matcher | 无上述扩展；保留 `golang`、`wasm`(V8)、`metadata_exchange`、`custom_response` |

- `observability_mode` 自 Envoy 1.30 起提供。实测同一配置：1.27.7 `--mode validate` 报 `no such field: 'observability_mode'`；1.36.4 校验通过。
- pilot-agent 传给 Envoy 的常用参数（`--base-id --concurrency --drain-time-s --parent-shutdown-time-s --restart-epoch --service-cluster --service-node --config-path --log-level --component-log-level --local-address-ip-version --allow-unknown-static-fields`）在 1.27.7 与 1.36.4 均存在。
- **替换产物验证（镜像级）**：用 `FROM gateway:2.1.9` + `COPY envoy-136 /usr/local/bin/envoy` 构建自定义镜像，镜像内 `envoy --version` 为 1.36.4。同一份含 `observability_mode: true`（request/response body 均 `STREAMED`，ext_proc 后端 127.0.0.1:19091 不存在）的配置：原 2.1.9 镜像启动失败（`no such field: 'observability_mode'`）；替换后的镜像启动成功、`/config_dump` 出现 `observability_mode": true`，请求返回 **200，1.9ms**；同一镜像去掉 `observability_mode`（阻塞模式）返回 **500，1.9ms**。说明该 Envoy 产物可直接替换并启用观测模式（静态配置路径）。

**风险与注意**

- **xDS 兼容性未验证**：未在测试机跑完整 2.1.9 controller+pilot→Envoy 1.36 链路；Envoy 1.36 比 1.27 新 9 个 minor，需灰度检查 pilot 下发的 CDS/LDS/RDS/ECDS 是否被 1.36 拒收（NACK）、是否用到已移除字段；重点关注 tracing、ext_authz、自定义 filter 配置。
- **WAMR 丢失**：2.2.3 的 1.36.4 二进制未编 WAMR；如果依赖 2.1.9 手动 EnvoyFilter 的 WAMR AOT，不要直接用该二进制，需要重编 `higress-group/envoy` 的 envoy-1.36 并打开 WAMR（同时注意 12.2 的 Go wasm 大 Body 崩溃仍未修）。
- **squash / opencensus / dynamic_ot / trie_matcher**：2.1.9 Envoy 有、2.2.3 Envoy 无；2.1.9 控制面源码未生成 squash 配置，但若线上通过 EnvoyFilter 使用了这些扩展会启动失败，需先核对。
- 必须使用 Higress fork 的 Envoy 构建（保留 `envoy.filters.http.golang` 与 Istio metadata exchange 等），不能换 vanilla upstream Envoy。
- `observability_mode` 没有流控（Envoy #33319），仍需处理器侧限流、采样与超时；它也不能做鉴权/改写/拦截。

**落地步骤（若采用）**

1. 构建自定义镜像：`FROM gateway:2.1.9`，用 `gateway:2.2.3` 的 `/usr/local/bin/envoy`（或自行编译的 1.36.x Higress Envoy）替换 `/usr/local/bin/envoy`；保留 2.1.9 `pilot-agent` 与 bootstrap 模板。
2. 在 ext_proc 的 `typed_config` 中设置 `observability_mode: true`，其余 `processing_mode` 按要求配置；通过 EnvoyFilter 或后续控制面字段下发。
3. 灰度验证：检查 Envoy 启动日志无 unknown field/NACK；`/config_dump` 确认 filter 生效；压测确认无 ext_proc 后端时业务 200（send-and-go）且无内存/连接异常；准备回滚原镜像。
4. 若允许升级控制面，优先走官方 2.2.3+ 组合（见《Higress 2.2.3》文档），避免 2.1.9 pilot + Envoy 1.36 的未支持组合。

### 12.10 BigGo（Go 1.24 wasip1）大 Body 与 WAMR 兼容性社区方案调研（2026-12-21）

**机制确认（与社区文档一致）**

- WAMR 官方 `doc/memory_tune.md`：app heap 仅在模块**未导出 `malloc/free`**（AssemblyScript 为 `__new/__release`）且运行时无法识别 libc heap 时创建，位于模块线性内存内；文档明确建议“export malloc/free functions and disable app heap”，宿主改用 `wasm_runtime_module_malloc/free`。线性内存 grow 时 WAMR 需要迁移 app heap（`ems_kfc.c` 的 `heap migrate failed`）。
- 实测解析 2.1.9 插件导出段：`ai-statistics.wasm`（25 exports）、`key-auth.wasm`、`bot-detect.wasm`（各 41 exports）均**没有 `malloc`/`free`/`__heap_base`/`__data_end`**；WAMR 因此为它们创建 app heap。BigGo 运行时同时把同一线性内存当 Go heap 管理，请求体 ≥1MiB 触发 Go `memory.grow` 后与 WAMR app heap 冲突。
- Higress 2.1.6（`release-notes/2.1.6`，PR #2532）已把 Wasm Go 插件从 TinyGo 0.28/Go 1.20 迁移到 **原生 Go 1.24 `GOOS=wasip1`**（BigGo），2.1.9 插件均为 BigGo；官方文《Developing WASM Plugins with Go》也说明使用 Go 1.24 原生编译。旧 hgctl TinyGo 构建模板使用 `-gc=custom -tags='custommalloc nottinygc_finalizer'`（依赖 wasi-libc malloc 语义，与 WAMR 推荐的 libc heap 路径更接近），但 2.1.6 后官方不再用 TinyGo。
- Higress 官方 WAMR AOT 文章（2024-04）的 WAMR/`wamrc --invoke-c-api-import` recipe 面向 C++/Rust 类插件；2.2.3 的 gateway Envoy 1.36.4 镜像只编了 V8/null，未编 WAMR（见 12.9）。

**社区可落地的处理方案（按推荐顺序）**

| 方案 | 做法 | 适用/已验证程度 | 风险 |
|---|---|---|---|
| A. 拆分 Body 处理（推荐） | Wasm 只做 header-only（auth/bot/路由标记）；Body 计数/改写/观测交给 ext_proc（STREAMED）或 golang-filter；或保留 V8 slim 并限 buffer | 已验证：ext_proc 20MiB anon 89.7MB/p99≤174ms、golang-filter 65.5MB/p99≤155ms；header-only key-auth WAMR AOT 20MiB 透传 200/crash=0 | 需要改写插件/路由，非零迁移成本 |
| B. BigGo 插件留在 V8 + 限制缓冲 | 不切 WAMR；用 `SetRequestBodyBufferLimit/SetResponseBodyBufferLimit`（ai-proxy/ai-statistics 的 `defaultMaxBodyBytes`）限制单请求缓存；拆 slim；滚动替换释放线性内存 | V8 在 5/10/20MiB 均无崩溃；但 20MiB ai-proxy anon 达 2.6GB | 线性内存只增不减；靠限制+重启治理 |
| C. 让模块导出 `malloc/free` 走 libc heap | C/C++/Rust wasi-sdk/emsdk 加 `-Wl,--export=malloc -Wl,--export=free`；AS 加 `--exportRuntime`；Go 可评估旧 TinyGo `custommalloc/nottinygc` 或 Go 1.24 `//go:wasmexport malloc/free` 包装；或在自建 Envoy/WAMR 构建里关闭/置零 app heap | WAMR 官方文档推荐；社区无现成 Higress BigGo 补丁，需自测 | Go GC/allocator 与 WAMR C ABI 语义不同；自定义构建需回归 |
| D. 升级 WAMR / 换运行时 | 把镜像内 WAMR 2.0.0 升到 2.4.x（2.4.5 修 CVE-2026-54912）并重编 wamrc/AOT；或在 Envoy 编 Wasmtime（Envoy 支持 `envoy.wasm.runtime.wasmtime`） | **已验证升级无效（12.11）**：WAMR 2.4.4/2.4.5/2.4.6 源码与 iwasm 复现仍 `Heap is corrupted, heap migrate failed`（Go wasip1 未导出 `malloc/free/__heap_base/__data_end`，app heap 仍插入线性内存）；Higress 2.1.10/2.1.11 仍 Envoy 1.27.7 + 旧 WAMR，2.2.x 未编 WAMR；上游 `envoyproxy/envoy:1.37.11` 也未编入 WAMR 扩展 | 新镜像+协议/构建链改造；版本强绑定；升级仅解决 CVE，不解决 BigGo 大 Body |
| E. 插件构建/配置规避 | 避免在 WAMR 插件里分配大对象/正则初始化（bot-detect re2 初始化即崩）；不注册 `ProcessRequestBody/ResponseBody`；控制体量 | 部分验证：key-auth 正常，bot-detect 启动崩，ai-statistics ≥1MiB 崩 | 治标；body 功能受限 |
| F. 缩减/替换 BigGo | 用 TinyGo（proxy-wasm-go-sdk 已迁移/重建 to `GOOS=wasip1`，tetratelabs 旧库声明不支持官方 Go 编译器）或 Rust/C++ 重写高频大 Body 插件 | 社区有实践；TinyGo 也有 malloc/gc 性能与崩溃报告（proxy-wasm-go-sdk issue #450） | 重写成本；TinyGo 生态维护变化 |

**参考来源**

- WAMR memory tuning：`https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/main/doc/memory_tune.md`；WAMR heaps blog：`https://bytecodealliance.github.io/wamr.dev/blog/understand-the-wamr-heaps/`
- WAMR issue #4539（wamrc WASI 符号 ABI 不匹配）：`https://github.com/wasm-micro-runtime/wasm-micro-runtime/issues/4539`
- Higress 2.1.6 release notes（TinyGo→Go 1.24，PR #2532）；Higress 文档《Developing WASM Plugins with Go》`https://higress.ai/en/docs/latest/user/wasm-go/`
- Higress 官方 WAMR 文章：`https://www.alibabacloud.com/blog/higresss-new-wasm-runtime-greatly-improves-performance_601025`
- proxy-wasm-go-sdk issue #450（TinyGo malloc/gc 性能与崩溃）：`https://github.com/tetratelabs/proxy-wasm-go-sdk/issues/450`；SDK 说明：`https://pkg.go.dev/github.com/tetratelabs/proxy-wasm-go-sdk`
- Envoy wasm runtime 文档（v8/wamr/wasmtime/null）：`https://www.envoyproxy.io/docs/envoy/latest/configuration/other_features/wasm`

**对本项目的结论**

1. `ai-statistics`/`ai-proxy` 这类要读 Body 的 BigGo 插件，在 2.1.9 WAMR 2.0.0 上不可用：走 V8 + buffer 限制，或把 Body 逻辑迁到 ext_proc/golang-filter（已在 12.8 验证内存与延迟优势）。
2. WAMR AOT 目前只适合简单 header-only 插件（`key-auth` 实测 anon 34.8MB vs V8 104MB、p99 约慢 15–20%、大 Body 透传安全）；插件初始化若触发 `memory.grow`（如 bot-detect 的 re2 初始化）会直接崩，不能按“不看 Body 就不会崩”外推。
3. 要让 BigGo Body 插件 + WAMR 真正可用：升级 WAMR 2.4.x 已验证无效（12.11）；优先验证“导出 malloc/free / 关闭 app heap”（或 patch WAMR 识别无 `__heap_base` 的 Go 模块）后重测 1MiB/5MiB/20MiB 门槛；同时仍需 pilot 透传 `runtime`/`allow_precompiled`（12.3）。

### 12.11 WAMR 升级验证（2.4.4 / 2.4.5 / 2.4.6）与 key-auth 大 Body 两运行时对比（2026-12-21 补测）

**结论：单独升级 WAMR 不能解决 BigGo（Go wasip1）插件的 ≥1MiB 崩溃。** 根因是 WAMR 的 app heap 布局与 Go 运行时线性内存管理冲突；核对源码与最小复现确认 WAMR 2.4.4/2.4.5/2.4.6 未改这条路径。因此“升级 WAMR 后再做读 Body 插件的 5/10/20MiB 两运行时对比”不成立；仅 header-only 的 `key-auth` 能在两个运行时下完成大 Body 对比（下方已补 p95/p99）。

**升级尝试与可用镜像**

| 镜像/产物 | Envoy / WAMR | 结果 |
|---|---|---|
| `gateway:2.1.9`（stock） | Envoy 1.27.7 / WAMR 2.0.0 | AOT 可跑（`wamrc-nowasi` + `--invoke-c-api-import`）；`ai-statistics` ≥1MiB 崩 |
| `gateway:2.1.10`、`gateway:2.1.11` | Envoy 1.27.7 / 旧 WAMR（仍为 2.0.0 链） | 2.1.11 二进制用 wamrc 2.4.4 产物加载报 `AOT module load failed: unknown binary version`，未升级 WAMR |
| `gateway:2.2.3` / `gateway:2.2.8` | Envoy 1.36.4 / 1.36.12，无 WAMR | 只有 `null`/`v8`，不能用 |
| `envoyproxy/envoy:v1.36.4`（上游） | Envoy 1.36.4 / 依赖 WAMR 2.2.0 | 二进制含 runtime 名称字符串，但加载报 `Failed to create Wasm VM using envoy.wasm.runtime.wamr runtime. Envoy was compiled without support for it` |
| `envoyproxy/envoy:v1.37.11`（上游） | Envoy 1.37.11 / 依赖 WAMR 2.4.4 | 同样未编入 WAMR 扩展 |
| 自编 Envoy 1.27.7 + WAMR 2.4.x | — | 真实 Envoy 验证唯一路径；需 Bazel 重编 Higress fork Envoy，本机仅剩 ~14G 磁盘，未执行 |

- 结论：现成 Higress/上游镜像都无法直接提供 WAMR 2.4.x；要在真实 Envoy 验证升级，必须重编 Envoy（或在 Envoy 中改编/启用 WAMR 扩展）。

**运行时级最小复现（iwasm 2.0.0 / 2.4.5 / 2.4.6）**

测试模块：同机 `golang:1.26-alpine` 编译的最小 Go wasip1 程序 `/tmp/gotest/alloc.wasm`（连续分配 48 × 256KiB，触发 Go `memory.grow`），解析其导出/内存：

```
exports: [(0, '_start', 1439), (2, 'memory', 0)]   # 无 malloc/free/__heap_base/__data_end
memory: initial_pages=38 max_pages=None
```

- iwasm 以 `WAMR_DISABLE_HW_BOUND_CHECK=1` 构建（与 Envoy 触发 `mem_allocator_migrate` 的构建一致；默认 HW bound check 下 grow 走 mprotect 不迁移，会静默掩盖损坏）。
- 2.4.6 `--heap-size=1048576` 时布局日志：`page bytes: 65536, init pages: 54, max pages: 65536`、`heap offset: 2490368, heap size: 1047552` —— 原 38 页（2490368B）是 Go 初始内存末尾，WAMR 把 app heap 放在 `[38,53)` 页并把 `memory.size` 扩到 54 页；Go 运行时随后向同一线性内存追加堆并覆盖 app heap。2.0.0/2.4.5 同逻辑。

| 运行时 | 模式 | `--heap-size=64KiB` | `--heap-size=1MiB` | `--heap-size=0` |
|---|---|---|---|---|
| WAMR 2.0.0 | interp（fast interp） | rc=2：`[GC_ERROR]Heap is corrupted, heap migrate failed.` + Go `fatal error: out of memory` | 同左 | rc=0，`done total=12 MiB` |
| WAMR 2.4.5 | interp | 同左 | 同左 | rc=0 |
| WAMR 2.4.6（最新） | interp | 同左 | 同左 | rc=0 |
| WAMR 2.4.6 | AOT（wamrc 2.4.6） | rc=139（SIGSEGV） | rc=139 | heap=0 仍 139，说明该最小 iwasm AOT harness 自身还有与 app heap 无关的问题（2.0.0 AOT 同样如此）；本表 AOT 行仅作冒烟参考，app heap 结论以 interp 行为与源码为准 |

源码核对（2.4.4 GitHub 源码 + 2.4.5/2.4.6 本地源码）：

- `wasm_loader.c` 只有在模块**同时导出** `__data_end` 与 `__heap_base` 时才会设置 `aux_heap_base_global_index`；Go 1.26 wasip1 均未导出，因此 `aux_heap_base_global_index == -1`。
- `wasm_runtime.c` / `aot_runtime.c`（2.4.4/2.4.5/2.4.6）均仍是 `else` 分支「Insert app heap before new page」：`heap_offset = num_bytes_per_page * init_page_count`，并把 `inc_page_count` 加到初始页数；仅当模块导出 `malloc/free` 时才把 `heap_size` 置 0。`ems_kfc.c` 的 `gc_migrate` 校验逻辑无变化。
- WAMR 2.4.5/2.4.6 release notes 为 AOT 边界/CVE 修复，没有 Go 或 app heap 布局相关修复。**升级到 2.4.x 后，BigGo 插件的大 Body 崩溃仍会复现；升级 WAMR 的收益主要是 CVE 修复（如 2.4.5 的 CVE-2026-54912），不是解除本项目的 WAMR 大 Body 阻塞。**

**修复方向（按改动层级）**

1. 插件层：导出 `malloc/free`（或旧 TinyGo 的 libc malloc 路径），让 WAMR 走 guest allocator 并禁用 app heap；Go 1.24+ 可评估 `//go:wasmexport malloc/free` 包装，但需验证 host 在 guest 回调内重入调用 guest allocator 的安全性。
2. WAMR/Envoy 层：重编 Envoy + WAMR 2.4.x，并 patch WAMR 识别无 `__heap_base` 的 Go 模块（禁止 app heap 或放到 Go 不可见区域）；或改用 Envoy 的 Wasmtime runtime（需重编并适配 ABI）。
3. 架构层（当前推荐）：读 Body 的 `ai-statistics`/`ai-proxy` 留在 V8 并限 buffer，Body 观测/统计走 ext_proc（STREAMED）或 golang-filter；WAMR 只承载 header-only 插件。

**key-auth 大 Body 两运行时补测（stock 2.1.9，V8 vs WAMR 2.0.0 AOT）**

同一 `gateway:2.1.9` 镜像、同一 `key-auth` 配置（`root_id: ""`，携带 `apikey: test-key`），每个尺寸 32 请求 / 8 并发 × 2 轮，请求体为 `/tmp/poc/bodies/longctx_{5m,10m,20m}.json`，响应 20 chunk × 256B；结果 `/tmp/poc/bench_big.log`、`/tmp/poc/bench_keyauth_big_{v8,wamr_aot}.json`。

| Body | 运行时 | anon 起点→结束 (MB) | RPS R1/R2 | p50 R1/R2 (ms) | p95 R1/R2 (ms) | p99 R1/R2 (ms) | 失败 |
|---|---|---:|---|---|---|---|---:|
| 5 MiB | V8 | 105.5 → 112.1 | 228.5 / 141.6 | 33.8 / 30.0 | 38.9 / 36.5 | 41.5 / 211.2（R2 单点抖动） | 0 |
| 5 MiB | WAMR AOT | 32.6 → 56.7 | 219.0 / 200.4 | 36.7 / 38.0 | 40.7 / 45.3 | 42.5 / 53.6 | 0 |
| 10 MiB | V8 | 112.1 → 115.2 | 134.9 / 133.8 | 58.3 / 57.6 | 63.8 / 67.9 | 68.3 / 70.7 | 0 |
| 10 MiB | WAMR AOT | 56.7 → 63.1 | 132.6 / 135.5 | 57.4 / 57.0 | 69.2 / 64.4 | 73.5 / 65.6 | 0 |
| 20 MiB | V8 | 115.2 → 117.6 | 77.2 / 71.6 | 104.4 / 109.5 | 110.4 / 125.3 | 120.0 / 133.7 | 0 |
| 20 MiB | WAMR AOT | 63.1 → 64.0 | 71.0 / 72.7 | 111.2 / 110.3 | 123.6 / 122.3 | 126.7 / 124.5 | 0 |

- ready：V8 172.3ms，WAMR AOT 76.9ms（本次启动）；三个尺寸均 32/32 返回 200。
- 结论：header-only 插件在大 Body 下两运行时延迟基本同档（20MiB p50 约 105–111ms、p95 约 110–125ms，差异在 10% 内，明显小于 12.8.2 小请求下的 ~15–20% 波动），WAMR anon 仍更低（20MiB 后 64.0MB vs 117.6MB）。但该对比只说明“不读 Body 的插件可用”；`ai-statistics` 这类读 Body 插件在 WAMR 下仍无 5/10/20MiB 数据，升级 2.4.x 也未改变。

---

## 13. Envoy 社区内存治理方案收益矩阵与分场景推荐（2026-12-21 补充）

第 12.4 节定义了 WAMR AOT / golang-filter / ext_proc / Wasm(V8) 的横向压测矩阵。本节把 **Envoy / Istio 社区常用的内存治理与保护机制**一并纳入候选方案，用统一的收益矩阵评估，并给出先验推荐；标注“待压测”的评分在拿到真实数据后校准。

### 13.1 候选方案清单（含社区最佳实践）

| 编号 | 方案 | 作用层次 | 关键做法 | 主要局限 |
|---|---|---|---|---|
| S1 | **插件逻辑瘦身 + 作用域收敛** | 插件/配置 | 删除 `ai-statistics` 流式 `answer` 等大体累积属性；请求/响应体上限保护；避免整包 Body 转 string 与全量 Debug 日志；避免每个 AI Route 建一个 route-scoped 插件；能用全局插件 + header/路由条件就不按路由复制 | 需要改插件配置/代码；治标但收益最大、最可控 |
| S2 | **升级 Higress 2.2.x + VM 重建阈值** | 版本/运行时 | 2.2.0+ 提供 `WithRebuildMaxMemBytes(200MB)` 替代 2.1.9 的 `WithRebuildAfterRequests(1000)`；持续合入 VM 回收/共享队列修复；新版可使用 ext_proc `observability_mode`（Envoy 1.36） | 升级需回归；重建会中断长流；200MB × worker 数 × 插件数仍是上限 |
| S3 | **WAMR AOT 运行时** | 运行时 | pilot 透传 `vm_config.runtime=envoy.wasm.runtime.wamr` + `allow_precompiled=true`；wamrc 与镜像内 WAMR 版本严格匹配；插件构建链产出 `.aot.wasm` | 2.1.9 镜像可加载 AOT（需去 WASI 符号的 wamrc + `--invoke-c-api-import`），但 WAMR 2.0.0 下 Go wasm 请求体 ≥1MiB 时 app heap 损坏：AOT 致 Envoy SIGSEGV 139、JIT 返回 503（见 12.2）；2.2.3 Envoy 未编 WAMR |
| S4 | **golang-filter `.so`** | 进程内替代 | 用原生 Go 写轻量 filter（请求头开关、MCP 长连接、特定上游选择等），走 Envoy 原生 Go filter，避开 V8 线性内存和每 CR 每 worker VM 放大 | 共享 Envoy 进程，Go 堆泄漏直接推高 Envoy RSS；需重编网关镜像、EnvoyFilter 下发、无 WasmPlugin 热更新 |
| S5 | **ext_proc 外置观测/统计/审计服务** | 独立进程 | 只读观测下沉到独立 Go 服务，增量解析 SSE/JSON，独立扩缩容与内存限制；高版本 Envoy 用 `observability_mode`，低版本用采样/合并 chunk + 严格超时与队列上限 | 2.1.9 Envoy 1.27 无 `observability_mode`，阻塞式 ext_proc 增加每 chunk 往返延迟；需新增服务、HA 与 gRPC 流控 |
| S6 | **Envoy Overload Manager + 资源保护** | 进程/连接保护 | 配置 heap / 连接数等 resource monitor，触发 `shrink_heap`、`disable_http_keepalive`、`stop_accepting_requests`；结合容器 memory limit、connection/stream 上限，防止单 Pod 拖垮节点 | 是“防 OOM/防扩散”的保险丝，不归还已占用的 Wasm 线性内存；`fixed_heap` 未必覆盖 Wasm 线性内存/外部分配，需验证 |
| S7 | **连接与缓冲护栏** | Envoy 配置 | `per_connection_buffer_limit_bytes`、HCM/route `stream_idle_timeout`、`max_stream_duration`、`max_request_headers_kb`、上游 circuit breakers（max_connections/pending/requests/retries）、HTTP/2 `max_concurrent_streams`；对长 SSE 设最大连接时长与并发上限，避免旧代 VM 被长连接长期钉住 | 过严会伤害长 SSE 业务；需按业务 SLO 调参 |
| S8 | **运行时修补/插件 SDK 升级** | 代码/工具链 | 升级 TinyGo / proxy-wasm-go-sdk 获取 GC 修复；规范清理全局 map/slice；控制大 Body/SSE 缓冲；高吞吐核心插件评估 Rust/C++ 重写；用 `strings.Builder` 等避免 O(n²) 拼接 | 需要研发投入和回归；不能解决线性内存“只扩不缩”的物理限制 |
| S9 | **进程/池隔离 + 内存兜底回收** | 部署/运维 | 重观测插件单独一套 gateway 部署/节点池（或独立 process 外置）；Pod memory limit；cgroup `memory.high`/`memory.reclaim` 只回收文件页；基于 RSS 斜率与 active/created 指标分批滚动重启（preStop 排空长连接） | cgroup/page cache 回收对 Wasm 匿名内存无效；滚动重启只能止血，且中断长连接；分池增加资源成本 |
| S10 | **共享 VM / 降低 worker 数 / 配置减重** | 运行时配置 | 同构插件尽量共享 VM（核对 `vm_id`/共享机制）；降低 Envoy `--concurrency` 减少每 worker 一份 VM（换取吞吐）；精简插件配置体积和匹配规则数量；关闭不必要的 o11y 文件日志缓冲 | 降 worker 影响吞吐；共享 VM 需确认 Higress/Envoy 版本行为；大配置在每 VM 的复制放大仍存在 |

**社区来源与适用性说明**

- **Overload Manager**：Envoy 官方文档推荐用 overload manager 在资源高水位主动降级（`shrink_heap`、`disable_http_keepalive`、`stop_accepting_requests`），Istio 生态也常通过 bootstrap/EnvoyFilter 注入；Higress chart 支持 `ISTIO_BOOTSTRAP_OVERRIDE` 自定义 bootstrap，可在测试环境验证 `overload_manager` 配置是否被 1.27 接受。
- **连接/缓冲护栏**：Envoy 社区长期建议显式设置 `per_connection_buffer_limit_bytes`、circuit breakers、stream idle timeout 与 HTTP/2 并发上限，防止慢连接和大 Body 把内存打高；具体数值需压测确定。
- **VM 重建与 SDK**：Higress 社区在 2.2.x 将按请求数重建改为按内存阈值重建；上游 issue（#5563、#2733、#5349 等）指向插件 SSE 累积与字符串拼接、长连接持有旧 VM 等问题，对应 S1/S8/S2。
- **运行时分流**：WAMR AOT 是第 12 节的实测项；golang-filter 与 ext_proc 分别对应第 4、5 节的进程内/进程外替代路线。
- **需在 2.1.9 实测确认**：`overload_manager` 在 1.27 镜像中的可用 resource monitor/action 名称、`fixed_heap` 对 Wasm 内存的覆盖程度、`ISTIO_BOOTSTRAP_OVERRIDE` 注入方式；`vm_id` 共享行为；降 `--concurrency` 对 P99 吞吐的影响。

### 13.2 收益矩阵（先验评分，压测后校准）

评分定义：**5 = 收益/匹配度最高，1 = 最低**；“2.1.9 可落地”按“无需改网关镜像/控制面”为“直接”，需要配置/插件升级为“配置级”，需要改代码/重编镜像为“改造级”，当前实测阻塞为“阻塞”。

| 方案 | 内存遗留治理收益 | 长 SSE 病态 | 大 Body 病态 | 请求延迟影响（5=最小） | 2.1.9 可落地 | 改造/运维成本（5=最低） | 主要风险 |
|---|---:|---:|---:|---:|---|---:|---|
| S1 插件瘦身 + 作用域收敛 | 5 | 5 | 4 | 5 | 直接/配置级 | 5 | 需要改插件配置，功能字段取舍需业务确认 |
| S2 升级 2.2.x + VM 重建阈值 | 4 | 4 | 3 | 4 | 配置级（升级） | 4 | 重建中断长流；200MB 阈值仍放大；升级回归 |
| S3 WAMR AOT | 5（预估） | 4（预估） | 3（预估） | 4（待测） | **阻塞**（需 pilot 透传 + patch WAMR app heap/Go 兼容） | 2 | Go wasm 未导出 malloc/free/`__heap_base`，≥1MiB 崩（AOT 致 Envoy 139，JIT 503）；升级 WAMR 2.4.4/2.4.5/2.4.6 已验证无效（12.11）；JIT 启动 >3.5 分钟；wamrc 版本强绑定；线性内存仍只扩不缩 |
| S4 golang-filter `.so` | 3 | 4 | 3 | 5 | 改造级（重编镜像） | 2 | 共享 Envoy 进程，Go 堆峰值/泄漏直接抬 RSS；不热更新；不适合整包 ai-proxy |
| S5 ext_proc 观测/统计/审计 | 5（对观测插件） | 4 | 4 | 2（2.1.9 阻塞式）/ 4（2.2.3+ observability_mode） | 改造级（2.1.9 高代价） | 3 | 多一跳延迟/吞吐；gRPC 队列与超时治理；1.27 无 observability_mode |
| S6 Overload Manager + 资源保护 | 2（保险丝，不回收） | 3 | 3 | 4 | 配置级（需验证） | 4 | 只能防止 OOM 扩散；`fixed_heap` 未必覆盖 Wasm 线性内存；误触发会降级 |
| S7 连接/缓冲护栏 | 3 | 4 | 4 | 3 | 配置级 | 4 | 阈值过严影响长 SSE 业务；需按路由精细调参 |
| S8 SDK/运行时修补 + Rust 重写 | 4 | 4 | 4 | 5 | 改造级 | 3 | 研发周期与回归成本；线性内存不收缩物理规律不变 |
| S9 分池隔离 + 内存兜底回收/滚动重启 | 3 | 3 | 2 | 3 | 直接/运维级 | 3 | 不解决泄漏本身；重启中断连接；分池增加资源成本；page cache 回收对匿名内存无效 |
| S10 共享 VM / 降 worker / 配置减重 | 3 | 3 | 2 | 2（降 worker 影响吞吐） | 配置级/需验证 | 4 | 降 worker 影响吞吐；共享 VM 行为与版本相关；减少 VM 副本但不解决单 VM 泄漏 |

**评分结论（先验）**

1. **单项收益最高且最容易落地的是 S1 + S2**：先把“大 Body / SSE 累积 / 每路由重复 VM”这三个乘法项降下来，再升级到 2.2.x 获得按内存阈值重建和回收修复。
2. **S3 WAMR AOT 是潜力项，不是当前可交付项**：根因已澄清（不是缺 C API 符号，而是 wamrc WASI 符号 ABI + WAMR app heap 与 Go wasm 大 Body 冲突；升级 WAMR 2.4.4/2.4.5/2.4.6 无效，见 12.11），当前被 ≥1MiB 请求体崩溃和 JIT/AOT 启动开销卡住，必须通过 patch/构建链改造 + bench 证明“RSS/长 SSE/大 Body 下降 + 延迟/启动不退化”后才推荐。
3. **S5 ext_proc 是 `ai-statistics` 类只读观测的长期最优解**，但 2.1.9（Envoy 1.27 阻塞式 ext_proc）不适合直接承载高 QPS SSE 全量统计，应优先配合 2.2.3+ / Envoy 1.36 的 `observability_mode` 或采样。
4. **S4 golang-filter 是“窄功能替换”而非通用替代**：适合请求头开关、自定义上游选择、MCP 长连接等；若用于 `ai-statistics` 需单独压测其 Go 堆与 Envoy RSS 的关系，且它共享 Envoy 进程，必须叠加 S6/S7/S9 防护。
5. **S6/S7/S9 是护栏层**：不能归还已分配的 Wasm 线性内存，但能避免单 Pod 膨胀拖垮节点、控制病态输入和长连接把旧代 VM 钉住；应作为所有方案的共同底座。

**2026-12-21 POC 后校准备注（详见 12.7）**

- **S1 已实测验证为第一收益项**：同一 V8 下 slim（仅请求头）anon 峰值 421MB、p50 1.4s；append（流式累积 answer）峰值 1161MB、p50 3.0s，且静置不回落。先去掉流式累积属性的收益远大于更换运行时。
- **S3 仍不可交付**：stock 2.1.9 即可跑 WAMR AOT（`wamrc-nowasi` + `--invoke-c-api-import`），但 WAMR 2.0.0 下 `ai-statistics`（Go wasm）请求体 ≥1MiB 即触发 app heap 损坏：AOT 整进程 SIGSEGV 139、JIT trap 503；JIT 启动 6.3MB 模块 >3.5 分钟未就绪。维持“阻塞”，不进入压测/生产灰度。
- **S4 golang-filter 的运行时优势成立**：同等负载下 Envoy anon 35.8MB、p50 1.3–1.4s，接近 V8 slim 且远低于 V8 内存；但 POC 只做字节计数，完整解析/token 统计与 Go 堆峰值仍需实测，“窄功能替代”定位不变。
- **S5 ext_proc 可行性成立，延迟结论保留**：Envoy 42.3MB + 服务进程 RSS 25.5MB，fail-open 已验证；1.27 阻塞式 STREAMED 在 48 并发 × 1200 chunk 下放宽 `message_timeout=5s` 后 0 失败。但 POC 解析轻量、单机 mock 掩盖延迟差异，完整功能与高 QPS 下的 gRPC 往返成本仍需在真实环境验证；长期最优仍是 2.2.3+ `observability_mode` 或采样。
- **S6 Overload Manager 的作用边界已确认**：`fixed_heap` 在 Envoy 1.27 可配置，但容器 anon 956MB 时 pressure 仅 17、actions 全未触发，不能覆盖 Wasm 线性内存；必须配合容器 memory limit、cgroup/RSS 监控与分批滚动替换，并明确其为保险丝而非回收机制。
- **S9 两类内存需分开看**：access log 产生的 cgroup `file` 页缓存（本轮 ~4.5MB）属于可回收文件页，可作为 page cache 归还问题的独立治理项；Wasm 线性内存计入 `anon`，page cache 回收对其无效。

- **长上下文大 Body 补充（12.8）**：20MiB mock LLM 请求体下，V8 `ai-proxy` anon +1.4GB、p50 0.85–1.69s，`ai-statistics` slim/append +384/+622MB 且静置不回落；`ext_proc`/golang-filter 仅 +52/+31MB。说明即使去掉流式 `answer`，只要插件注册 `ProcessRequestBody` 并设置 100MB buffer，大 Body 仍是 V8 内存放大器，S1 必须同时限制请求/响应体上限或改为流式解析。

### 13.3 最终推荐（分阶段）

**总体推荐路线：S1（立即）→ S2（短期升级）→ 护栏层 S6/S7/S9（同步）→ S5 + 轻量 Wasm/Go filter 拆分（中期）→ S3（WAMR AOT 修复后按 bench 决定是否替换 V8）。**

**阶段 0：2.1.9 立即止血（不改网关代码）**

1. 删掉 `ai-statistics` 的流式 `answer` 与不必要的大字段，保留 token/耗时 metrics；非必需 Q&A 日志的路由关闭 route-scoped `ai-statistics`。
2. 给 `ai-proxy` / `ai-statistics` 设置请求/响应体上限；关闭全量 Debug Body 日志；对 `ai-proxy` 的 `[]byte→string→[]byte` 热点做代码修补或降低触发路径。
3. 减少 route-scoped WasmPlugin 数量，能全局+条件匹配就不要每路由复制；核对是否存在重复 `ai-proxy`/`ai-statistics` CR。
4. 给 gateway Pod 设置明确 memory request/limit；配置 Overload Manager + 连接/缓冲护栏（先按测试环境验证 1.27 配置语法）；监控 `wasm.envoy.wasm.runtime.v8.active/created`、插件内存、`wasm_fail_stream`、RSS 斜率，配合 preStop 排空长连接做分批滚动重启。
5. 观测插件设 `failStrategy: FAIL_OPEN`，避免观测 VM 故障拖垮业务。

**阶段 1：升级到 2.2.x（优先 2.2.3+ / 2.2.8）**

- 获得 `WithRebuildMaxMemBytes(200MB)`、VM 回收/共享队列修复、Envoy 1.36 与 ext_proc `observability_mode`；
- 继续保留阶段 0 的插件瘦身与护栏配置；升级后按 12.4 重跑压测基线。

**阶段 2：架构拆分（基于最新版本）**

- `ai-statistics` / 审计 / 统计：迁移到 ext_proc 独立服务；Wasm/Go filter 只保留请求头路由与开关判定；
- `ai-proxy`：核心请求路径继续留在 Wasm（V8，或 WAMR AOT 通过 bench 后按路由灰度替换），不整包迁到 Go filter/ext_proc；
- WAMR AOT：先完成 pilot 透传（第 12.3 节）并 patch WAMR 对无 `__heap_base` Go 模块的 app heap 布局（单纯升级 2.4.x 无效，第 12.11 节），按 12.4 压测矩阵与 V8 对比，设定“内存遗留下降 ≥ 阈值且 P99/启动无明显退化”才扩大灰度。

### 13.4 分场景推荐

| 场景 | 推荐组合 | 不建议/注意事项 |
|---|---|---|
| **短期无法升级、不能改镜像（2.1.9 现状）** | S1 + S6 + S7 + S9；观测插件 FAIL_OPEN；RSS 斜率驱动分批滚动替换 | 不要指望 `memory.reclaim`/page cache 回收解决 Wasm 线性内存；WAMR AOT 对 Go wasm 大 Body 会崩（12.2） |
| **可升级到 2.2.x 及以上** | S2 + S1 + S5（`observability_mode`）+ S6/S7；按 12.4 压测验收 | 仍要限制 body/SSE 与并发；升级不等同于消除线性内存只扩不缩 |
| **高吞吐、低延迟的 AI 推理核心路径（`ai-proxy`）** | 保留 Wasm（优先 V8；AOT 待 bench）+ S1/S8 代码修补 + S7 长连接/并发护栏；非核心统计异步外置 ext_proc | 不要把 `ai-proxy` 整包改写成 Go filter；ext_proc 只做旁路，避免阻塞关键路径 |
| **强审计、Q&A 统计、成本核算（`ai-statistics`）** | S5 ext_proc 独立服务（2.2.3+ 优先 `observability_mode`；1.27 先采样/chunk 合并 + fail-open）；前置轻量 Wasm 开关 | 不要在 Wasm 里累积整段 SSE/大 Body；不要让 ext_proc 故障反压业务 |
| **长 SSE、长连接为主、插件配置更新频繁** | S1 + S7 + S2（VM 回收修复）+ S6；限制单连接时长与并发，旧代 VM 排空 | 重点观察旧 VM 被长连接持有、`created` 增长和 `wasm_fail_stream` |
| **能重编网关镜像，且有进程内窄功能需求** | S4 golang-filter 用于请求头开关/上游选择/MCP 等窄功能；配合 S6/S9 限制共享进程内存 | 不用于整包 `ai-proxy`；必须评估 Go 堆对 Envoy RSS 的影响 |
| **准备评估 WAMR AOT** | 先修 pilot 透传并 patch WAMR 对 Go wasm 的 app heap 冲突（升级 2.4.x 无效），再按 12.4 对比 V8 的 RSS、长 SSE、启动、P99 | 2.1.9 可加载 AOT（需 `wamrc-nowasi` + `--invoke-c-api-import`），但 ≥1MiB 请求体崩溃；JIT 启动 >3.5 分钟，AOT 收益未经实测不预承诺 |
| **想用 ext_proc `observability_mode` 但不升级控制面** | 自定义 gateway 镜像只替换 Envoy 为 1.36.x Higress 构建（见 12.9），灰度验证 xDS 兼容性 | 非官方支持组合；2.2.3 Envoy 不含 WAMR；注意 squash/tracer 差异与 NACK |

### 13.5 压测验证与决策门槛（将 13.2 校准为实测矩阵）

1. 按 12.4 场景分别采集：空闲 10/30 分钟 RSS 回落、长 SSE 线性内存/堆曲线、大 Body 峰值与 413/OOM、配置抖动 `created/rebuild`、ext_proc 延迟与失败、启动就绪时间。
2. 对每个候选方案（V8、WAMR AOT、Go filter、ext_proc）输出同一张“收益-成本”表，核心判定量：
   - 内存遗留：压测后 RSS 相对基线回落比例、峰值是否随重复轮次单调上升；
   - 病态保护：长 SSE/大 Body/配置抖动下是否触发 `wasm_fail_stream`/OOM/5xx；
   - 体验：首 token/P99 延迟、启动就绪时间；
   - 运维：升级/发布成本、故障隔离与回滚难度。
3. 推荐阈值（可按 SLO 调整）：S1/S2 必须达成“空闲 RSS 回落 + 无插件导致的 5xx”；S5 必须在 `observability_mode` 或抽样模式下满足业务延迟 SLO 且故障 fail-open；S3 只有在内存遗留指标显著优于 V8 且启动/P99 不退化时才进入生产灰度；S4 只在窄功能上以内存隔离/护栏达标为前提推广。

**12.7 POC 对 13.5 门槛的当前进度**：已完成单机同负载对比与 ext_proc fail-open、Overload Manager 配置/触发验证；“长稳 30 分钟、10–30 分钟静置回落、配置抖动、多路由放大、大 Body、完整解析语义与真实高并发延迟”仍为未验证项，需在生产同构环境按 12.4/13.5 补跑后再把先验评分转成最终生产决策。
