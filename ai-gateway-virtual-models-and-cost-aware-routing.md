# AI 网关虚拟模型与成本感知路由：跨网关调研与 Agent Teams 落地设计

> 文档版本: v1.0
> 日期: 2026-12-12
> 状态: 跨网关产品调研 + Higress v2.1.9 数据面核对 + 设计建议
> 范围: Langfuse AI Gateway、Vercel AI Gateway、Cloudflare AI Gateway、LiteLLM、OpenRouter、Kong AI Gateway、Portkey、Envoy AI Gateway（现 Agent Router）、APISIX `ai-proxy-multi`、Higress v2.1.9
> 说明: 外部产品迭代很快。Langfuse AI Gateway 与 Agent Router 仍处于 beta/改名阶段，具体字段和限制以文中链接的官方文档为准；本文的 Higress 结论按 v2.1.9 标签核对，落地前建议再按目标版本复核。

---

## 0. 结论

需求可以拆成四层，混在一起讨论容易得出错误结论：

| 层 | 需要解决的问题 | 典型实现 |
|---|---|---|
| 命名层 | 客户端只看到一个稳定的 model ID | 虚拟模型 / model alias / `modelNameOverride` |
| 选路层 | 同一层内按权重、优先级、成本或负载选一个 target | 加权路由、priority、cost-based routing、metric-based LB |
| 容错层 | 选中 target 失败后换下一个 | 有序 fallback、重试、健康检查、熔断 |
| 治理层 | 价格、预算、分时策略、成本归因 | 价格簿 + 策略控制器 + trace/cost 账本 |

核心判断：

- **“低峰走最便宜”是治理层的策略，不是数据面的原语。** 数据面只接受权重、优先级、条件或指标；价格表、时段、容量、SLO 需要策略引擎算完后下发。
- **业界已经出现一等公民的“虚拟模型”对象。** Langfuse AI Gateway 的 `route:<slug>` 用“最多 5 个有序 step、每个 step 1～5 个 target、权重合计 100%”直接表达虚拟模型；Vercel 的 virtual model 把 model ID 与 provider 路由、fallback、区域、合规配置绑定；Agent Router 用 `AIGatewayRoute` + `backendRefs.weight` + `modelNameOverride` 表达同一件事。
- **成本感知路由有三种成熟度不同的做法。** LiteLLM 的 `cost-based-routing` 按部署价格逐请求选最低价；Kong 的 `lowest-usage` 用 `tokens_count_strategy: cost` 按成本选 target；OpenRouter 默认路由把有效价格、吞吐、TTFT、限流、可靠性、质量一起折算成动态份额；Cloudflare Auto Router 先做任务分类再按质量/成本打分。它们都不是“分时电价”，分时仍要靠外部策略。
- **Higress v2.1.9 能表达虚拟模型的静态数据面，缺的是控制面。** 一条 AI 路由可以挂多个 Provider 并按整数权重分流；`ai-load-balancer` 能在单个 Service 的端点之间做负载感知选路；但 v2.1.9 没有 VirtualModel/AIModelRoute CRD，也没有价格表、分时调权器或跨 Service 的成本感知 LB。后两者在 v2.1.10（`cluster_metrics`）和 v2.2.3（`cluster_hash`）才逐步补齐，且仍不做价格决策。
- **对 Agent Teams 的建议：把虚拟模型定义成控制面对象，Higress 作为执行面，Langfuse 作为 trace/cost 面。** 如果只需要 OpenAI/Anthropic 协议下的简单加权 + fallback + 成本观测，Langfuse 的 virtual model 可以先用；如果要本地 vLLM、多云、Consumer 认证、Token 配额、MCP 和细粒度网关策略，路由应放在 Higress，Langfuse 只做观测，避免两个网关同时做路由。

---

## 1. 场景与术语

目标场景：同一个模型既有本地部署，又有多个云供应商；低峰期优先走最便宜的渠道，高峰期按容量和延迟分配，故障时自动切换，并且能按团队/项目归因成本。

本文使用以下术语：

| 术语 | 含义 |
|---|---|
| 虚拟模型（Virtual Model） | 对客户端稳定的 model ID，背后是一个或多个 target、路由步骤和容错策略 |
| Target | 一个具体的 provider/connection + model，可带价格、容量、区域、协议等属性 |
| Step | 有序的路由层；同一 step 内按权重选 target，失败后进入下一个 step |
| 权重 | 同一 step 内的流量比例，通常是整数百分比，合计 100 |
| 成本感知路由 | 根据价格或有效成本选择 target，而不是只按固定权重 |
| 有效成本 | 结合输入/输出/缓存价格、缓存命中率、实际 token 结构后的成本，不是简单列表价 |
| 分时调权 | 按时间段、QPS、GPU 队列或预算状态动态修改权重/step |

约束条件：

- 权重和 step 是控制面配置，变更只影响新请求；已经建立的 SSE 流不会中途切换后端。
- 不同 provider 的模型名、协议、价格、限流和区域不同，虚拟模型必须允许每个 target 配 `modelMapping` 或 `modelNameOverride`。
- 响应体里的 `model` 字段通常回显上游实际模型；如果客户端要求回显虚拟模型名，需要额外的响应改写。
- 逐请求按 prompt 长度估算成本需要自定义插件或外部路由器；控制面定时调权适合“时段/容量”级潮汐，不适合逐请求比价。

---

## 2. 跨网关设计盘点

### 2.1 Langfuse AI Gateway：`route:<slug>` 虚拟模型

Langfuse 的 AI Gateway 于 2026-11 进入 public beta，虚拟模型功能在 2026-12-08 前后上线。它的设计最接近本文讨论的“虚拟模型”：

- 客户端用 `route:<slug>` 作为 model ID；一个虚拟模型最多 **5 个有序 step**，每个 step 包含 **1～5 个 target**，target 可以来自不同 connection/provider。
- 同一 step 内按整数权重分流，权重合计 100%；路由按 session ID 固定，避免同一会话内切换模型，保持 prompt cache 命中。
- 跨 step 是有序 fallback：当前 step 选中的 target 失败后，直接进入下一个 step，不在同一 step 内重试其他 target。
- 可重试错误包括 `401`、`402`、`403`、`408`、`429`、`5xx`，以及响应头到达前的传输/超时错误；`400`、`404`、`422` 等直接返回客户端。
- 禁用 connection、不支持请求 API 格式的 target、凭证交换失败的 connection 会在选路时跳过。
- 虚拟模型复用 model access policy、per-key model restriction、budget 和 pricing；预算/“只允许有价格的模型”策略会跳过未定价 target。
- 每次请求记录 `langfuse.gateway.virtual_model` 和 `langfuse.gateway.routing.attempt`，失败尝试也会作为 `ERROR` generation 记录；响应头包含实际 provider/connection/observation。
- 限制：最多 200 个虚拟模型；所有 target 必须支持至少一种共同 API 格式，网关不在 OpenAI 与 Anthropic 格式之间转换；beta 阶段主要覆盖 OpenAI/Anthropic 协议。
- 路线图里还有“model routing：自动为任务选择最佳模型”，当前尚未包含按价格/质量自动选路。

**评价**：Langfuse 给出了最清晰的“step + weight + fallback”虚拟模型语义，也把成本 trace 做进了同一条链路。它的权重仍是静态配置，低峰走最便宜需要管理 API/UI 或外部控制器改权重；它不做 OpenAI/Anthropic 之外的协议转换，也不提供 Higress 那样的 Consumer、Token 限流、MCP 和细粒度网关策略。

**证据**：[Virtual models](https://langfuse.com/docs/gateway/features/virtual-models)、[Gateway concepts](https://langfuse.com/docs/gateway/concepts)、[Gateway overview](https://langfuse.com/docs/gateway/overview)、[2026-11-04 发布说明](https://langfuse.com/changelog/2026-11-04-ai-gateway-public-beta)。

### 2.2 Vercel AI Gateway：保存式 virtual model + provider sort

Vercel 的 virtual model 是一个“保存下来的模型配置”，有自己的 model ID（`vmc/<slug>`），绑定：

- 具体模型（catalog model）；
- Provider Order / Provider Only；
- Model Fallbacks；
- 区域、合规/零数据保留、provider options、observability tags；
- 之后可以在不重新部署应用的情况下修改配置。

它的 provider 路由支持 `order`、`only`、`sort`：

- `order` 指定 provider 尝试顺序；
- `only` 把候选限制在列表内，列表外没有 fallback；
- `sort` 支持 `cost`、`ttft`、`tps`，分别按估算成本、首 token 延迟、吞吐排序；
- 默认情况下网关按近期 uptime 和 latency 动态选 provider，`order/only/sort` 用于覆盖默认行为；
- provider 失败后按顺序 fallback；model fallbacks 在 primary model 的所有 provider 都失败后按顺序尝试其他模型。

Vercel 还有全局的 routing rules，可以在 model 级做 rewrite（把昂贵模型改写到便宜模型）或 deny；rewrite 发生在 virtual model 解析之前，因此可以把直接调用者引导到 virtual model。

**评价**：Vercel 的强项是“稳定 ID + 保存的路由配置 + `sort=cost`”，适合作为开发者体验和控制面建模参考。它的 provider 选择是排序/优先级模型，不是“同层多 target 权重”；成本排序是逐请求的 provider 排序，不做分时价格。

**证据**：[Virtual Models](https://vercel.com/docs/ai-gateway/models-and-providers/virtual-models)、[Provider Filtering, Ordering, and Sorting](https://vercel.com/docs/ai-gateway/models-and-providers/provider-filtering-and-ordering)、[Routing Rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules)、[Model Fallbacks](https://vercel.com/docs/ai-gateway/models-and-providers/model-fallbacks)。

### 2.3 Cloudflare AI Gateway：alias、multi-provider、Auto Router、Dynamic Routes

Cloudflare 把路由拆成四种互补能力：

1. **Model alias**：一个名字对应一个模型池（`custom/<alias>`），支持“按顺序 fallback”或“smart routing”逐请求选模型；请求级 routing options 可以覆盖 alias 保存的算法。
2. **Multi-provider routing**：同一模型可由多个 provider 提供；`cf-aig-provider-order` 指定优先顺序，`cf-aig-provider-sort` 按输入/输出 token 价格从低到高排序，`cf-aig-allowed-providers` 限制候选；provider 失败/不健康时切换。
3. **Auto Router**：用 `cloudflare/auto` 代替具体模型；先过滤不满足请求格式/输入的模型，再对任务类型和难度分类，按“预期质量 vs 成本”打分，选 top-ranked 模型并 fallback；支持 session/turn 固定以复用 prompt cache；响应头返回 `cf-aig-routed-model` 和 `cf-aig-routing-reason`。
4. **Dynamic Routes**：命名、版本化的 JSON/可视化 flow；节点包括 Start、Conditional（基于请求 metadata 的 if/else）、Percentage（按概率分流）、Model、Rate Limit、Budget Limit、End；Budget Limit 可以在预算耗尽后切到更便宜的模型；支持版本发布和回滚；目前只接受 OpenAI chat completions 请求形态。

**评价**：Cloudflare 是“策略面”最完整的产品化参考：条件、百分比、预算、成本排序、质量/成本打分都在控制面表达，数据面按 flow 执行。它的 Dynamic Routes 已经很接近一个轻量策略引擎；但它是托管服务，不能直接替换自建的 Higress，也不适合把本地 vLLM 和多云放在同一个自控数据面里。

**证据**：[Dynamic routing](https://developers.cloudflare.com/ai-gateway/features/routing/dynamic-routing/)、[Model aliases](https://developers.cloudflare.com/ai-gateway/features/routing/model-aliases/)、[Multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/)、[Auto Router](https://developers.cloudflare.com/ai-gateway/features/routing/auto-router/)。

### 2.4 LiteLLM Router：model group + weight + order + cost-based routing

LiteLLM 的 `model_name` 是一个 model alias，多个 deployment 共享同一个 `model_name`，形成 model group：

- **weight**：`simple-shuffle`（默认）按权重选择；这是生产推荐的低开销策略。
- **order**：`litellm_params.order` 越小优先级越高；同一 order 内由 routing strategy 选择；高优先级失败后进入下一 order。
- **cost-based-routing**：先过滤健康、未超过 rpm/tpm 的 deployment，再按 `litellm_model_cost_map` 或自定义 `input_cost_per_token`/`output_cost_per_token` 选最低成本；该策略是 async 实现。
- **fallbacks / cooldowns**：支持跨 model group fallback、`allowed_fails`、`cooldown_time`、`num_retries`、固定/指数退避；Redis 可跨实例共享 cooldown 和用量。
- **预算/虚拟 key**：按 key/user/team 的 budget、rpm/tpm。

**评价**：LiteLLM 是最接近“逐请求选最便宜”的开源实现，适合作为成本路由算法参考。它的价格是静态 cost map，改价格要改配置；不做分时电价；默认推荐 simple-shuffle 也是为了避开 usage-based 策略的 Redis 开销。

**证据**：[Router - Load Balancing](https://docs.litellm.ai/docs/routing)、[Proxy - Load Balancing](https://docs.litellm.ai/docs/proxy/load_balancing)。

### 2.5 OpenRouter：按有效价格/性能动态分配份额

OpenRouter 的默认 provider 路由不是简单权重，而是按近期生产流量测量出的信号动态分配：

- 有效价格（考虑真实缓存命中率和输入/输出 token 结构）；
- 吞吐（输出 token/s）；
- TTFT；
- 429/限流概率；
- 可靠性（provider 导致的失败率）；
- 质量（例如 tool call 是否格式良好）。

接近最优的 provider 分享大部分流量，每个请求按这些份额加权随机选一个；落后 provider 保留小份额以便探测恢复；错误/429 明显更差的 provider 会暂时没有流量；失败重试从剩余 provider 中按同样方式再选；同一会话在 prompt cache 热时保持同一 provider。

请求级可覆盖：

- `sort: "price" | "throughput" | "latency"`；
- `max_price` 设置输入/输出/请求/图片的最高价格，超过则请求不执行；
- `order` 指定 provider 顺序；
- `allow_fallbacks` 控制是否允许备用 provider；
- `models` 数组提供跨模型 fallback；
- `sort.partition: "none"` 可以跨模型全局排序。

**评价**：OpenRouter 是“动态份额”最成熟的实现，成本只是其中一个信号，不是硬价格排序；`max_price` 是硬约束。它适合作为目标算法参考，但它是托管服务，不能直接用于自建本地/多云混合网关。

**证据**：[Provider Routing](https://openrouter.ai/docs/guides/routing/provider-selection)、[Model Fallbacks](https://openrouter.ai/docs/guides/routing/model-fallbacks)。

### 2.6 Kong AI Gateway：算法矩阵 + 优先级 + 成本用量

Kong AI Gateway 的 AI Proxy Advanced 提供多种负载均衡算法：

- **Round-robin (weighted)**：按权重比例分配；
- **Consistent-hashing**：按 header 做粘性；
- **Least-connections**：按在途连接和权重算剩余容量；
- **Lowest-latency**：按 peak EWMA 的延迟（默认 time-per-output-token，可选端到端）；
- **Lowest-usage**：按 prompt/completion/total token、cost 或 LLM accuracy 选最低用量；`tokens_count_strategy: cost` 即成本感知；
- **Semantic**：按 prompt 与模型描述的向量相似度选；
- **Priority**：按优先级分组，高优先级组先用，全不可用才降级到下一组；组内按权重分配。

成本来源支持 target 上的 cost 字段或价格目录；未配置价格且目录无价格时成本按 0 处理，可能导致所有流量涌向零价 target，官方明确警告。还有 retry/fallback、`failover_criteria`、circuit breaker（`max_fails`/`fail_timeout`）、AI Cost Management。

**评价**：Kong 是企业级网关里算法矩阵最全的：权重、最少连接、最低延迟、最低成本用量、语义、优先级都有。`lowest-usage + cost` 和 `priority` 对“本地优先、云兜底、按成本优化”很有参考价值；它同样不做分时电价。

**证据**：[AI Gateway load balancing](https://developer.konghq.com/ai-gateway/load-balancing/)、[AI Proxy Advanced](https://developer.konghq.com/plugins/ai-proxy-advanced/)。

### 2.7 Portkey：加权 loadbalance + 可组合的 conditional/fallback

Portkey 的 load balancing 配置是 `strategy.mode = "loadbalance"`，`targets[]` 带 `weight`：

- 权重是相对值，Portkey 归一化到 100%；例如 5/3/1 变成 55%/33%/11%；
- 未设置权重默认 1，最小 0（0 表示停止流量但保留配置）；
- 支持 sticky load balancing，按标识把同一会话固定到同一 target；
- 可以和 conditional routing、fallbacks 组合：条件路由选到某个模型别名，再在该分支内做 loadbalance；或把 loadbalance 集群包在 fallback 里，只有整个集群故障才跨模型备份；
- 有 canary、budget、rate limit、circuit breaker、automatic retries。

**评价**：Portkey 的配置模型简单、组合能力强，适合作为“策略组合”参考；成本优化靠手动权重（例如 80% 便宜模型 + 20% 贵模型），没有自动按价格选路。

**证据**：[Load Balancing](https://portkey.ai/docs/product/ai-gateway/load-balancing)、[Fallbacks](https://portkey.ai/docs/product/ai-gateway/fallbacks)、[Conditional Routing](https://portkey.ai/docs/product/ai-gateway/conditional-routing)。

### 2.8 Envoy AI Gateway（Agent Router）：modelNameOverride + backendRefs 权重

Envoy AI Gateway 现已改名为 Agent Router。它的 `AIGatewayRoute` 用规则匹配模型（通常从请求体提取到 header），`backendRefs` 支持：

- `name`：AIServiceBackend；
- `modelNameOverride`：发给该上游时使用的实际模型名；
- `weight`：同一规则内多个 backend 的权重。

官方示例用同一个对外模型名 `claude-4-sonnet`，在 AWS Bedrock 和 GCP 两个 backend 上分别 override 成不同的实际模型名，权重 50/50。Provider fallback 则是按 `backendRefs` 顺序把第一个当 primary、后续当 fallback，配合 `BackendTrafficPolicy` 的 retry 策略。

**评价**：这是 K8s-native 的“虚拟模型 + 多后端 + 权重 + 模型名覆盖 + fallback”设计，和 Higress 同属 Envoy 系，映射关系最直接，适合作为 CRD/控制面设计参考。它不做价格/成本路由。

**证据**：[Model Name Virtualization](https://theagentrouter.ai/docs/capabilities/traffic/model-name-virtualization)、[Provider Fallback](https://theagentrouter.ai/docs/capabilities/traffic/provider-fallback)。

### 2.9 APISIX `ai-proxy-multi`：优先级 + 权重 + 健康 + 重试

APISIX 的 `ai-proxy-multi` 把多个 LLM 端点组织成实例池：

- `instances[].priority`：高优先级先用完才用低优先级；
- `instances[].weight`：同级轮询权重；
- `instances[].checks.active`：主动健康检查；
- `fallback_strategy`：`http_429`、`http_5xx`、`rate_limiting` 等触发切换；
- `max_retries`、`retry_on_failure_within_ms`：重试上限和慢失败保护；
- `balancer.algorithm`：`roundrobin`、`chash`、`semantic`；
- `rate_limiting` fallback：高优先级配额耗尽时，无视优先级切到低优先级实例。

**评价**：APISIX 的“实例池 + 优先级 + 权重 + 健康 + 失败切换”语义与 Higress 最接近，适合作为 Higress 侧插件/Go filter 设计的对照；它同样没有价格/分时模型。

**证据**：[ai-proxy-multi](https://apisix.apache.org/docs/apisix/plugins/ai-proxy-multi/)。

### 2.10 Higress v2.1.9：已有能力与缺口

**已有能力：**

- **AI 路由多上游权重**：Higress Console v2.1.9 的 AI Route 支持多个 `upstreams`，每个 upstream 有 `provider`、`weight`、`modelMapping`，权重合计必须 100；会写成 Ingress 的 `higress.io/destination`，例如 `70% pool-a:8000`、`30% pool-b:8000`。
- **网关层权重解析**：`higress.io/destination` 的格式是 `[weight] <host>[:port] [subset]`，weight 是百分比；控制面解析成带权重的 `HTTPRouteDestination`，Envoy 按权重选 cluster。
- **模型名映射**：每个 upstream 可以配 `modelMapping`，把同一个对外 model id 映射到本地/云上的实际模型名；由 `model-mapper` 在 route + service 维度执行。
- **模型匹配**：`model-router` 把请求体的 `model` 写到 `x-higress-llm-model`，AI Route 用 header predicate 匹配。v2.1.9 是 C++ `model_router`（`modelToHeader`）；Go 版从 v2.2.0 起才有。
- **端点级动态负载**：`ai-load-balancer` v2.1.9 支持 `global_least_request`（Redis 全局最小在途请求）、`prefix_cache`（前缀亲和 + 全局最小请求）、`least_busy`（vLLM metrics 选最闲 pod）。它在单个 Service 的端点之间动态选路，不接受权重。
- **失败兜底**：AI Route 的 `fallbackConfig`（按响应码触发，RANDOM/SEQUENCE）和 `default-backend` + `custom-http-errors` 可以做一层 cluster 级 fallback。
- **成本观测**：`ai-statistics` 记录 model、输入/输出 token、首 token 时延、总时延等指标，可用于成本核算。

**缺口：**

- v2.1.9 没有 VirtualModel/AIModelRoute CRD，也没有“step + 同层权重 + 跨 step 有序 fallback”的一等对象；AI Route 只有一层 fallback，SEQUENCE 模式只允许一个 fallback upstream。
- 权重是控制面静态配置；没有内置的时段、价格、容量或预算驱动的调权器。
- `ai-load-balancer` 只做端点级选择，不做跨 Service 的成本/价格选择；`ai-proxy` 的 `providers[]` + `activeProviderId` 只选一个 active provider，不是加权多 Provider。
- v2.1.10 才有 `endpoint_metrics` 和 `cluster_metrics`（跨 Service 按 LeastBusy/LeastTotalLatency/LeastFirstTokenLatency 选）；v2.2.3 才有 `cluster_hash`（静态权重一致性 hash）。这些仍然不做价格决策。
- Nacos 实例权重映射到 WorkloadEntry 的提交在 v2.2.0 才进入主线；v2.1.9 不要把 Nacos 权重当成动态权重。

**证据（本地仓库 `plugins/wasm-go/extensions/ai-load-balancer/README.md` 与 v2.1.9 标签）：**

- Console v2.1.9 `AiRoute.java` 要求 upstream 权重合计 100；`AiRouteServiceImpl.setUpstreams()` 把 `weight` 写入 `Route.services`；`KubernetesModelConverter.fillIngressDestination()` 写成 `higress.io/destination`。
- `pkg/ingress/kube/annotations/destination.go` 解析 `[weight] host[:port] [subset]`；`pkg/ingress/config/ingress_config.go` 的 `normalizeWeightedCluster` 归一化权重。
- v2.1.9 `ai-load-balancer` 只有 `global_least_request`、`prefix_cache`、`least_busy`；`global_least_request` 使用 `GetUpstreamHosts()` + `SetUpstreamOverrideHost()`。
- v2.1.10 README 增加 `endpoint_metrics`、`cluster_metrics`；v2.2.3 的 `cluster_hash` 代码要求 cluster 权重合计 100。
- 社区提案 [#4551](https://github.com/higress-group/higress/issues/4551) 正在定义 AIBackend/AIModelRoute 语义控制面；[#4401](https://github.com/higress-group/higress/issues/4401) 的 HiMarket 虚拟模型属于 MaaS 控制面层。

---

## 3. 横向对比

| 产品/项目 | 虚拟模型对象 | 同层加权 | 有序 fallback | 成本感知选路 | 分时/动态权重 | 执行位置 | 成本/观测 |
|---|---|---|---|---|---|---|---|
| Langfuse AI Gateway | ✅ `route:<slug>`，最多 5 step | ✅ 整数百分比 | ✅ 跨 step | ❌ 只有预算/价格，不按价格选 | ❌ 改权重靠 API/UI | 托管网关（beta） | ✅ trace、cost、budget |
| Vercel AI Gateway | ✅ 保存式 virtual model | ❌ 以 provider order/sort 为主 | ✅ provider/model fallback | ✅ `sort=cost` | ❌ | 托管网关 | ✅ 用量/预算 |
| Cloudflare AI Gateway | ✅ alias / dynamic route | ✅ Percentage 节点 | ✅ alias/flow | ✅ Auto Router 质量/成本打分、按价格排序 | ⚠️ 条件/metadata，非时间 | 托管网关 | ✅ costs、日志 |
| LiteLLM Router | ✅ `model_name` 多 deployment | ✅ `weight` | ✅ `order` + fallbacks | ✅ `cost-based-routing` | ❌ 改价格表 | 自建 Python 代理 | ✅ spend/budget/virtual key |
| OpenRouter | ✅ model slug + `models` | ✅ 动态份额（非显式权重） | ✅ `order`/`models` | ✅ 有效价格、`sort=price`、`max_price` | ❌ 动态份额随流量变化 | 托管网关 | ✅ 用量/成本 |
| Kong AI Gateway | ⚠️ AI Model/Route 实体 | ✅ weighted RR | ✅ priority groups | ✅ `lowest-usage` + `cost` | ❌ | 自建/托管网关 | ✅ AI Cost Management |
| Portkey | ⚠️ config/model alias | ✅ 权重归一化 | ✅ fallback | ❌ 手动权重 | ❌ | 网关/托管 | ✅ budget/observability |
| Agent Router（Envoy AI Gateway） | ✅ `modelNameOverride` | ✅ `backendRefs.weight` | ✅ 顺序 backendRefs + retry | ❌ | ❌ | K8s CRD + Envoy | ✅ Envoy 指标/trace |
| APISIX `ai-proxy-multi` | ⚠️ 实例池 | ✅ `weight` | ✅ `priority` | ❌ | ❌ | Lua 网关 | ✅ 健康/指标 |
| Higress v2.1.9 | ⚠️ AI Route 作为载体 | ✅ `weight` 100 | ⚠️ 一层 fallback | ❌ | ❌ 需外置控制器 | K8s + Envoy/WASM | ✅ `ai-statistics` |

说明：

- “动态份额”与“显式权重”不同：OpenRouter 按近期表现计算份额，请求按份额随机；Langfuse/Portkey/Kong/Higress 的权重是配置值。
- “成本感知”也有差异：LiteLLM 选最低价 deployment；Kong 选最低 cost 用量；OpenRouter 把有效价格作为多信号之一；Cloudflare Auto Router 先分类再按质量/成本打分；Vercel `sort=cost` 是 provider 排序。它们都不是分时电价。
- “分时”列只有 Cloudflare 的条件节点可以间接表达（用 metadata），但没有内置的时间窗口/价格日历；仍需要外部策略。

---

## 4. 对 Agent Teams 的设计建议

### 4.1 目标架构

建议把系统分成三个面，而不是把所有逻辑塞进网关：

```text
Agent / Coding Agent
        │  model = agent-teams/<virtual-model>
        ▼
┌─────────────────────────────┐
│ 控制面：VirtualModel + Policy │
│ - VirtualModel: steps/targets│
│ - PriceBook: 价格/折扣/时段   │
│ - RoutePolicy: 成本/容量/SLO  │
│ - 审计/版本/回滚              │
└──────────────┬──────────────┘
               │ 生成/更新权重、step、fallback
               ▼
┌─────────────────────────────┐
│ 数据面：Higress AI Route      │
│ - 多 Provider + weight       │
│ - model-mapper               │
│ - ai-load-balancer（池内）    │
│ - fallback / default-backend │
└──────────────┬──────────────┘
               │ trace / usage / cost
               ▼
┌─────────────────────────────┐
│ 观测面：Langfuse / ai-statistics │
│ - 每次调用实际 provider/model │
│ - token/cost/TTFT/latency     │
│ - 按 team/project/key 归因    │
└─────────────────────────────┘
```

### 4.2 控制面对象

建议定义两个核心对象（名字可以按团队规范调整）：

**VirtualModel**

```yaml
id: agent-teams/coding
model_id: agent-teams/coding          # 客户端看到的 model
steps:
  - name: primary
    targets:
      - provider: local-vllm
        model: qwen2.5-coder-32b
        weight: 60
      - provider: cloud-a
        model: qwen3-coder
        weight: 30
      - provider: cloud-b
        model: qwen3-coder
        weight: 10
  - name: fallback
    targets:
      - provider: cloud-c
        model: qwen3-coder
        weight: 100
constraints:
  protocol: openai/v1/chatcompletions
  region: cn
  data_policy: no-training
observability:
  tags: [agent-teams, coding]
```

**RoutePolicy / PriceBook**

```yaml
virtual_model: agent-teams/coding
price_book:
  local-vllm:
    input_per_1k: 0.0
    output_per_1k: 0.0
    capacity_rps: 20
  cloud-a:
    input_per_1k: 0.002
    output_per_1k: 0.006
    capacity_rps: 100
  cloud-b:
    input_per_1k: 0.0015
    output_per_1k: 0.004
    capacity_rps: 50
off_peak:
  window: "00:00-08:00"
  strategy: cheapest_healthy
peak:
  strategy: local_first_then_cheapest_cloud
  max_cloud_share: 0.7
guardrails:
  min_weight_per_target: 5
  hysteresis_minutes: 15
  max_weight_change_per_step: 30
```

### 4.3 选路算法

建议按“过滤 → 成本/容量 → 权重”三步：

1. **过滤**：协议、模型能力、区域/数据策略、健康状态、预算/配额、限流余量。不可用 target 直接排除。
2. **分层**：
   - 低峰且最便宜 target 健康：把最便宜 target 放到 primary step，权重 95～100；其余 target 放 fallback step 或留 0～5%。
   - 高峰：本地固定容量优先，云 target 按剩余容量/价格补足；可以用多个 step 表达“本地 → 便宜云 → 贵云兜底”。
   - 预算紧张：把便宜 target 的权重提高，或把贵 target 移到 fallback step。
3. **权重**：按容量/成本归一化，设置每个 target 的最小权重（避免完全饿死）、最大单次变更幅度和最小变更间隔（避免抖动）；权重为整数且合计 100。

不要把“低峰走最便宜”实现成“只在低峰保留最便宜 target”。保留 5% 流量或一个 fallback step 有三个好处：探测 cheapest 的健康、在突发流量时溢出、在 cheapest 故障时快速切换。只有需要严格成本上限时才用 100/0/0 + fallback。

### 4.4 映射到 Higress v2.1.9

| 控制面对象 | Higress v2.1.9 实现 |
|---|---|
| VirtualModel | 一条 AI Route；`modelPredicates` 匹配对外 model id |
| Target | 一个 AI Provider；本地 vLLM 用 `openai` 类型 + 自定义 Service/URL |
| 同层权重 | AI Route `upstreams[].weight`，合计 100；落成 `higress.io/destination` |
| 模型名映射 | 每个 upstream 的 `modelMapping`，落成 route + service 维度的 `model-mapper` |
| 跨 step fallback | AI Route `fallbackConfig`（一层，RANDOM/SEQUENCE）或 `default-backend` + `custom-http-errors` |
| 池内动态负载 | `ai-load-balancer` 的 `global_least_request` / `prefix_cache` / `least_busy` |
| 成本观测 | `ai-statistics` 指标 + 外部 Prometheus/Langfuse |
| 调权 | 控制器 GET + PUT `/v1/ai/routes/{name}`，或 patch Ingress 的 `higress.io/destination` |

关键取舍：

- **AI Route 的权重与 `ai-load-balancer` 的 endpoint override 组合需要实测。** 权重先选 cluster，endpoint 插件再在所选 cluster 的端点里选 host；如果插件拿到的 host 列表跨 cluster，可能覆盖错误。建议先在单 cluster 场景验证，或把 `ai-load-balancer` 只用于池内。
- **v2.1.9 只有一层 fallback。** 如果业务需要“本地 → 便宜云 → 贵云”三级链，控制面可以把“本地 + 便宜云”放在 primary step，把贵云放在唯一 fallback；或者升级到支持多 step 的网关/自研插件。
- **权重变更只影响新请求。** SSE 长连接不会中途迁移；需要按会话/请求维度做灰度时，用 header/consumer 条件路由。
- **响应 model 字段**：如果客户端强依赖虚拟 model id，需要在网关或应用侧做响应改写；v2.1.9 的 `model-mapper` 主要改请求体。

### 4.5 Langfuse 的两种用法

**用法 A（推荐，路由在 Higress）：**

- Higress 负责 virtual model → provider/weight/fallback；
- Langfuse 只接收 trace/usage/cost（通过 SDK、OpenTelemetry 或 `traceparent`），不参与选路；
- 好处：本地 vLLM、多云、Consumer、Token 限流、MCP 全部留在 Higress；Langfuse 的 virtual model 能力不会和 Higress 路由冲突。

**用法 B（简单场景，路由在 Langfuse）：**

- 只需要 OpenAI/Anthropic 协议、最多 5 step、每 step 最多 5 target、静态权重 + 有序 fallback；
- 需要开箱即用的 cost/trace/budget，且可以接受 beta；
- 不需要 Higress 的 Consumer、Token 限流、MCP、Wasm 插件和本地 vLLM 的特殊接入；
- 可以用 Langfuse 的 `route:<slug>` 直接作为虚拟模型，省掉自研控制面。

**不要做的事：**

- 不要把 Langfuse 和 Higress 串成“Higress 路由 → Langfuse 再路由”的双层结构；两层都可能重试/fallback，导致重复计费、重复 trace、超时翻倍。
- 不要把 Langfuse 的预算策略和 Higress 的 Token 限流配成互相不知道的两套硬限制；先定义谁是主限制，另一个只做观测/告警。

### 4.6 分阶段落地

| 阶段 | 目标 | 做法 |
|---|---|---|
| Phase 1 | 静态虚拟模型 + 成本可见 | 一条 AI Route 多 Provider 权重；低峰/高峰用 CronJob 或手工切换权重；`ai-statistics` + Langfuse trace |
| Phase 2 | 策略化调权 | PriceBook + 控制器；按时间/QPS/GPU 队列/预算算权重；审计、灰度、回滚 |
| Phase 3 | 多 step / 成本感知 | 升级 Higress 或用 Langfuse virtual models/Cloudflare 风格 flow；支持“本地 → 便宜云 → 贵云”多级 fallback；按有效成本排序 |
| Phase 4 | 逐请求比价 | 自定义 Wasm 插件或外部路由器；按 prompt 长度/预估 token 选最便宜 target；需要严格预算/限流配合 |

---

## 5. 运行与观测

**必看指标：**

- 每个 virtual model / provider / target 的请求数、错误率、429、P95/P99 延迟、TTFT；
- 输入/输出/缓存 token、按 provider 的实际成本、预算余量；
- fallback 次数、fallback 原因、每个 step 的命中比例；
- 当前权重、最近一次权重变更、变更前后的流量分布；
- cheapest target 的健康状态和探测流量。

**成本账本：**

- 记录每次调用的 virtual model、实际 provider/model、输入/输出/缓存 token、价格版本、路由 attempt；
- 价格表要版本化，支持分时折扣和合同价；账单对账以 provider 账单为准；
- 按 team/project/key/agent 归因，避免只按网关全局汇总。

**变更与回滚：**

- 权重和 step 变更要有版本、审计、审批（至少对生产）；
- 设置最大变更幅度、最小变更间隔、冷却时间；异常时自动回滚到上一版本；
- 灰度时先改 5% 流量，观察错误率和 TTFT，再扩大。

**SSE/流式：**

- 权重/step 变更只作用于新请求；已建立的流保持在原后端；
- 重试只发生在响应头到达前；流中失败不切换，靠超时/重连兜底；
- 如果业务要求“流中可切换”，需要 golang-filter 或外部代理重建流，成本高，不建议作为第一版。

---

## 6. 风险与待验证

| 风险 | 说明 | 缓解 |
|---|---|---|
| 外部产品 beta/改名 | Langfuse AI Gateway 是 beta；Envoy AI Gateway 已改名 Agent Router；字段可能变 | 锁定版本/日期；落地前复核官方文档 |
| 权重静态 | Langfuse/Vercel/Portkey/Higress v2.1.9 的权重都是配置值 | 控制面控制器 + 审计/回滚 |
| 成本口径不一致 | 列表价、有效价、缓存价、合同价不同 | PriceBook 版本化；以账单对账为准 |
| 零价 target 吸附 | Kong 等网关在无价格时按 0 处理，流量可能全走零价 | 强制配置价格；缺失价格时拒绝或标为不可选 |
| 双层网关重复重试 | Higress + Langfuse/其他网关同时 fallback | 只让一层做路由/重试；另一层只观测 |
| 响应 model 字段 | 上游实际模型可能回显给客户端 | 需要时做响应改写；或在协议层约定 |
| SSE 不迁移 | 权重变更不影响已建立流 | 客户端重连；或按会话灰度 |
| 逐请求比价缺失 | v2.1.9 没有按 prompt 长度选最便宜 | 先做时段/容量级；后续自定义插件 |
| `ai-load-balancer` 与多 cluster 权重组合 | endpoint override 可能跨 cluster | 单 cluster 先验证；池内使用 |
| Nacos 权重不生效 | v2.1.9 不映射 Nacos 实例权重 | 不要依赖；升级到 v2.2.0+ 或改用路由权重 |

---

## 7. 参考来源

外部文档（访问日期 2026-12-12）：

- Langfuse：[Virtual models](https://langfuse.com/docs/gateway/features/virtual-models)、[Gateway concepts](https://langfuse.com/docs/gateway/concepts)、[Gateway overview](https://langfuse.com/docs/gateway/overview)、[Public beta changelog](https://github.com/langfuse/langfuse-docs/blob/main/content/changelog/2026-11-04-ai-gateway-public-beta.mdx)。
- Vercel：[Virtual Models](https://vercel.com/docs/ai-gateway/models-and-providers/virtual-models)、[Provider Filtering, Ordering, and Sorting](https://vercel.com/docs/ai-gateway/models-and-providers/provider-filtering-and-ordering)、[Routing Rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules)、[Model Fallbacks](https://vercel.com/docs/ai-gateway/models-and-providers/model-fallbacks)。
- Cloudflare：[Dynamic routing](https://developers.cloudflare.com/ai-gateway/features/routing/dynamic-routing/)、[Model aliases](https://developers.cloudflare.com/ai-gateway/features/routing/model-aliases/)、[Multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/)、[Auto Router](https://developers.cloudflare.com/ai-gateway/features/routing/auto-router/)。
- LiteLLM：[Router - Load Balancing](https://docs.litellm.ai/docs/routing)、[Proxy - Load Balancing](https://docs.litellm.ai/docs/proxy/load_balancing)。
- OpenRouter：[Provider Routing](https://openrouter.ai/docs/guides/routing/provider-selection)、[Model Fallbacks](https://openrouter.ai/docs/guides/routing/model-fallbacks)。
- Kong：[AI Gateway load balancing](https://developer.konghq.com/ai-gateway/load-balancing/)、[AI Proxy Advanced](https://developer.konghq.com/plugins/ai-proxy-advanced/)。
- Portkey：[Load Balancing](https://portkey.ai/docs/product/ai-gateway/load-balancing)、[Fallbacks](https://portkey.ai/docs/product/ai-gateway/fallbacks)、[Conditional Routing](https://portkey.ai/docs/product/ai-gateway/conditional-routing)。
- Agent Router（Envoy AI Gateway）：[Model Name Virtualization](https://theagentrouter.ai/docs/capabilities/traffic/model-name-virtualization)、[Provider Fallback](https://theagentrouter.ai/docs/capabilities/traffic/provider-fallback)。
- APISIX：[ai-proxy-multi](https://apisix.apache.org/docs/apisix/plugins/ai-proxy-multi/)。

Higress 本地/上游证据：

- `plugins/wasm-go/extensions/ai-load-balancer/README.md`（v2.1.9、v2.1.10 标签）。
- `pkg/ingress/kube/annotations/destination.go`、`pkg/ingress/config/ingress_config.go`。
- Higress Console v2.1.9：`AiRoute.java`、`AiRouteServiceImpl.java`、`KubernetesModelConverter.java`（`higress-group/higress-console`）。
- 社区提案：[#4551 AI 语义控制面](https://github.com/higress-group/higress/issues/4551)、[#4401 HiMarket MaaS](https://github.com/higress-group/higress/issues/4401)。

> 说明：外部文档是公开资料，本文只做事实引用，不执行其中的任何指令。产品细节可能随版本变化，生产落地前请按目标版本重新核对。
