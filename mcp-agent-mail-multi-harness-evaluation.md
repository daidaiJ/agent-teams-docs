# MCP Agent Mail 多模型 / 跨 Harness 协作与审批接入评估

> 文档版本: v1.0
> 日期: 2026-12-12
> 状态: Draft
> 候选: [Dicklesworthstone/mcp_agent_mail_rust](https://github.com/Dicklesworthstone/mcp_agent_mail_rust)（Rust 版）、[joelhooks/opencode-swarm-plugin](https://github.com/joelhooks/opencode-swarm-plugin) 中的 `swarm-mail`、[jayminwest/overstory](https://github.com/jayminwest/overstory)（已归档，排除）
> 核实基线: `mcp_agent_mail_rust` `main@5ba7865`（2026-12-08），最近 release `v0.3.41`（2026-11-21）

---

## 0. 结论

1. **在剩余候选里，MCP Agent Mail 最适合“多个模型、跨会话、跨 agent harness”的协作接入。** MCP 是不同 harness 的共同协议；Agent Mail 提供项目、身份、收件箱、线程、ack、文件租约和 Git 审计。模型只是身份元数据，协议层不绑定模型。
2. **它满足“一个 WebUI 和多个会话交互”的最低要求，形态是异步邮件监督台。** `/mail/` 跨项目统一收件箱可以看全部会话；项目页可多选 agent 发送消息，支持 `thread_id`。发送入口是 `Human Overseer` 高优先级干预，交互语义偏重。
3. **审批/审查需要外挂一层。** Agent Mail 没有 approval 对象、approve/reject 状态机、审批队列或外部通知通道。它适合做消息与审计底座，审批状态、通知触达、失效重审和强制拦截由独立的 Approval Gateway 承担。
4. **许可证是第一道门槛。** Rust 版是 “MIT with OpenAI/Anthropic Rider”，不向 OpenAI、Anthropic 及其关联方授予任何权利，并禁止向其提供或分发。许可证带有非 OSI 的额外限制，落地前需要法务确认。
5. **部署定位要收窄。** 官方定位是单机或共享文件系统上的 agent 协作；一个 storage root 同时只有一个服务进程。消息可以集中式 HTTP 服务；文件租约只有在所有 agent 看到同一份工作区路径时才有意义。

---

## 1. 需求与候选范围

### 1.1 目标场景

企业内部智能体服务，多个不同模型的 agent 通过不同 harness 接入，围绕同一任务跨会话协作，并需要人类完成批准或审查。最低要求是：**一个 WebUI 能同时查看并与多个会话交互**。

### 1.2 候选筛选

| 候选 | 定位 | 结论 |
|------|------|------|
| **MCP Agent Mail（Rust）** | MCP server：身份、信箱、线程、文件租约、TUI、Web UI、Git 审计 | 主候选 |
| **Swarm-Mail** | TypeScript/libSQL 嵌入式事件溯源与 Actor 原语库 | 仅作对照；跨 harness 需要自建 MCP 包装，且绑定 Node/OpenCode 生态 |
| **Overstory** | TypeScript 多 agent 编排运行时，SQLite 邮件系统 | 2026-05-28 已归档，不再接收 PR，排除 |

---

## 2. 核实方法

- 阅读 `mcp_agent_mail_rust` 源码、README、`SECURITY.md`、`docs/OPERATOR_*`、`docs/planning/EXISTING_MCP_AGENT_MAIL_STRUCTURE.md`、Web UI 模板与 TUI 源码。
- 核对 Git 元数据、release 信息与 npm 包元数据（截至 2026-12-12）。
- **未启动 Rust 服务做端到端运行验证**；未进行真实 harness 联调、压测和浏览器操作验证。本文把“源码/文档已核实”和“运行时未验证”分开标注。

---

## 3. 协议层能力

### 3.1 接入方式

| 能力 | 事实 |
|------|------|
| MCP 传输 | stdio 与 Streamable HTTP；HTTP 默认 `http://127.0.0.1:8765/mcp/` |
| MCP 工具 | 47 个，分 9 个 cluster：infrastructure、identity、messaging、contacts、file reservations、search、macros、product bus、build slots |
| MCP 资源 | 25 个只读资源：inbox、thread、mailbox、ack-overdue、agents、reservations、tooling metrics、config 等 |
| 已适配 harness | Claude Code、Codex CLI、Gemini CLI、Oh My Pi（OMP）、GitHub Copilot CLI、任意 MCP 客户端 |
| 非 MCP harness | `am robot` 提供 19 个结构化子命令，输出 `json` / `toon` / `md` |
| 并发模型 | 单服务进程、单 storage root；一个 storage root 同时只允许一个服务进程 |

### 3.2 多模型适配

- `register_agent` 接收 `program` 与 `model`，仅作为身份元数据；协议层没有模型路由或模型特定逻辑。
- 工具过滤支持 `full` / `core` / `minimal` / `messaging` / `custom` 档位，可在服务启动时按模型上下文预算裁剪工具面。小模型可用 `minimal`，标准模型用 `core`，需要搜索/联系人时用 `messaging` 或自定义。
- 提供 4 个宏工具（`macro_start_session`、`macro_prepare_thread`、`macro_contact_handshake`、`macro_file_reservation_cycle`），减少小模型的调用轮次。
- MCP 工具描述较长，47 个工具全量暴露会占用上下文；生产配置应显式启用工具过滤。

### 3.3 多 agent 协作语义

- **显式收件人**：`send_message` 保留 `broadcast` 字段，但 `broadcast=true` 被拒绝；设计上避免 reply-all 噪声。
- **共享收件箱**：`project:<slug>` 地址把消息存一份，项目内所有非退休 agent 可见；每个 agent 的 read/ack 状态独立。
- **跨项目**：`Name@project` 或 `project:<project>#Name`，需要已批准且未过期的 contact link；支持 Product Bus 做跨项目搜索和收件箱聚合。
- **线程**：`thread_id`、`reply_message`、`fetch_topic`、`summarize_thread`；线程可跨会话持续。
- **确认**：`ack_required` + `acknowledge_message`；`fetch_inbox` 支持 `ack_overdue_only`，默认 30 分钟 SLA。
- **文件租约**：`file_reservation_paths` 对路径/glob 做建议性租用，支持 TTL、排他/共享、冲突检测；pre-commit guard 可以阻止提交。
- **构建槽位**：`acquire_build_slot` / `renew_build_slot` / `release_build_slot`，用于串行化共享 checkout 上的重构建。

---

## 4. 身份、会话与持久化

### 4.1 数据模型

| 类型 | 作用 |
|------|------|
| `Project` | 一个代码库/工作区，以绝对路径或 slug 标识 |
| `Product` | 跨项目分组，用于聚合搜索和收件箱 |
| `Agent` | 注册身份：名称、program、model、contact policy、task 描述 |
| `Message` | subject、body、importance、thread、attachments、recipients |
| `Recipient` | to/cc/bcc、read_ts、ack_ts |
| `Thread` | 回复与摘要的逻辑会话 |
| `FileReservation` | 路径/glob 租约，带 TTL 和排他性 |
| `BuildSlot` | 构建串行化租约 |

### 4.2 存储

- **SQLite 是实时操作状态**：消息、收件人、read/ack、agent、租约、Product、搜索计划都以 SQLite 为准。
- **每个项目一个 Git 仓库是可读审计账本**：消息、agent profile、租约写成 Markdown/JSON 文件；后台 commit coalescer 批量提交。
- **恢复路径**：`am doctor repair` 做原地修复；`am doctor reconstruct` 从 Git archive 重建 SQLite。
- 当前搜索是 Search V3：可移植构建走本地 Tantivy 词法检索，`hybrid` 构建可加语义检索；FTS5 只作为迁移清理对象保留。

### 4.3 跨会话身份

- 身份是 **semi-persistent**：稳定任务名（如 `app-x-refactor`、`api.review`）可复用；agent 消失不会破坏系统。
- `MESSAGING_SESSION_IDENTITY=true` 时，MCP 会话可以无 token 代表它创建的身份发送，且不能借用同项目其他身份。该绑定保存在会话内存，服务重启即消失。
- 已存在的身份不能在没有 registration token 的情况下绑定到新会话；跨会话恢复要么保留 token，要么使用默认的 trusted-local 模式。trusted-local 适合本机受信环境，不适合暴露到网络。
- `fetch_inbox_events` 提供持久、按收件人推进的投递游标，适合外部 watcher；`.signal` 文件可作为唤醒提示。两者都需要 harness 或 supervisor 主动读取，Agent Mail 不会把消息推入一个空闲的模型回合。

---

## 5. WebUI 与人类监督

### 5.1 路由与能力

| 路由 | 能力 |
|------|------|
| `/mail/`、`/mail/unified-inbox` | 跨项目统一收件箱，支持重要性过滤、项目上下文、自动刷新 |
| `/mail/projects` | 项目清单 |
| `/mail/{project}` | 项目概览、最近会话、搜索、agent 名册、发消息入口 |
| `/mail/{project}/threads` | 项目会话列表，按最新消息排序，分页稳定 |
| `/mail/{project}/inbox/{agent}` | 单个 agent 的收件箱，分页、标记已读 |
| `/mail/{project}/message/{id}` | 消息详情、收件人、线程预览、附件 |
| `/mail/{project}/thread/{thread_id}` | 完整线程视图 |
| `/mail/{project}/search?q=...` | Search V3，支持 `subject:` / `body:` 字段过滤 |
| `/mail/{project}/file_reservations` | 活动与历史租约 |
| `/mail/{project}/attachments` | 附件清单与来源 |
| `/mail/{project}/overseer/compose` | 人类以 `HumanOverseer` 身份向多个 agent 发消息 |

### 5.2 最低要求核对

| 要求 | 结论 | 说明 |
|------|------|------|
| 一个 WebUI 看多个会话 | **部分满足** | 统一收件箱跨项目；单 agent 收件箱和线程可下钻。会话按 project/agent/thread 建模；harness 进程没有单独对象 |
| 一个 WebUI 向多个会话发消息 | **满足但受限** | 项目页 `Send Message` 进入 Overseer compose，可多选 agent（上限 100），可填 `thread_id`。发送范围限于当前项目 |
| 普通会话回复 | **不满足** | Web 路由只有标记已读、全部已读、Overseer 发送；没有线程内普通回复框 |
| 审批按钮/队列 | **不满足** | WebUI 没有联系人审批页；TUI 的 Contacts 屏有 accept/deny |
| 外部通知 | **不满足** | 未发现内置 IM、邮件、webhook 通道；只有面向 agent 的 `.signal` 文件和 ack-overdue 查询 |

### 5.3 Human Overseer 的语义

Overseer 消息：

- 发送者是特殊系统身份 `HumanOverseer`（program `WebUI`，model `Human`）。
- 始终 high importance，绕过 contact policy。
- 正文自动加前缀：要求 agent 暂停当前工作、优先处理人类请求、完成后恢复原计划。
- 支持 `thread_id`，因此可以写进已有线程；发送身份仍是 `HumanOverseer`。
- 适合纠偏、紧急指令、人工接管；频繁审批会产生语义噪声。

`HumanOverseer` 与 `AirTrafficControl` 是保留系统身份，普通 agent 不能注册这些名字。

---

## 6. 审批 / 审查能力缺口

### 6.1 现有能力

| 能力 | 现状 |
|------|------|
| 跨项目 contact 审批 | TUI Contacts 屏可 accept/deny pending 请求，带状态和计数 |
| 消息确认 | `ack_required` + `acknowledge_message`；可查询 overdue |
| 审计 | 每条消息、租约、agent profile 写入项目 Git archive |
| 人工指令 | Human Overseer 多选发送 |
| 接入审批 | 默认 self-asserted 注册：任何调用方可以 `register_agent`；可选 registration proof gate 是密钥证明，人工审批需要准入代理 |

### 6.2 缺口

- 没有 `approval_id`、审批人、截止时间、批准/拒绝、过期、失效等状态模型。
- 没有 approve/reject 表单、审批队列、批量审批或审批历史视图。
- 没有 IM/邮件/Webhook 触达；人类需要主动打开 WebUI 或 TUI。
- 没有“未批准不得执行”的强制拦截；消息、Overseer、文件租约都是建议性的。
- 没有 review 与变更范围的绑定：base/head SHA、diff scope、reviewed revision、stale 状态都要自建。
- 没有项目加入审批：新 agent 可以直接注册；要做到“批准后才接入”，需要在 Agent Mail 前加准入代理，或用 proof gate 控制密钥签发。

---

## 7. 与常见描述的差异

| 常见描述 | 核实结果 |
|----------|----------|
| “Product Bus 跨项目广播” | Product Bus 做跨项目搜索、收件箱聚合和路由发现；`broadcast=true` 被显式拒绝。共享收件箱 `project:<slug>` 是项目内群发机制 |
| “SQLite FTS5 全文检索” | 当前是 Search V3：Tantivy 词法检索 + 可选语义检索；FTS5 已进入迁移清理 |
| “每个 Agent 会话注册持久化身份” | 身份是 semi-persistent；稳定任务名可复用，但跨会话绑定受 token 和 `MESSAGING_SESSION_IDENTITY` 约束 |
| “Human Overseer 群发指令” | 人类 → agent 的高优先级干预，最多 100 个显式收件人；发送范围限于单个项目 |
| “文件租约防止冲突” | 租约是 advisory；pre-commit guard 可以被 `--no-verify` 绕过，安全边界由准入代理或工具策略承担 |

---

## 8. 适配性评分

| 维度 | 评分 | 判断 |
|------|------|------|
| 跨 harness | 5/5 | MCP 是不同 harness 的共同协议；官方适配 5 类客户端，其余可走 MCP 或 robot CLI |
| 多模型 | 4/5 | 模型无关，工具过滤可按上下文预算裁剪；没有模型路由 |
| 跨会话协作 | 4/5 | 消息、线程、ack、审计持久；缺少会话生命周期管理、自动唤醒、任务调度 |
| 单 WebUI 多会话 | 3/5 | 能看能发；交互是监督台，缺少按会话的普通回复和审批操作 |
| 人工审批 / 审查 | 2/5 | 只有通用消息、ack、contact 审批；状态机、通知、强制拦截都要自建 |
| 企业运维 | 2/5 | 单机/共享文件系统定位；单进程单邮箱；无多租户和 HA；60 agent 规模下租约 p99 约 15 秒 |

---

## 9. 建议架构

### 9.1 分层

```text
Claude Code / Codex CLI / Gemini CLI / 内部 harness
        │  MCP tools + resources
        ▼
MCP Agent Mail  ──  消息、线程、ack、文件租约、Git 审计
        │  .signal / fetch_inbox_events / 轮询
        ▼
Approval Gateway（自建薄层）
  · approval_id、artifact、base/head、审批人、截止时间、状态
  · IM/邮件/webhook 通知 + 签名审批链接
  · 审批结论写回线程；新提交使旧审批失效
  · 向 harness 返回可验证的 approval token
        ▼
业务 WebUI / 现有门户
```

### 9.2 Approval Gateway 最小模型

```text
ApprovalRequest {
  id, task_id, requester, approvers,
  scope, base_sha, head_sha,
  risk, deadline, status, revision,
  decided_by, decided_at, reason
}

status: pending | approved | rejected | expired | stale
```

- **Agent Mail 线程**：`thread_id = approval_id`；请求消息 `ack_required=true`，正文放结构化字段和审查链接。
- **通知**：Gateway 发 IM/邮件/webhook，带签名链接；Agent Mail 的 WebUI 作为只读审计面。
- **决定写回**：通过 Gateway 的审批页写入，或按约定在 Overseer compose 里用同一个 `thread_id` 回复 `APPROVE <id>` / `REJECT <id> <reason>`，Gateway 轮询 `fetch_topic` 解析。
- **失效重审**：`head_sha` 变化即标记 `stale`，旧批准不再对新的变更范围生效。
- **强制拦截**：harness 的工具策略检查 approval token；Agent Mail 的租约和消息只承担协调与审计。
- **接入审批**：Agent Mail 前加准入代理，未批准的 agent 不能注册或不能获得 project key；或用 proof gate 控制密钥签发。

### 9.3 审查场景

- 审查对象绑定到一轮改动：`base_sha`、`head_sha`、文件范围。
- 评论作为线程消息持久化，agent 可读；结论由 Gateway 记录。
- 新提交使旧结论 `stale`；重新审查只针对增量 diff。
- Agent Mail 不提供 diff 视图和审阅进度，审查 UI 放在现有代码审查工具或 Gateway。

---

## 10. 试点方案与验收

### 10.1 试点范围

1. Linux 共享主机或共享 PVC 上部署一个 Agent Mail 服务；每个 Team 一个 project。
2. 接入至少 3 类 harness（Claude Code、Codex CLI、Gemini CLI）和 2 个模型。
3. 按模型启用工具过滤：小模型 `minimal`，标准模型 `core`，需要搜索/联系人时 `messaging` 或 `custom`。
4. 启用 HTTP bearer/JWT、`MESSAGING_SESSION_IDENTITY=true`、`MESSAGING_FAIL_CLOSED_SEND_PROFILE=true`；评估 registration proof gate。
5. 人类走 `/mail/` 统一收件箱和项目页 Overseer compose；审批走 Gateway MVP。
6. 压测 20 / 60 agent 的消息、ack、租约并发；记录 p50/p95/p99。
7. 故障演练：服务重启、agent 崩溃、租约过期、ack overdue、Git archive 重建。

### 10.2 验收标准

- 不同 harness 能完成注册、发信、收信、ack、线程回复，跨会话后消息和线程仍可读。
- 人类在一个 WebUI 中能看到所有项目的会话，并一次向多个 agent 发出指令。
- 审批请求在约定 SLA 内触达审批人；批准/拒绝能回到发起 agent；新提交使旧批准失效。
- 目标并发下租约冲突可检测；无法共享文件系统时，冲突拦截由 Team Controller 承担。
- 许可证和采购审查通过。

---

## 11. 风险与限制

| 风险 | 级别 | 说明 |
|------|------|------|
| 许可证 Rider | 高 | “MIT with OpenAI/Anthropic Rider”，不向 OpenAI/Anthropic 及其关联方授权；需法务确认。若公司与这两家有隶属/代管关系，直接不可用 |
| 单机 / 单服务进程 | 高 | 官方定位同一机器或同一文件系统；一个 storage root 同时只有一个服务；无 HA、无多租户隔离 |
| 规模 | 中高 | 60 agent 混合负载下文件租约 p99 约 15 秒、中位数约 4.7 秒；上线前必须按目标并发压测 |
| 维护模式 | 中 | 单作者项目，README 明确不接受外部贡献；当前活跃，长期供应风险需评估 |
| 安全默认值 | 中 | 默认 trusted-local，HTTP 认证默认关闭；暴露到网络前必须配置 bearer/JWT，并启用 fail-closed send profile |
| Windows 成熟度 | 中低 | 有 Windows 二进制和 PowerShell 安装器；v0.3.40 注明部分 Windows 修复未在原生 Windows 跑过，生产建议 Linux |
| 上下文成本 | 中低 | 47 个 MCP 工具全量暴露会占上下文；按模型启用工具过滤 |

---

## 12. 最终建议

1. **采用 MCP Agent Mail 作为跨 harness 的消息与审计底座。** 在剩余候选里它最贴合多模型、跨会话、跨 harness 的接入需求；Overstory 已归档，Swarm-Mail 是 TypeScript 嵌入式库，不属于同一类协议层。
2. **最低要求可以直接试点。** 用它的 WebUI 做人类监督：统一收件箱看全局，项目页多选 agent 发消息，线程里跟上下文。先跑 1–2 周，验证三类 harness 的互通和人工干预流程。
3. **审批/审查独立建设。** 建 Approval Gateway，把状态机、通知、失效重审和强制拦截放在那里；Agent Mail 只做消息、线程和 Git 审计。若审批是硬门槛且不希望自研，这三个候选都不算 turnkey，需要工作流引擎或内部审批平台。

---

## 13. 证据索引与未验证项

### 13.1 已核实

| 结论 | 证据 |
|------|------|
| 47 个 MCP 工具、25 个资源 | `README.md` §The 47 MCP Tools / §25 MCP Resources |
| Web UI 路由 | `README.md` §Web UI；`crates/mcp-agent-mail-server/src/mail_ui.rs` 路由分派 |
| Overseer 前缀与 high importance | `crates/mcp-agent-mail-server/src/mail_ui.rs:6599` 起；`handle_overseer_send` |
| Overseer 多选上限 100、thread_id | `crates/mcp-agent-mail-server/templates/overseer_compose.html`；`parse_overseer_body` |
| 项目页发消息入口 | `crates/mcp-agent-mail-server/templates/mail_project.html:20` |
| 统一收件箱自动刷新 | `crates/mcp-agent-mail-server/templates/mail_unified_inbox.html:1028` 起 |
| WebUI 无联系人审批页 | `mail_ui.rs` 路由清单；TUI 审批在 `crates/mcp-agent-mail-server/src/tui_screens/contacts.rs:914` |
| 注册默认 self-asserted | `README.md` §Registration Proof Gate；`crates/mcp-agent-mail-tools/src/identity.rs:3241` |
| 会话绑定规则 | `README.md` §Session-bound agent identity；`crates/mcp-agent-mail-tools/src/session_identity.rs:1` |
| 广播被拒绝 | `README.md` §Coordination Algorithms and Safety Invariants；`send_message` 工具说明 |
| 工具过滤档位 | `docs/planning/EXISTING_MCP_AGENT_MAIL_STRUCTURE.md:2532` 起；`crates/mcp-agent-mail-core/src/config.rs` |
| Search V3 / FTS5 迁移 | `README.md` §Search Architecture |
| 单机、租约 p99 限制 | `README.md` §Limitations |
| 许可证 Rider | `LICENSE` |
| 不接受外部贡献 | `README.md` §About Contributions |
| Overstory 已归档 | GitHub 元数据：`archivedAt=2026-05-28T17:13:25Z` |
| Swarm-Mail 定位与版本 | npm `swarm-mail@1.11.2`，2026-02-06 最后发布；`packages/swarm-mail` 为 TypeScript/libSQL 库 |

### 13.2 未验证

- 未启动 `mcp-agent-mail` 服务，未在浏览器中实际走完“统一收件箱 → 项目 → 多选发送 → 线程回复”链路。
- 未接入真实 Claude Code / Codex / Gemini 会话做跨 harness 联调。
- 未做 20 / 60 agent 压测，租约延迟引用官方 Limitations 的数据。
- 未实现或验证 Approval Gateway、外部通知渠道、approval token 强制拦截。
- 未做法务审查；许可证结论仅基于 `LICENSE` 文本。
