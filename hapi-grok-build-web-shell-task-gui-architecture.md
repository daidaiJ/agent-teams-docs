# HAPI × Grok Build Proxy：Web Shell、移动端任务工作台与 GUI 体验架构设计

> 文档版本: v1.0
> 日期: 2026-12-15
> 状态: 设计草案
> 参考仓库: 上游 `tiann/hapi`；本地 fork `D:\pro\grok-build-proxy`（产物 `grok2` / grok build proxy）
> 体验与架构参考: ZCode（`zai-org/ZCode`）、DeepSeek Harness Desktop（`deepseek-ai/deepseek-harness`）
> 说明: 本文中的 HAPI 与 grok2 现状来自对两仓库源码的核对；外部产品信息来自其公开仓库与公开资料（见 §12）。协议接口与模块拆分是后续设计提案，尚未做端到端联调运行验证。

---

## 0. 结论

1. **HAPI 已经具备“远程控制与多设备使用”的大部分底座**：hub + Web/PWA + 移动端会话同步、权限审批、计划/待办卡片、任务状态面板、远程终端（xterm.js，支持手机快捷键）、工作区文件浏览与 runner。后续工作是把这些能力组合成“任务工作台”，不需要从零搭一个 Web 前端。
2. **grok2 通过 ACP stdio 接入 HAPI 远程会话，方向可行**；本地 TUI 模式复用 `--session-id` / `--resume`。当前有两个确定的对接缺口：HAPI 固定命令名 `grok`，以及扩展方法命名空间不一致（HAPI 调用 `_x.ai/*`，fork 分发 `x.ai/*`）。
3. **两边同时扩展能显著提升体验**：保留标准 ACP 作为兼容基线，同时协商一层面向 GUI 的 `grok UI` 扩展协议（快照 + 增量事件 + 游标 + 资源引用），让任务树、diff/hunk、终端流、结构化权限、命令表单、子代理和用量面板直接由结构化数据驱动。
4. **ZCode 的核心架构值得复用**：同一个后端同时服务桌面端、浏览器和 TUI/CLI，共享协议包与客户端 SDK，Web 模式支持工作区、端口、局域网监听与访问令牌，并提供 UI Plugin 扩展面。HAPI 的 hub / runner / CLI / web 结构天然对应这一分层。
5. **DeepSeek Harness Desktop 的核心启示是插件化与开箱体验**：基于 Cordis 的插件框架让模型适配器、工具注册表、沙箱、会话日志、调度器和 UI 都可替换，桌面安装包统一内置运行时，插件管理页与自动化调度的内置化降低使用门槛。HAPI 已经通过 `hapi dsh` 支持 DSH 作为 ACP agent，这里借鉴的是其 Desktop 的 GUI 与插件化设计。
6. **产品形态顺序**：先把 grok2 与 HAPI 打通并补齐任务工作台与移动端任务视图；再做桌面端的分栏 Web IDE（文件/编辑器/diff/多标签终端）；最后扩展 UI 插件、插件管理、自动化调度与桌面打包。

---

## 1. 目标与范围

### 1.1 目标

| 优先级 | 能力 | 说明 |
|---|---|---|
| P0 | Web shell / 远程终端 | 电脑上的工作区终端可在浏览器和手机使用；后续能观察和接管 agent 创建的 PTY |
| P0 | 移动端看任务 | 任务状态、等待审批、子代理/后台任务、进度与阻塞原因，一眼可见；不进入对话也能处理 |
| P0 | grok2 + HAPI 兼容基线 | 命令覆盖、扩展命名空间兼容、能力探测、runner 环境统一 |
| P1 | 任务工作台 | todo/计划、工具时间线、子代理树、workflow、后台任务、费用/上下文面板 |
| P1 | 工作区与 diff 审查 | 文件树、只读/可写编辑器、按轮 diff、逐 hunk 接受/拒绝、LSP 诊断 |
| P2 | 协作与分享 | 会话归档、任务报告、分享链接、会话恢复与重放 |
| P2 | 插件与自动化 | UI 插件宿主、插件管理页、定时任务/调度器可视化、自定义面板 |
| P3 | 桌面封装 | PWA 之外的独立桌面壳（可后置），统一安装、本地运行时管理与通知 |

### 1.2 范围边界

- 保留终端优先工作流：本地 TUI、`--resume` 与 HAPI 本地↔远程切换继续是一等能力。
- 支持多设备同时查看同一任务；同一终端会话需要明确单写者控制，避免两个设备同时输入。
- 以本地/局域网/Tailscale/反向代理的自托管为主；多租户 SaaS 不在首期范围内。
- 涉及文件写入、终端输入、插件安装与审批的操作都要服务端强制鉴权，界面隐藏按钮不能当作安全边界。

---

## 2. 参考产品拆解

### 2.1 ZCode（开源 AI 编程工作台）

ZCode 是智谱 Z.ai 开源的 AI 编程工作台，同时提供桌面应用、浏览器界面和终端 Agent。其 README 给出的仓库分层（公开信息，核对时间 2026-12-15）：

| 目录 | 职责 |
|---|---|
| `packages/desktop` | Electron Main / Host / Renderer 与桌面打包 |
| `packages/web` | Web 客户端 |
| `packages/server` | HTTP / WebSocket 服务与远程连接 |
| `packages/zcode-server-cli` | 独立 Server 启动与进程管理 |
| `packages/ui` | 共享 React 组件、hooks 与 Zustand 状态 |
| `packages/services` | 业务服务与持久化 |
| `packages/shared`、`packages/rpc`、`packages/client` | 共享协议/类型、RPC 框架、Agent 客户端 SDK |
| `packages/provider`、`packages/provider-node` | Provider 公共能力与 Node 实现 |
| `apps/zcode-cli` | Agent CLI、TUI、运行时与工具 |

可借鉴的设计点：

1. **一个后端服务，多个前端形态**：`zcode` 无参数进入 TUI，`zcode --web` 启动 Web 服务并托管页面；桌面版与 Web 版复用同一后端和 Agent 运行时。
2. **Web 模式是一等入口**：支持 `--workspace`、`--port`、`--no-open`；默认监听 `127.0.0.1`，局域网访问时 `--host 0.0.0.0` 并默认生成访问令牌，也可用 `--token` 指定；通用服务通过 `ZCODE_SERVER_AUTH_TOKEN` 配置 API/WebSocket 认证。
3. **协议与状态共享**：RPC、共享类型、UI 包、客户端 SDK 独立成包，前端和后端围绕统一契约开发，而不是各自拼接口。
4. **UI Plugin 扩展面**：仓库提供 `UI_PLUGIN.md`，插件通过页面 API 与宿主联调；插件生态可独立提交扩展，同时保留沙箱与审计要求。
5. **打包与分发**：`pnpm build:zcode` 把 CLI/TUI、后端、Web 和原生依赖组装成运行包；桌面版可用 Electron 打包。

### 2.2 DeepSeek Harness Desktop

DeepSeek Harness（DSH）本身是开源 coding agent，HAPI 已通过 `hapi dsh` 将其作为 ACP agent 接入。其桌面端 v0.2 的相关公开资料显示：

1. **插件化的 agent 平台**：DSH 基于 Cordis 插件框架，模型适配器、工具注册表、沙箱、会话日志、调度器以及 UI 都可替换或扩展。
2. **GUI 与 CLI/Web 连续演进**：最早通过 `npx @deepseek-ai/dsh web` 提供 Web 界面，随后桌面安装包内置 Node 运行时，去掉前置环境配置；桌面端提供插件管理页、按 npm 包名安装/禁用/卸载扩展，并把定时自动化调度内置为正式功能。
3. **插件管理与信任提示**：安装、启用、卸载插件在 GUI 内完成；公开资料也明确提示插件供应链与恶意输入风险，需要权限与审计机制。
4. **模型与本地部署自由度**：支持官方 API、任意 OpenAI 兼容端点及本地推理，强调数据可控与离线路径。

### 2.3 对本项目的映射

| 参考设计 | 本项目对应物 | 需要补的能力 |
|---|---|---|
| ZCode `packages/server` + `zcode-server-cli` | HAPI hub + runner | hub 增加任务投影事件流、资源/Blob 接口、工作区 diff/编辑 API |
| ZCode `apps/zcode-cli` | grok2 `xai-grok-shell` / pager | 抽出运行时 service 层，让 TUI、CLI、ACP 与 GUI 扩展共享同一接口 |
| ZCode `packages/shared/rpc/client` | HAPI `shared/src` + ACP 扩展 | 建立两边共享的 `grok UI` 协议 schema 与一致性测试 |
| ZCode `packages/ui` / `web` / `desktop` | HAPI `web/src` + PWA | 任务工作台、分栏布局、编辑器/diff、UI 插件宿主、桌面封装（后置） |
| ZCode `--web` 局域网与令牌 | HAPI `--host 0.0.0.0` + `HAPI_PUBLIC_URL` + token | 保持多设备直连，同时补充反代/HTTPS/PWA 安装的说明与默认安全策略 |
| DSH Desktop 插件管理与调度 | grok2 插件/工作流/loop + HAPI 设置页 | 插件管理 UI、能力授权、调度任务页面、插件包安装生命周期 |
| DSH 桌面一体安装包 | HAPI hub/runner 二进制分发 | 可后置为桌面壳或一键启动器 |

---

## 3. 现状盘点

### 3.1 HAPI 侧

HAPI 是包在 AI coding agent 外面的 wrapper，核心组成：

- **CLI / 本地与远程模式**：`hapi grok` 本地模式启动 Grok TUI，通过 `--session-id` 或 `--resume` 复用 HAPI 会话 UUID 与 Grok 原生会话 ID；远程模式通过 `grok --cwd ... agent stdio` 启动 ACP 后端，切换本地/远程时用同一个原生会话 ID 恢复。
- **ACP 后端**：`AcpSdkBackend` 处理 `session/new` / `session/load`、MCP server 注入、权限请求、模型/推理强度配置、会话更新、可用命令更新、rewind/fork 扩展探测（`_x.ai/rewind/points`、`_x.ai/rewind/execute`、`_x.ai/session/fork`）以及 `_x.ai/settings/update` 监听。
- **Web Shell 与终端**：`web/src/routes/sessions/terminal.tsx` 已使用 xterm.js，支持桌面与移动端紧凑控制键、直接把终端片段加入 composer 草稿；socket 通道有 `terminal:open/write/resize/close` 等事件。README 将“Terminal Anywhere”列为正式能力。
- **工作区文件能力**：`hapi runner start --workspace-root <path>` 允许从 Web 浏览受限文件树并在子目录启动会话；Web 侧已有 `routes/sessions/files.tsx`、`file.tsx`。未配置时目录浏览/启动接受任意路径（文档也提示了这一点），生产使用应配置 allowlist。
- **任务/状态 UI**：已有计划与待办卡片组件（`UpdatePlanView`、`TodoWriteView`、`ExitPlanModeView` 等）、`SessionStatusPanel`、`SessionAttentionIndicator`、work graph 相关 hub 处理逻辑，以及会话 job/peer session 等机制。
- **多设备与移动端**：hub 提供 REST + SSE 给 Web/PWA 与原生客户端；消息分页协议包含游标、epoch、快照头、按需窗口和历史上下文；多设备通过 hub 同步会话状态与审批。
- **已有 DSH 接入**：HAPI 支持 `hapi dsh`（ACP，`dsh --profile acp` 或配置的 server），说明其 ACP 适配器已能承载非 Grok agent，后续 GUI 扩展应保持这种 flavor 可扩展性。

### 3.2 grok-build-proxy fork 侧

fork 保留上游 CLI / ACP / 会话存储 / 配置结构，并扩展了 agent runtime 与大量私有 ACP 扩展：

- **CLI / 进程入口**：`xai-grok-pager/src/app/cli.rs`、`xai-grok-pager-bin/src/main.rs`；保留 `--cwd`、`--model`、`--reasoning-effort`、`--session-id`、`--resume`、`--permission-mode` 以及 `agent stdio`；`grok models` 输出格式（`Default model:` / `Available models:` / `*` / `-`）与 HAPI 解析器一致。
- **会话与 ACP 运行时**：`xai-grok-shell/src/session/acp_session*.rs`、`agent/mvp_agent/acp_agent.rs`；支持模型配置项、权限/计划模式、可用命令更新、MCP servers、session/load、会话 fork/rewind。
- **私有扩展**（`acp_agent.rs` 与 `extensions/`）：
  - 终端：`x.ai/terminal/create|kill|output|wait_for_exit|release|background`、`x.ai/terminal/pty/create|load|resize|list|input`
  - 任务/子代理：`x.ai/task/*`、`x.ai/subagent/*`、`x.ai/session_summaries/*`
  - 会话与状态：`x.ai/session/{info,close,list,updates,state,import,load_history,search,fork,rename,delete,...}`、`x.ai/session/usage`、`x.ai/session/update`
  - 文件与代码：`x.ai/fs_notify`、`x.ai/fs`、`x.ai/git`、`x.ai/pr`、`x.ai/hunk_tracker`、`x.ai/lsp_*`、`x.ai/rewind/*`
  - 其它：hooks/plugins/skills/feedback/recap/share/workflow/loop/后台任务等。
- **运行时增强**：上下文压缩、工具输出压缩、replay diet、memory、Code Mode、workflow、hook、LSP、调度与 loop 等都在 `xai-grok-shell` 内生效，ACP 远程会话可以自然继承；纯 pager/TUI 的交互面板（主题、状态栏、rewind 分支树 UI、部分弹窗视图）不会自动出现在 HAPI Web 中。

### 3.3 当前缺口

| 缺口 | 现状 | 影响 |
|---|---|---|
| 命令名固定 | HAPI 通过 `getAgentLaunchCommand('grok')` 启动 `grok`，没有 `HAPI_GROK_PATH` 一类的环境覆盖 | fork 产物名 `grok2`，需要 shim 或改 HAPI；Windows 下 `.cmd` shim 还涉及参数转义 |
| 扩展命名空间不一致 | HAPI 调用 `_x.ai/*`，fork 分发 `x.ai/*`；fork 仅处理 `_x.ai/session/update` 别名 | rewind/fork 能力探测失败，Web 隐藏对应 UI；部分通知链路缺失 |
| Auto 权限模式探测 | HAPI 看初始化 `availableCommands` 是否含 `auto`，以及 `_x.ai/settings/update`；fork 当前未通过 ACP 暴露 `auto` 命令/通知（`auto` 是 pager 侧保留键） | HAPI 的 Auto 模式选项可能不可用；可先用 `always-approve` 或 fork 配置 `default_auto_mode` |
| 结构化投影缺失 | HAPI 主要消费通用 ACP 消息与工具事件；fork 的 task/subagent/terminal/usage 扩展尚未统一桥接 | 任务面板、子代理树、费用/上下文面板无法直接做丰富展示 |
| 编辑器与 diff 面板缺失 | 已有文件浏览与终端，但缺少工作区编辑器、按轮 diff review、hunk 操作 | 距 ZCode / DSH Desktop 的 IDE 体验仍有差距 |
| 共享协议与插件面缺失 | 两仓库没有共享 schema 包；HAPI 未提供 UI 插件宿主与管理页 | 扩展一变就要两端手改，插件生态难形成 |
| 多设备事件持久化不足 | 会话消息有分页/epoch；任务/终端等新事件尚无统一的投影日志 | 手机切后台/重连时状态恢复依赖重拉全部状态 |

---

## 4. 目标架构

### 4.1 总览

```text
┌──────────────────────────────────────────────────────────────┐
│  Web / PWA / Desktop Shell / Native (可选)                   │
│  ├─ 桌面：会话 │ 对话 │ 文件/编辑器 │ Diff │ 终端 │ 任务/子代理 │
│  └─ 移动：任务 │ 对话 │ 文件 │ 终端 │ 审批                     │
└───────────────▲──────────────────────────────────────────────┘
                │ HTTP REST / SSE / WebSocket（认证、游标、按需分页）
┌───────────────┴──────────────────────────────────────────────┐
│  HAPI Hub：控制面 + 投影层                                    │
│  ├─ 会话/消息库、任务投影日志、Epoch/游标                    │
│  ├─ Blob/资源引用存储（图片、大文件、产物）                   │
│  ├─ Auth/Namespace/设备与多端 fanout                         │
│  └─ 工作区访问策略与审批审计                                  │
└───────────────▲──────────────────────────────────────────────┘
                │ CLI/runner 连接（Socket.IO/REST，单连接）
┌───────────────┴──────────────────────────────────────────────┐
│  HAPI Runner / CLI：grok2 适配层                             │
│  ├─ 启动与管理 grok2 子进程，注入 MCP bridge                │
│  ├─ ACP 标准方法 + grok UI 扩展适配                          │
│  └─ 本地 TUI 模式与远程模式切换                              │
└───────────────▲──────────────────────────────────────────────┘
                │ ACP JSON-RPC over stdio + 可选大载荷通道
┌───────────────┴──────────────────────────────────────────────┐
│  grok2 Agent Runtime（fork）                                 │
│  ├─ Runtime service layer（提案：任务/权限/文件/终端/模型/用量）│
│  ├─ 会话、turn、压缩、memory、调度、workflow、subagent、loop  │
│  ├─ 工具层：FS、Shell/PTY、LSP、Git/JJ、MCP、Code Mode        │
│  └─ 适配器：TUI / CLI / ACP / grok UI 扩展                    │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 分层职责

| 层 | 拥有什么 | 不拥有什么 |
|---|---|---|
| grok2 runtime service | 执行状态：turn、工具、PTY、文件变更、子代理、workflow、调度、审批策略、用量 | 多设备认证、UI 状态、长期归档 |
| HAPI runner / CLI adapter | 子进程生命周期、ACP 连接、能力协商与降级、本机工作区访问 | 生成 agent 业务状态、渲染 UI |
| HAPI hub | 会话与消息持久化、事件投影与游标、Blob、fanout、鉴权、workspace allowlist、审计 | 决定工具是否运行；最终执行仍在 grok2 |
| Web / 移动端 / 桌面客户端 | 视图状态、交互、按需分页、虚拟列表、本地缓存、乐观更新 | 直接访问宿主文件系统或绕过 hub 鉴权 |

关键原则：

1. **执行期唯一事实源在 grok2**；hub 保存“UI 需要的可重放投影”；客户端只保存视图与缓存。
2. **一个 agent 会话只与服务它的 runner 建立连接**，由 hub 向多个 Web/移动客户端 fanout，agent 不直接暴露给局域网设备。
3. **TUI/CLI/ACP/GUI 共享 runtime service**：新能力实现一次，三个适配器复用，避免 TUI 有一份逻辑、ACP 再写一份。
4. **控制面与大载荷分离**：状态、审批、事件走有序 JSON-RPC；终端输出、文件内容、diff 详情、图片等走 hub 资源接口或分块流。

---

## 5. 协议设计：ACP 基线 + `grok UI` 扩展

### 5.1 兼容原则

- 标准 ACP 继续承担：initialize、session/new、session/load、session/prompt、权限请求、配置项、session/set_mode、session/update、MCP servers。
- 对上游 Grok 或未实现扩展的 HAPI 版本，自动退回标准 ACP 界面。
- 本地 TUI 模式继续直接运行 grok2 TUI，不依赖扩展协议。
- 两边都维护能力矩阵与契约测试；升级上游时以“ACP 降级路径不退化”为硬约束。

### 5.2 能力握手

在 ACP `initialize` 的 `_meta` 中协商，保留未知字段：

```json
{
  "clientInfo": { "name": "hapi", "version": "..." },
  "clientCapabilities": {
    "_meta": {
      "grokUi": {
        "versions": [1],
        "features": [
          "tasks", "permissions-v2", "files-diff", "terminal-stream",
          "command-forms", "usage", "subagents", "blobs"
        ],
        "limits": { "maxEventBytes": 262144 }
      }
    }
  }
}
```

agent 在 `initialize` 响应中返回 `_meta.grokUi`：

```json
{
  "version": 1,
  "features": { "tasks": true, "files-diff": true, "terminal-stream": true },
  "limits": { "maxInlineBytes": 131072, "creditWindow": 64 }
}
```

规则：

- 缺省能力视为不支持，客户端隐藏对应入口。
- 扩展方法统一版本化；规范内部命名采用 `x.ai/gui/v1/...`，兼容层同时接受 `_x.ai/gui/v1/...` 形式（与 §3.3 的命名空间修复一起做）。
- 每个字段有明确 JSON Schema；未知字段忽略，未知方法返回 `methodNotFound` 或专用 `unsupported` 错误，不导致会话失败。

### 5.3 快照、增量与游标

```text
x.ai/gui/v1/snapshot   { sessionId } -> {
  sessionId, rev, seq,
  session: { status, cwd, model, effort, permissionMode, context, usage },
  tasks: { todos: [...], plan: {...}, background: [...], schedules: [...] },
  agents: { active: [...], tree: {...} },
  permissions: { pending: [...] },
  files: { changed: [...], watchRoots: [...] },
  terminals: [{ id, title, cwd, cols, rows, state }],
  commands: [...],
  limits: {...}
}
x.ai/gui/v1/subscribe  { sessionId, afterRev? } -> 后续 event 通知
x.ai/gui/v1/ack        { sessionId, rev } -> 消费确认 / 流控
```

事件格式：

```json
{
  "sessionId": "...",
  "rev": 128,
  "kind": "tasks.delta",
  "payload": { "changed": ["..."] }
}
```

约束：

1. **单调 rev / seq**：同一会话内单调递增；客户端检测到缺口或 epoch 变化时重新拉 snapshot。
2. **事件日志与重放**：hub 按会话保存近期事件（至少覆盖 PWA 后台挂起/网络重连窗口），超限时以“取最新快照”兜底。
3. **只发增量**：状态变化按域拆分，避免每次全量发送 tasks/files/terminals。
4. **大载荷引用**：大于阈值的内容只发送 `resourceId`、hash、摘要与大小；客户端通过 hub 的 `/resources/:id` 或分块接口按需读取。
5. **流控**：终端输出、持续 token 流使用 credit/ack；客户端慢时 agent 侧合并或暂停推送，不能无限增长内存。

### 5.4 扩展域草案

| 域 | 方法 / 事件 | 数据 | UI 落点 |
|---|---|---|---|
| 会话与模型 | `session-state`、`set-model`、`set-effort`、`compact`、`cancel`、`steer` | 模型、推理强度、上下文占用、费用、压缩状态 | 顶栏、成本/上下文面板、移动端状态 |
| 任务 | `tasks.snapshot`、`tasks.delta`、`task.*` | todo、计划、后台任务、调度、阻塞原因 | 任务看板、手机“任务”Tab、通知 |
| 子代理/工作流 | `agents.tree`、`agents.delta`、`workflow.pause/resume/stop` | 子代理状态、父会话、子会话入口、workflow 进度 | 子代理树、工作流详情、打开子会话 |
| 权限 v2 | `permission.request`、`permission.respond`、`permission.cancel` | 工具、命令、cwd、diff 预览、风险、理由、允许范围 | 多端审批卡片；只允许一次/会话/始终等选项 |
| 文件与 diff | `files.changed`、`diff.get`、`hunk.review`、`file.read/write` | 变更文件、base/head、hunk、LSP 诊断、内容引用 | 文件树、编辑器、diff 审查 |
| 终端 | `terminal.list`、`terminal.stream`、`terminal.input/resize`、`terminal.kill` | PTY ID、尺寸、输出块、退出码、状态 | 多标签终端、手机快捷键盘；agent 终端可观察/接管 |
| 命令与技能 | `commands.list`、`command.invoke`、`command.form` | 名称、说明、参数 schema、表单、执行状态 | 命令面板、手机按钮/选择器 |
| 产物与分享 | `artifacts.*`、`share.*`、`recap.*` | 文件/截图/报告引用、归档、导出 | 产物抽屉、分享页、任务总结 |
| 插件与设置 | `plugins.*`、`schedules.*` | 插件列表/状态/权限、调度任务 | 插件管理页、自动化面板 |

### 5.5 与现有 fork 扩展的关系

优先适配已有扩展，避免重复造接口：

- 终端：桥接 `x.ai/terminal/pty/*` 与 ACP 标准终端能力；HAPI 现有 `/terminal` socket/PTY 保留作为工作区 shell。
- 文件/diff：桥接 `x.ai/fs_notify`、`x.ai/fs`、`x.ai/git`、`x.ai/pr`、`x.ai/hunk_tracker`、`x.ai/lsp_*`。
- 任务/子代理：桥接 `x.ai/task/*`、`x.ai/subagent/*`、`x.ai/session_summaries/*`、workflow/loop/后台任务事件。
- 会话分支：桥接 `x.ai/session/fork`、`x.ai/rewind/*`（并补 `_x.ai` 别名）。
- 用量/状态：桥接 `x.ai/session/usage`、`x.ai/session/state`、`x.ai/session/updates`。
- 统一入口：在 fork 增加聚合实现（例如 `x.ai/gui/v1/snapshot` 组合上述查询并返回统一 `rev`），HAPI 侧只实现一个适配器，不再逐个探测多个私有方法。

---

## 6. 体验设计

### 6.1 桌面端：IDE 式任务工作台

布局建议（桌面宽屏）：

```text
┌───────────┬───────────────────────────┬─────────────────────────┐
│ 导航/会话  │  对话 / 工具时间线          │  任务与代理              │
│ 机器/工作区 │  输入框 / 审批卡片          │  Todo / 子代理 / 工作流  │
│ 搜索      ├───────────────────────────┼─────────────────────────┤
│ 设置/插件  │  文件树 + 编辑器 / Diff     │  成本 / 上下文 / 产物    │
│           │  终端（多标签）             │                         │
└───────────┴───────────────────────────┴─────────────────────────┘
```

体验要点：

- **对话与任务联动**：点击任务卡/工具卡中的文件路径或 hunk，右侧打开对应文件/diff；点击子代理卡片打开子会话或详情。
- **diff 审查优先**：按 turn 展示变更文件列表，逐文件已审进度，逐 hunk 接受/拒绝；与 fork 的 hunk tracker、git/jj、LSP 诊断联动。
- **终端可观察可接管**：工作区 shell 和 agent 执行的命令都能在终端面板看到；输出可折叠、搜索、复制到 composer。
- **审批上下文充分**：权限卡片展示将要执行的命令/修改的 diff/风险/理由，支持多端同步与撤销；操作完成给出明确结果。
- **命令面板**：结构化展示 slash commands、skills、workflow、调度任务；参数用表单而非让用户猜格式。
- **终端优先保留**：同一会话可在终端 TUI 与 Web 之间切换，带同一条原生会话历史。

### 6.2 移动端：任务优先而非编辑器优先

移动端（PWA + 原生客户端）保持单栏 + 底部 Tab：

| Tab | 内容 | 关键交互 |
|---|---|---|
| 任务 | 会话列表、运行中/等待审批/已完成分组、任务进度摘要 | 一键批准/拒绝、查看阻塞原因、打开子代理 |
| 对话 | 会话消息、工具卡片摘要、输入框 | 语音/文本、排队消息、取消、steer（若支持） |
| 文件 | 变更文件、只读预览、小范围编辑/确认 | 按需拉取 diff，避免加载整仓库 |
| 终端 | 远程 shell、agent 终端列表 | 快捷按键、复制片段到 composer、重连恢复 |
| 审批 | 待处理权限/问题队列 | 批量处理、风险说明、查看命令/diff |

体验要点：

- **通知与注意力**：等待审批、任务结束、子代理需要输入时推送；通知可直达对应审批或任务卡。
- **轻量首屏**：会话/任务摘要只拉必要字段；消息沿用现有分页（冷启动 20 条，上滑 200/页，内存窗口 400–800 条）；大量工具输出折叠/按需展开。
- **断线恢复**：SSE 重连带游标；切后台回来先取事件缺口，再补消息；失败状态显式展示，不自动重放不确定操作。
- **多设备协同**：审批和发送消息幂等；终端输入采用单写者锁与提示，避免争抢。
- **PWA**：安装、Passkey、推送需要 HTTPS；局域网纯 HTTP 仍可通过浏览器 + token 使用。

### 6.3 任务与代理监控

- **任务卡结构**：标题、状态、当前步骤、耗时、阻塞原因、负责人/会话、关联文件、子任务数量。
- **子代理/工作流树**：显示层级、状态、进度、等待审批、失败原因；点击进入子会话或展开日志。
- **后台与调度**：内置任务列表展示 loop/schedule/后台进程；支持暂停、恢复、停止、查看上次结果与下次触发时间（参考 DSH 调度器与 fork 的调度/loop 能力）。
- **全局看板（可选）**：跨会话展示运行中任务、等待人工处理的队列、最近完成与失败；适合多任务并行时使用。

### 6.4 工作区、编辑器与审查

- 文件树来自 runner 的 workspace allowlist；只展示允许范围内路径。
- 编辑器默认只读；进入可写模式需显式授权或逐次确认，写操作走审批与审计。
- 变更视图区分“本轮 agent 改动”“未提交改动”“整个分支”；可复用现有审查研究中的范围收窄与 stale 失效思路（见同仓库 `vscode-vibe-coding-change-review-fork-evaluation.md`）。
- 评论/hunk 决策要能回到 agent 上下文：拒绝 hunk 或添加行内评论时，形成结构化反馈投递给会话，而不是只留在 UI。

### 6.5 插件与自动化

- **UI 插件宿主**：插件以受限 iframe/web component + 明确 API 的形式运行，声明所需能力（读取会话摘要/文件只读/发送消息/调用命令/显示面板）；宿主管理安装、更新、启停与权限。
- **插件管理页**：列表、来源、版本、权限、启停、卸载、错误日志；本地插件与 npm/Git 分发可后置。
- **Agent 插件/技能**：沿用 fork 的 plugins/skills/workflow 机制；UI 只暴露元数据与调用入口。
- **调度器 UI**：展示 schedule/loop 任务、历史运行、下次触发、手动触发；写操作需审批。
- **安全提示**：插件安装页明确风险与权限清单，默认关闭自动更新或要求确认（参考 DSH Desktop 的插件管理与风险提示）。

---

## 7. 落地路线

### Phase 0：兼容基线与验证

交付：

1. HAPI 增加 grok 可执行文件覆盖（如 `HAPI_GROK_PATH` / `HAPI_GROK_COMMAND`），覆盖本地启动、远程启动、模型探测与可用性检查。
2. fork 在 ACP 扩展分发层接受 `_x.ai/*` 别名（或 HAPI 侧双命名空间探测），修复 `_x.ai/rewind/*`、`_x.ai/session/fork`。
3. 补齐 auto 权限模式的可探测性（通知或可用命令），或明确映射到 `always-approve` / `default_auto_mode`。
4. runner 环境统一：`GROK_HOME`、`GROK_CODEMODE`、模型配置、MCP/提示词环境；Windows 下直接 spawn `grok2.exe`。
5. 端到端验证：本地 TUI ↔ Web 远程切换、session/load、权限审批、模型/推理强度切换、fork/rewind、MCP bridge、工作区信任、文件/终端。

验收：手机浏览器完成一次“启动会话 → 审批 → 看结果 → 切回本地继续”；上游 grok 与无扩展 HAPI 仍可降级运行。

### Phase 1：任务工作台与移动端任务视图

交付：

1. fork 增加 `grok UI` v1 聚合快照/事件（先接 tasks/agents/session/permissions）。
2. hub 增加任务投影事件存储、游标补发、资源引用与 SSE 事件类型。
3. Web 增加任务看板/子代理树/工作流详情；移动端增加“任务”Tab 与审批队列。
4. 权限 v2 结构（命令、diff 预览、风险、允许范围）与多端同步。

验收：10 个并发子任务的会话在手机上能看到层级、阻塞原因与审批并操作；断网 30 秒重连后状态无丢失、无重复执行。

### Phase 2：Web IDE 面板与 diff 审查

交付：

1. hub/runner 文件 API：读取、写入（受 allowlist）、监听、diff、hunk 操作。
2. Web 分栏布局、文件树、编辑器（CodeMirror/Monaco）、按轮 diff、hunk 审查与评论反馈。
3. 多标签终端与 agent PTY 流；终端片段加入 composer。
4. LSP 诊断与 git/jj 状态接入。

验收：桌面端完成“打开仓库 → 看 agent 修改 → 逐 hunk 接受/拒绝 → 在终端跑测试 → 把终端片段发给 agent”的闭环；手机端可只读查看变更与审批。

### Phase 3：插件、调度与体验完善

交付：

1. UI 插件协议与宿主、插件管理页、权限模型。
2. 调度/自动化页面接入 fork scheduler/loop/workflow。
3. 分享/归档/会话 recap、任务报告导出。
4. 可选桌面封装（PWA 之外的一键启动器/Electron/Tauri）与自动更新。

验收：安装一个本地 UI 插件并在会话中打开面板；创建一个定时任务并由桌面/手机查看运行历史；插件权限被正确限制。

### Phase 4：协同优化与规模化

- 事件合并、流控、资源分块、断线补发压测。
- 多设备冲突策略（终端单写者、审批幂等、乐观消息回滚）。
- 协议版本兼容矩阵与自动化契约测试；对上游同步的 CI 检查。
- 可选：团队/命名空间协作、只读分享页、审计导出。

---

## 8. 代码落点建议

### 8.1 HAPI 侧

| 模块 | 建议改动 |
|---|---|
| `cli/src/agent/agentLaunchCommand.ts`、`cli/src/grok/*` | 支持 grok 命令环境覆盖；统一启动/探测/可用性检查；补齐扩展能力探测与协商 |
| `cli/src/agent/backends/acp/AcpSdkBackend.ts` | 接受双命名空间扩展调用；接入 `grok UI` 事件与工具卡片增强；保留标准 ACP 降级 |
| `hub/src/sync/`、`hub/src/web/routes/`、`hub/src/store/` | 任务投影事件日志、游标补发、资源/Blob 路由、文件/diff/终端 API、权限 v2 事件；审批幂等与审计 |
| `web/src/lib/message-window-store.ts` | 延续按需分页；任务/终端/文件事件单独增量存储，避免把大载荷塞进消息窗口 |
| `web/src/routes/sessions/{terminal,files,file}.tsx`、`components/ToolCard/views/*`、`SessionStatusPanel.tsx` | 复用现有终端/文件/计划卡片；新增任务看板、diff 审查、工作区编辑器、分栏布局与插件宿主 |
| `shared/src/` | 新增任务、资源、扩展事件、插件权限等 schema；与协议包共享生成类型 |
| 新增包（建议） | `protocol/`（JSON Schema + 生成类型 + 契约测试样本），供 HAPI 与 grok2 共用 |

### 8.2 grok-build-proxy 侧

| 模块 | 建议改动 |
|---|---|
| `crates/codegen/xai-grok-shell/src/agent/mvp_agent/acp_agent.rs` | 统一扩展命名空间别名；注册 GUI 扩展与事件发射；声明 `initialize._meta.grokUi` 能力 |
| `crates/codegen/xai-grok-shell/src/extensions/` | 复用/组合 `terminal`、`task`、`subagent_message`、`fs`、`git`、`pr`、`hunk_tracker`、`lsp_*`、`usage`、`session_state`、`rewind` 等；新增聚合快照模块（提案） |
| `crates/codegen/xai-grok-shell/src/session/` | 抽出 runtime service / event bus 边界，让 TUI、CLI、ACP、GUI 扩展消费同一状态；统一 rev 与事件 order |
| `crates/codegen/xai-grok-pager/src/app/cli.rs`、`xai-grok-pager-bin/src/main.rs` | 保持 CLI 兼容；确认 `--cwd`、`--model`、`--reasoning-effort`、`--session-id`、`--resume`、`--permission-mode` 与 HAPI 映射一致 |
| `crates/codegen/xai-grok-pager/src/models.rs`、`acp/model_state.rs` | 保持 `models` 输出与 `modelState` / config option 一致，确保自建 provider 模型在 HAPI 可见 |
| 共享协议 | 与 HAPI `protocol/` 同源生成 Rust serde 类型；添加契约测试与版本兼容测试 |

### 8.3 建议目录/包划分

```text
protocol/
  grok-ui/v1/schema/*.json      # 共享 JSON Schema（任务/权限/文件/终端/命令/插件）
  fixtures/*.json               # 双侧契约测试样本
  README.md                     # 版本协商、降级规则、兼容矩阵

grok2:
  runtime → service API → adapters (tui / acp / grok-ui)

hapi:
  grok adapter → hub projections → web routes/components → plugin host
```

---

## 9. 安全、部署与多设备

1. **局域网默认关闭**：`hapi hub` 默认监听 `127.0.0.1`；通过 `hapi hub --host 0.0.0.0 --port 3006` 或 `HAPI_LISTEN_HOST=0.0.0.0` 开启，`HAPI_PUBLIC_URL=http://<LAN IP>:3006` 用于链接/二维码/通知。
2. **令牌即全权**：`cliApiToken` 可控制所有会话；局域网 HTTP 明文传输，仅在可信网段开放并配置防火墙。PWA 安装、Passkey、推送需要 HTTPS 反代 `HAPI_PUBLIC_URL` 一致性；外部访问可用 Tailscale 或反向代理。
3. **工作区隔离**：runner 使用 `--workspace-root` allowlist；文件 API、终端 cwd、agent 子进程 cwd 均在 allowlist 内校验；路径规范化后防穿越。
4. **执行审批服务端强制**：终端命令、文件写入、hunk 应用、插件安装都记录审计并需要权限；审批状态以 hub 记录为准，多端响应去重（幂等）。
5. **终端与 agent PTY 单写者**：Web 终端输入需要租约/锁，其他设备可观看并提示被占用；agent 终端与用户终端分开展示，避免误输入。
6. **敏感数据**：协议事件不放 API key、cookie、完整环境变量；大输出与图片经 Blob 接口并设 TTL/大小上限；fork 侧已有凭证边界策略沿用。
7. **插件安全**：插件清单声明权限，宿主按能力开放；安装/升级显示来源与权限；默认不自动执行安装脚本；参考 DSH Desktop 对第三方插件的风险提示。
8. **离线与恢复**：hub 持久化会话与投影事件；客户端不需要本地全量历史，按游标和按需分页拉取；重连时先快照/补事件再恢复 SSE。

---

## 10. 验证计划

### 10.1 兼容矩阵

| 组合 | 预期行为 |
|---|---|
| fork grok2 + 扩展版 HAPI | 启用 `grok UI` 全部能力：任务、diff、终端、权限 v2、命令表单 |
| fork grok2 + 原版 HAPI | 标准 ACP 降级；rewind/fork 因命名空间问题隐藏（修复别名后可解锁） |
| 上游 grok + 扩展版 HAPI | 扩展协商失败，退回标准 ACP；核心聊天、审批、恢复可用 |
| 上游 grok + 原版 HAPI | 现状基线，不应被改动破坏 |

### 10.2 端到端场景

1. 本地 TUI 启动会话 → 手机发消息触发切换到远程 → 审批一次权限 → 切回本地 TUI 继续，历史一致。
2. 断网/切后台 30 秒 → 恢复后消息、任务、审批、终端状态无丢失、无重复副作用。
3. 两台设备同时打开同一会话：消息同步；审批一端处理后另一端消失；终端输入有租约提示。
4. 大会话（数千消息、数十工具大输出）：首屏 20 条快速渲染；上滑加载 200/页；跳转旧消息走上下文接口；内存窗口受控。
5. 权限负向测试：路径穿越、allowlist 外写入、终端越界 cwd、伪造审批响应、插件越权读取。
6. 移动端桌面端双视口验证：布局、触摸快捷键、通知跳转、审批可用性。
7. 扩展缺失测试：模拟 `_x.ai` 别名缺失、modelState 缺失、auto 命令缺失，确认降级界面与命令探测仍正常。

### 10.3 性能指标（建议）

- 首屏会话打开：任务摘要 + 最新消息在可交互时间内显示；不以全量历史为前置条件。
- 终端流：按 ack/credit 限流，慢客户端不导致 agent 内存增长；输出块合并发送。
- 任务事件：增量事件小于消息窗口；快照大小与任务数量线性，超限分页/摘要。
- 文件/diff：按文件与 hunk 分页；大文件以资源引用按需读取。

---

## 11. 待决策问题

| 问题 | 选项 | 建议 |
|---|---|---|
| 扩展命名空间 | 以 `x.ai/gui/v1` 为准并兼容 `_x.ai`；或反向 | 以 fork 现有 `x.ai/*` 为主，双方同时兼容两种前缀；在共享协议文档中固定 |
| 大载荷通道 | 全部走 ACP stdio 分块；或本地 Unix socket/HTTP 旁路 | 首期走 ACP 事件 + hub 资源引用；终端流若吞吐不足再引入 runner↔grok2 本地旁路 |
| UI 插件实现 | iframe + 自定义 API；Web Component；编译进主包 | 首期 iframe 沙箱 + 权限声明，便于隔离与安装 |
| 桌面端形态 | PWA 为主 + 可安装桌面壳；或立即做 Electron/Tauri | 先做 PWA 与桌面浏览器分栏，桌面壳在插件/能力稳定后推进 |
| 共享 schema 位置 | 两个仓库各自维护；或独立协议包/子模块 | 独立 `protocol/` 包或 git submodule，生成 Rust/TS 类型并跑双侧契约测试 |
| auto 权限模式 | fork 补 ACP 暴露；或 HAPI 映射到 always-approve | 两边都做：fork 暴露能力，HAPI 保留降级映射 |

---

## 12. 参考资料

- HAPI 上游仓库：<https://github.com/tiann/hapi>
  - 文档：`docs/guide/agents.md`、`docs/guide/pwa.md`、`docs/guide/installation.md`、`docs/guide/authentication.md`、`docs/api/client-contract/pagination.md`
  - 关键实现：`cli/src/grok/`、`cli/src/agent/backends/acp/AcpSdkBackend.ts`、`hub/src/`、`web/src/routes/sessions/{terminal,files,file}.tsx`、`web/src/lib/message-window-store.ts`
- 本地 fork：`D:\pro\grok-build-proxy`
  - 关键实现：`crates/codegen/xai-grok-shell/src/agent/mvp_agent/acp_agent.rs`、`crates/codegen/xai-grok-shell/src/extensions/`、`crates/codegen/xai-grok-pager/src/app/cli.rs`、`crates/codegen/xai-grok-pager/src/models.rs`
- ZCode 开源仓库：<https://github.com/zai-org/ZCode>（README 的目录结构、`zcode --web` 参数、Web 认证与 `UI_PLUGIN.md` 说明；核对日期 2026-12-15）
- ZCode 项目页：<https://zcode.z.ai/>
- DeepSeek Harness 仓库：<https://github.com/deepseek-ai/deepseek-harness>
- DeepSeek Harness 官方页：<https://www.deepseek.com/en/harness/>
- DeepSeek Harness Desktop 介绍（插件框架 Cordis、插件管理、调度与桌面打包）：<https://byteiota.com/deepseek-harness-desktop-open-source-coding-agent>
- 同仓库相关审查设计：`vscode-vibe-coding-change-review-fork-evaluation.md`、`grok-build-memory-management-design.md`
