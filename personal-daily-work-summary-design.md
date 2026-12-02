# 个人每日工作日报系统设计：多源采集、证据链与成本控制

> 文档版本: v1.0
> 日期: 2026-12-02
> 状态: Design
> 范围: 个人自用日报；数据源为 lark-cli（飞书日历、任务、会议与纪要）、本地 Git 仓库、Claude Code / Codex / Grok 等 agent 会话，可选工作文档目录；输出 Markdown 草稿，按需发布到飞书文档或群
> 证据: GitHub 项目调研与源码核对：today-done、ai-coding-daily-report、reportsmith、debrief、worklog、boss-ai、smart-daily-report、feishu-daily-report、lark-daily-report-skills；未做端到端实现
> 关联: 本目录 `grok-token-economy-config-changes.md`（token 成本控制）；wiki `coding-agent-harness-context-management-t4.md`（agent 会话结构）

---

## 0. 结论

1. **采用“确定性采集 + 结构化证据 + LLM 只写文案”的三层架构。** 采集、归组、去重、日期边界、完成状态判定全部由脚本完成；模型只把选中的证据改写成可读句子。模型输出必须带 evidence id，校验失败回退模板。
2. **数据源按“读得到、读得准、读得省”排序接入。** 第一版只接飞书日历/任务/实际参会记录、白名单 Git 仓库、Claude Code 与 Codex 会话；工作文档默认只读元数据；私聊、邮件、屏幕录制不进入范围。
3. **证据分三级，只有强证据可以写“完成”。** commit + diff、合并 PR、带完成时间的任务、实际参会时长、测试通过、产物链接算强证据；agent 最终答复、未提交改动、文档正文变化算中等；日历预约、文档修改时间、用户 prompt、任务创建算弱证据。弱证据只进“待确认”候选，不进入正文。
4. **内容质量的核心是“一个工作项只出现一次、每条都能追溯”。** 按项目 + 主题 token + 时间窗口合并跨源条目；同一件事在 Git、会话、飞书任务里出现时，保留强证据并合并证据列表；摘要写结果，明细写证据。
5. **稳定性靠“部分失败可出报、重复执行不重复写、适配器可回归”。** 每个数据源独立返回 `ok / partial / failed`；单仓库、单会话、单接口失败不阻断整份日报；日报按日期 + 配置哈希幂等；回填 7 天；适配器带 schema 版本和合成日志 fixture。
6. **成本靠“先裁剪、再合并、最后只调用一次模型”。** 单日证据控制在 10–15k input tokens、1k output tokens；默认用低价模型，周报再升级；同一证据哈希命中缓存直接复用；模型只收到摘要和证据片段，收不到原始 transcript、完整 diff 或代码正文。
7. **边界按平台能力设计，不做“全自动提交”。** 飞书“汇报”产品没有稳定的提交 API；日报只发布到飞书文档/群，或生成可复制文本，由人确认后提交。默认不自动发送，不读取私聊和邮件，不扫描白名单之外的目录。
8. **MVP 先做无 LLM 的模板版。** 先把采集、证据、去重、日期边界跑通，再接模型；这样能在低成本下验证“日报是否可信”，避免把模型能力当成系统能力。

---

## 1. 目标、非目标与硬边界

### 1.1 目标

- 每天用一条命令生成一份 5–8 条、300–800 字的个人工作日报草稿。
- 覆盖三类工作：代码产出（Git）、协作与计划（飞书）、agent 协作过程（本地会话）。
- 每条正文都能展开看到证据；证据不足时明确写“待确认”，不猜完成。
- 生成失败可降级、可回填、可重复执行；人工修改在重新生成后保留。
- 单日模型成本可控，默认低于 0.05 美元；无模型时也能出模板版。

### 1.2 非目标

- 团队聚合、成员排名、OKR、工时填报、绩效评估。
- 屏幕录制、键鼠活动、浏览器历史、时间追踪。
- 读取私聊、群聊正文、邮件正文、通讯录。
- 自动提交公司日报表单，或绕过飞书权限模型。
- 用模型判断“谁贡献大”“项目是否成功”这类管理结论。

### 1.3 硬边界

| 边界 | 处理方式 |
|---|---|
| 飞书权限 | 只申请日历、任务、会议、纪要的只读 scope；启动时检查缺失 scope，缺权限时明确报错 |
| 飞书汇报 API | 不假设存在提交接口；输出 Markdown/富文本，发布到文档或群，提交动作交给人 |
| 会议纪要 | 区分“有纪要”和“当前账号可读”；不可读时只记录参会事实，不推断结论 |
| Git 范围 | 只扫描配置中显式列出的仓库；不自动 fetch、不 push、不改工作区 |
| Agent 日志 | 只读本地文件；只取用户 prompt、最终答复、编辑文件路径、测试命令；原始 transcript 不出本机 |
| 文档目录 | 默认只读文件名、路径、修改时间；读正文需要单独授权 |
| 输出 | 默认只写本地草稿；发布前预览确认；不自动发送 |

---

## 2. 调研输入与取舍

| 项目 | 可借鉴 | 不照搬 |
|---|---|---|
| `today-done` | 条目级 evidence + confidence；弱证据进候选队列；重新生成保留人工修改和忽略项；按源授权、最小 scope | 只查未完成任务；时区硬编码 `Asia/Shanghai`；草稿放浏览器 localStorage；没有 agent 会话源 |
| `reportsmith` | `Never invent`、`asked ≠ done`、`one item per piece of work`、`To confirm`；固定日 eval；预览后发布 | 完全依赖 agent 遵守规则；跨源去重靠模型判断；没有飞书 |
| `worklog` | 工作完成时写 checkpoint，强制带 test/commit/URL/run ID/artifact；无证据默认拒绝 | 需要改变工作习惯；不能回溯补全；没有 Git 采集 |
| `ai-coding-daily-report` | `--dry-collect` 先看采集结果；写作阶段禁用工具；审计附录；OS 调度 + 7 天回填 | 只采集 prompt，无法证明完成；没有 Git、飞书 |
| `debrief` | 多源按项目合并；输出前脱敏；trigram 近似去重；时区可配置；同时输出 JSON 供下游 | prompt 为主，完成语义弱；没有飞书 |
| `boss-ai` | 采集器 + 队列 + Worker；成员/项目身份映射；RLS；人工确认；飞书群/私聊/卡片 | 团队平台过重；集中上传；个人自用不需要 OKR 和权限体系 |
| `smart-daily-report` | 来源失败显示“未知”，未知不计入合计；发送前确认；幂等键；本地 SQLite | 只报数量，不生成工作叙述；没有 agent 会话 |
| `feishu-daily-report` / `lark-daily-report-skills` | 承认飞书汇报没有提交 API；发布到私聊或可见浏览器填表；不代替用户提交 | 浏览器自动化脆弱；只覆盖飞书 |

---

## 3. 总体架构

```text
飞书 lark-cli ─┐
本地 Git ──────┼─► adapters（只读、限流、归一化）
Agent 会话 ────┤        │
工作文档元数据 ┘        ▼
                  RawEvent[]（本地 JSONL）
                        │
                        ▼
              evidence builder（本地确定性）
              ├─ 身份映射：open_id / git email / cwd
              ├─ 项目归组：repo root / cwd / 飞书关键词
              ├─ 证据分级：strong / medium / weak
              ├─ 跨源去重：项目 + 主题 + 时间窗
              └─ 日报计划：5 个栏目、5–8 条
                        │
                        ▼
              writer（可选 LLM，单次调用）
              ├─ 输入：压缩证据包（不含原始 transcript/diff）
              ├─ 输出：严格 JSON + evidence_ids
              └─ 失败：一次修复 → 模板回退
                        │
                        ▼
              renderer（Markdown / HTML）
                        │
                        ▼
              draft store（本地、版本化、可编辑）
                        │
                        └─► 发布：飞书文档 / 群（人工确认）
```

关键原则：

- **采集层不调用模型。** 采集结果可预览、可测试、可重放。
- **证据包是唯一模型输入。** 原始日志、完整 diff、代码正文不进入 prompt。
- **模型输出是“候选稿”。** schema、evidence id、数字、长度都要过校验；失败回退模板。
- **发布是独立步骤。** 生成、预览、发布分开；默认不自动发送。

---

## 4. 数据源接入设计

### 4.1 飞书：lark-cli

**采集范围**

| 数据 | 命令 | 用途 | 证据强度 |
|---|---|---|---|
| 日历 | `lark-cli calendar +agenda --as user --start ... --end ... --json` | 当天日程、会议预约、冲突检测 | 弱（预约不等于参加） |
| 未完成任务 | `lark-cli task +get-my-tasks --as user --complete=false --due-end ... --json` | “明天继续” | 强（状态明确） |
| 已完成任务 | `lark-cli task +get-my-tasks --as user --complete=true ...` | “今天完成” | 强（需完成时间） |
| 实际参会 | `lark-cli vc +search --as user --participant-ids <open_id> --start ... --end ...` + `vc meeting get` | 会议与协作 | 强（`in_meeting_duration > 0`） |
| 会议纪要 | `lark-cli note +detail --as user --note-id ...` | 决策、待办 | 中等（只有可读时） |

**归一化**

- 时间统一转 ISO 8601，带时区；保留原始时间戳。
- 会议按 `meeting_id` 去重；日历事件与实际参会按“标题归一化 + 时间重叠”匹配，匹配上的用参会记录替换预约。
- 任务保留 `guid`、`summary`、`due`、完成时间字段（以 CLI 输出为准）、`status`；没有完成时间的已完成任务降为中等证据。
- 会议纪要只提取明确决策和行动项；纪要不可读时输出 `note_readable=false`，不生成结论。

**边界与失败处理**

- 启动时执行 `lark-cli auth status --json --verify`，检查 `calendar:calendar.event:read`、`task:task:read`、`vc:meeting.search:read`、`vc:meeting:readonly`、`vc:note:read`。
- 单个接口失败标记 `partial`，其余来源继续；不要用空数组伪装成功。
- 飞书“汇报”没有稳定提交 API；发布目标限定为文档、群消息或可复制文本。
- 不读私聊、群聊正文、邮件、通讯录；如果以后加群消息，必须先做白名单和敏感词过滤。

### 4.2 Git：白名单仓库

**采集**

```bash
git -C <repo> log \
  --since=<start> --until=<end> \
  --author=<email> --no-merges \
  --format='%H%x1f%h%x1f%an%x1f%ae%x1f%aI%x1f%s%x1f%b%x1e' \
  --numstat
```

- 作者匹配用配置中的多个邮箱，兼容 `user.email`、公司邮箱、个人邮箱；解析 `Co-authored-by` trailer。
- `--no-merges` 排除合并提交；cherry-pick 用 `git patch-id --stable` 去重。
- 每个仓库最多 50 条提交、20 个仓库；只取 `--numstat` 的文件数和增删行，不把 diff 正文送进模型。
- 未提交改动单独记为中等证据：`git status --porcelain=v1 -z` + `git diff --numstat` / `git diff --cached --numstat`。
- 不自动 fetch；本地分支落后时在报告里标注“仓库未拉取远端”，避免把旧提交当今天的工作。

**项目归组**

- 仓库根目录是项目主键；同一仓库的多个 worktree 合并到同一项目。
- 分支名只进明细，不进摘要；跨分支的同一主题用 patch-id 和主题 token 合并。
- 提交信息质量差时，优先用文件路径和会话上下文补主题，不硬编故事。

### 4.3 Agent 会话：Claude Code / Codex / Grok

**适配器输入**

| Agent | 默认位置 | 读取内容 |
|---|---|---|
| Claude Code | `~/.claude/projects/*/*.jsonl` | 用户 prompt、最终 assistant 文本、`Edit/Write/NotebookEdit` 文件路径、测试命令 |
| Codex | `~/.codex/sessions/**/*.jsonl` | 用户消息、`task_complete` 最终答复、patch 文件、命令 |
| Grok | `~/.grok/sessions/*/prompt_history.jsonl` | 用户 prompt、会话开始时间、项目路径 |
| Gemini CLI | `~/.gemini/tmp/<project>/chats/*.jsonl` | 用户 prompt、最终答复 |

**解析规则**

- 逐行解析，坏行跳过；单文件上限 2 MB，超过则流式读取并只保留窗口内记录。
- 只取 `cwd` 在配置项目根目录下的会话；无法定位 cwd 的会话归入 `未归类`，默认不进入正文。
- 过滤系统注入、`isMeta`、sidechain、工具返回、空消息、`continue`/`ok`/smoke test 等噪声。
- 同一会话内近似重复的 prompt 按时间窗口（2 分钟）和文本相似度合并；子 agent 的工作计入父会话，不单独成条。
- 每个项目最多 12 条 prompt、每条 180 字；最终答复最多 500 字；文件路径最多 20 个。

**证据语义**

- 用户 prompt = 意图，弱证据；不能单独写成“完成”。
- 最终 assistant 答复 = 中等证据；只有明确说“已修复/已通过/已提交”且能对上文件或测试时，才升为强证据。
- 测试命令 + 通过输出、commit、产物链接 = 强证据。
- 原始 transcript 不出本机；送模型的只有截断后的 prompt/答复/路径。

### 4.4 工作文档（可选）

- 默认只读文件名、相对路径、扩展名、修改时间。
- 只有用户显式开启“读正文”时，才抽取文本；默认不把正文送模型。
- 文档修改时间只算弱证据，进入“可能更新了《…》”候选，不直接写“完成”。

---

## 5. 统一事件模型与身份映射

### 5.1 事件模型

```json
{
  "id": "git:commit:8c4a7f2",
  "source": "git",
  "kind": "commit",
  "actor": {
    "git_email": "me@company.com",
    "lark_open_id": "ou_xxx",
    "agent": null
  },
  "project": {
    "id": "agent-teams",
    "name": "agent-teams",
    "root": "D:\\CODE\\ai\\agent-teams"
  },
  "occurred_at": "2026-12-02T14:20:00+08:00",
  "title": "修复 sandbox 回收时的空指针",
  "payload": {
    "sha": "8c4a7f2",
    "files": 4,
    "insertions": 86,
    "deletions": 12,
    "branch": "fix/sandbox-reclaim"
  },
  "evidence": {
    "type": "commit",
    "ref": "8c4a7f2",
    "excerpt": "4 files, +86/-12",
    "strength": "strong"
  },
  "confidence": 0.95
}
```

### 5.2 身份映射

```yaml
identity:
  lark_open_id: ou_xxx
  emails:
    - me@company.com
    - me@personal.com
  agents:
    - claude
    - codex
    - grok

projects:
  - id: agent-teams
    name: agent-teams
    repos:
      - D:\CODE\ai\agent-teams
    lark_keywords:
      - agent-teams
      - 智能体平台
    aliases:
      - agent teams
```

项目解析优先级：

1. 显式 `repos` 路径匹配；
2. agent 会话 `cwd` 落在仓库根目录下；
3. Git 仓库根目录；
4. 飞书任务/会议标题命中 `lark_keywords`；
5. 归入 `未归类`，默认不进正文。

### 5.3 时间与日界

- 配置 `timezone: Asia/Shanghai`，所有时间存 UTC，展示用本地时区。
- 配置 `day_cutoff: 04:00`；凌晨 0–4 点的工作归入前一天，避免“熬夜工作被拆成两天”。
- 日报的 `date` 是业务日，不是自然日；报告头写清 `2026-12-02 04:00 – 2026-12-03 04:00`。
- 跨时区出差时只改配置，不改代码；DST 用 IANA 时区库处理。

---

## 6. 证据分级、去重与内容质量

### 6.1 证据分级

| 等级 | 例子 | 在日报里的用法 |
|---|---|---|
| 强 | commit + numstat；合并 PR；带 `completed_at` 的任务；实际参会 `in_meeting_duration > 0`；测试通过；可访问的产物链接 | 可以写“完成/修复/上线/交付” |
| 中 | agent 最终答复声称完成；未提交 diff；文档正文有实质修改；任务被标记完成但没有时间 | 写“推进/实现/待验证”，放“待确认”或明细 |
| 弱 | 日历预约；文档修改时间；用户 prompt；任务创建；聊天提及 | 只进候选队列，默认不进正文 |

规则：

- “完成”必须有强证据，或用户在预览界面显式确认。
- 一条正文至少绑定 1 个 evidence id；没有证据的条目直接丢弃。
- 模型不能把弱证据升级为强证据；升级只能由规则或人工完成。
- 统计数字（提交数、会议数、任务数）由采集层计算，模型只引用，不重算。

### 6.2 跨源去重

**同一来源内**

- Git：cherry-pick 用 `patch-id --stable`；同一主题的连续提交按 4 小时窗口 + 共享 token 合并。
- 飞书：日历与实际参会按标题归一化 + 时间重叠合并；任务按 `guid` 去重。
- Agent：同一会话内重复 prompt 按 2 分钟窗口 + 文本相似度合并；子 agent 归父会话。

**跨来源**

- 归一化主题 token：小写、去停用词、映射同义词（如 `fix`/`修复`、`lark`/`feishu`）。
- 候选键：`project_id + 主题 token 集合 + 4 小时窗口`；Jaccard 相似度超过阈值（如 0.5）视为同一工作项。
- 合并时保留强证据，合并 evidence 列表；标题取最强证据的标题，细节取最具体的一条。
- 任务/提交带 ticket id 时，ticket id 优先作为去重键。
- 无法确定时保留两条，在预览界面提供“合并/拆分”，不要用模型强行合并。

### 6.3 内容质量规则

固定五个栏目：

| 栏目 | 内容 | 证据要求 |
|---|---|---|
| 今天完成 | 有强证据的完成项 | 强证据 |
| 关键产出 | 代码、文档、方案、发布物 | 强/中证据 + 产物链接 |
| 会议与协作 | 实际参加的会议、明确行动项 | 实际参会记录 |
| 问题与阻塞 | 明确出现的问题、失败、等待 | 强/中证据 |
| 明天继续 | 未完成任务、未提交改动、明确下一步 | 强/中证据 |

写作规则：

- 全文 5–8 条，300–800 字；每条 1–2 行，摘要写结果，细节放证据面板。
- 结果优先：写“修复 sandbox 回收空指针”，细节留给证据面板。
- 摘要不写工具名、时间、轮数、文件路径；这些放明细。
- 数字只来自采集层；没有数字就不写“显著提升”这类空话。
- 不用“成功”“全面”“深度”“赋能”“闭环”等膨胀词；不用 emoji；不用“不是……而是……”句式。
- 受众模式：`self` 保留技术细节；`manager` 只写结果、风险、需要决策的事；`public` 去掉内部项目名、客户名、链接。
- 质量门禁：每条有证据；无假完成；无跨栏目重复；数字与采集统计一致；长度达标；敏感信息已脱敏；来源状态已标注。

### 6.4 LLM 写作契约

**输入（压缩证据包）**

```json
{
  "date": "2026-12-02",
  "timezone": "Asia/Shanghai",
  "audience": "self",
  "limits": { "max_items": 8, "max_chars": 800 },
  "items": [
    {
      "id": "git:commit:8c4a7f2",
      "section_hint": "completed",
      "title": "修复 sandbox 回收空指针",
      "evidence": [
        {
          "id": "git:commit:8c4a7f2",
          "type": "commit",
          "text": "4 files, +86/-12, tests passed"
        }
      ],
      "strength": "strong"
    }
  ]
}
```

**输出（严格 JSON）**

```json
{
  "summary": "今天主要推进 sandbox 回收修复和日报数据源接入。",
  "sections": [
    {
      "id": "completed",
      "items": [
        {
          "title": "修复 sandbox 回收空指针",
          "detail": "补齐回收路径的空值判断，相关测试通过。",
          "evidence_ids": ["git:commit:8c4a7f2"]
        }
      ]
    }
  ]
}
```

**系统提示要点**

- 只使用给定证据；不得补充未出现的事实、数字、文件名、链接。
- 不得把“被要求做”写成“已完成”；证据不足时放 `to_confirm` 或省略。
- 一条工作只写一次；跨栏目重复时保留最合适的栏目。
- 不调用工具、不读文件、不写文件；只输出 JSON。
- 全文不超过 800 字；每条不超过 2 行；不用 emoji 和膨胀词。

**校验与回退**

1. JSON schema 校验；
2. evidence id 必须存在于输入，未知 id 直接拒绝；
3. 栏目 id 合法、条目数 ≤ 8、总字数 ≤ 800；
4. 数字与采集统计交叉检查；
5. 失败时带错误信息重试 1 次；
6. 再失败则用模板渲染：每条 `title + evidence.excerpt`，不生成连接词。

模型参数：temperature 0.2，max output tokens 1200，单次调用，不启用工具。

---

## 7. 稳定性设计

### 7.1 部分失败与降级

每个适配器返回统一结构：

```json
{
  "source": "git",
  "status": "partial",
  "events": [],
  "errors": [
    { "code": "REPO_UNREADABLE", "target": "D:\\CODE\\ai\\foo", "message": "repository unavailable" }
  ],
  "stats": { "repos": 3, "commits": 12, "duration_ms": 420 }
}
```

- 单仓库、单会话、单接口失败只标记 `partial`，其他来源继续。
- 报告头显示来源状态：`飞书 partial（会议纪要不可读）`、`Git ok（3 仓库/12 提交）`。
- 认证失败、scope 缺失属于 `failed`，必须显式提示修复命令，不能用空数据出报。
- 所有外部命令设置超时（git 20s、lark-cli 30s），超时按失败处理。

### 7.2 幂等与回填

- 报告键：`date + config_hash + adapter_versions`；已存在则跳过，`--force` 才重生成。
- 支持 `--backfill 7`：启动时补最近 7 天缺失日报；已存在的不覆盖。
- 写入用临时文件 + 原子 rename；同一日报加文件锁，避免定时任务和手动执行并发写。
- 每次运行写 `run.json`：时间、来源状态、条目数、token 用量、耗时、错误码；不写敏感内容。

### 7.3 人工修改保留

- 每个条目有稳定 id：`git:commit:<sha>`、`lark:task:<guid>`、`agent:<session>:<prompt-hash>`、`docs:<path>:<mtime>`。
- 人工编辑存 `overrides.json`，按 item id 记录 `title`、`detail`、`section`、`included`、`accepted`。
- 重新生成时：已有 id 保留人工字段；新证据只追加到 evidence 列表；被删除的 id 记入 `suppressed_ids`，不再自动出现。
- 人工改过的条目即使本轮没有新证据也保留，并标记 `preserved: true`。
- 预览界面支持“加入日报 / 本次忽略 / 永久忽略”，后两者分开存。

### 7.4 适配器版本化

- 每个适配器带 `adapter_version` 和 `schema_version`；配置里记录期望版本。
- 用合成日志做 fixture：正常会话、空会话、坏行、超大文件、子 agent、跨午夜、子目录 cwd。
- 解析逐行进行，未知字段忽略，坏行跳过并计数；解析成功率低于阈值（如 80%）时标记 `partial`。
- lark-cli 启动时记录 `--version`；JSON 归一化用显式路径 + 有限回退，不靠无限递归猜字段。
- 命令/字段变更时先加兼容层，再改主逻辑；不要静默丢数据。

### 7.5 运行形态

- 单二进制或单脚本 + 配置文件；默认本地运行，不起常驻服务。
- 定时用 OS 原生调度：Windows 计划任务、macOS launchd、Linux cron；启动时 `--backfill 7`。
- 提供 `doctor`：检查 lark-cli、git、agent 日志目录、时区、写权限、模型配置、scope。
- 日志按天切分，保留 30 天；错误日志不含 token、cookie、完整路径中的用户名。

---

## 8. 成本优化

### 8.1 Token 预算

| 部分 | 预算 | 说明 |
|---|---:|---|
| 系统提示 + 输出 schema | 1.2k | 固定前缀，可命中 prompt cache |
| 飞书证据 | 2k | 20 日程 + 30 任务 + 5 会议 + 纪要摘要 |
| Git 证据 | 2k | 20 仓库 × 10 提交主题 + numstat |
| Agent 证据 | 4k | 6 项目 × 12 条 × 180 字 |
| 输出 | 1k | 5 栏目、5–8 条、800 字 |
| **合计** | **10–15k input / 1k output** | 单日单次 |

成本公式：

```text
daily_cost = input_tokens / 1e6 * input_price
           + output_tokens / 1e6 * output_price
```

按 10.5k input + 1k output 估算（示例单价，不是报价）：

| 模型档位 | 输入/输出单价（每百万 token） | 单日成本 | 30 天成本 |
|---|---|---:|---:|
| 低价模型 | $0.15 / $0.60 | ≈ $0.002 | ≈ $0.06 |
| 中档模型 | $1.00 / $3.00 | ≈ $0.014 | ≈ $0.42 |
| 旗舰模型 | $3.00 / $15.00 | ≈ $0.047 | ≈ $1.41 |

实际成本以供应商账单为准；上表的用途是判断“单日成本是否异常”，不是采购依据。

### 8.2 优化手段

1. **先裁剪再调用。** 采集层做噪声过滤、精确去重、近似去重、每项目条数上限；模型只收到压缩证据包。
2. **只发摘要，不发原文。** Git 只发提交主题 + numstat；agent 只发 prompt 首句/截断 + 最终答复 + 文件路径；飞书只发结构化字段。
3. **一次调用。** 不用 agent 循环、不用工具、不做多轮反思；JSON 校验失败最多修复 1 次。
4. **分层模型。** 日报用低价模型；周报/月报再用强模型；分类、去重、抽取全部用本地规则。
5. **缓存与增量。** 证据包按内容哈希缓存；同一哈希直接复用上次报告；只处理新提交/新会话；回填按天缓存。
6. **Prompt 缓存。** 系统提示、schema、写作规则放固定前缀；证据放末尾。重复生成同一天时命中缓存。
7. **预算守卫。** 证据超过 12k tokens 时先按项目 roll-up：每项目保留 3 条最强证据；仍超则只保留标题和证据类型。
8. **成本日志。** `run.json` 记录 input/output tokens、模型名、估算成本；单日超过阈值（如 $0.10）告警。
9. **本地模型选项。** 有隐私或成本要求时，用 Ollama/本地模型跑模板改写；质量不达标时只让它做分类，不做最终文案。
10. **复用现有 agent CLI。** 如果本机已有 Grok/Claude/Codex 登录，可用它们的 headless 模式当 writer，省掉第二套 API key；仍要记录 token，避免“订阅内无感消耗”。

### 8.3 质量与成本的平衡

- 预算紧：日报走模板版（无 LLM），周报走模型；日报只做去重和摘要句。
- 质量优先：低价模型做“证据选择和归组”，强模型只做最终 800 字；两次调用仍比把原始日志丢给强模型便宜。
- 不要为了省 token 删掉证据 id；没有证据的漂亮句子会让日报失去可信度。
- 用固定 5 天做 A/B：模板版 vs 低价模型 vs 强模型，比较“假完成率、漏报率、可读性、成本”，再决定默认档位。

---

## 9. 隐私与权限边界

- **本地优先。** 采集、归一化、去重、草稿存储都在本机；只有最终证据包发给模型。
- **最小 scope。** 飞书只申请日历、任务、会议、纪要只读；不申请 IM、邮件、通讯录、审批写权限。
- **白名单目录。** Git 仓库、文档目录、agent 日志目录都显式配置；不扫描整个 home。
- **发送前脱敏。** 去除 API key、token、JWT、私钥、邮箱、IP、内部域名、绝对 home 路径；保留项目名和业务主题。
- **原文不出本机。** 原始 transcript、完整 diff、代码正文、会议纪要全文不进入模型 prompt；只发截断摘要和 evidence id。
- **防 prompt 注入。** 源文本一律当数据；writer 禁用工具；输出 schema 校验；不执行模型生成的命令。
- **发布需确认。** 默认只写本地草稿；飞书文档/群发布前展示预览和目标；不自动 @ 人、不自动提交表单。
- **保留与删除。** 草稿默认保留 30 天；提供 `--purge` 删除本地事件、草稿、缓存；日志不含敏感内容。
- **公司数据分类。** 如果代码/会议内容属于受限数据，改用本地模型或只发主题/统计；配置里提供 `redaction_level: strict|normal`。

---

## 10. MVP 与演进

| 阶段 | 目标 | 验收标准 |
|---|---|---|
| Phase 0 | CLI 采集 + 模板渲染，无 LLM | 一条命令生成 5 栏目草稿；每条带证据；来源状态可见；单日耗时 < 10s |
| Phase 1 | 接入飞书 + Git + Claude/Codex；身份映射、证据分级、跨源去重 | 固定 5 天 fixture 无假完成；重复执行不重复写；人工修改保留 |
| Phase 2 | LLM writer + 预览 + 飞书文档/群发布 | 模型输出 100% 通过 schema/evidence 校验；失败可回退模板；发布前确认 |
| Phase 3 | 周报/月报、成本面板、评测集 | 周报复用日报证据；成本可见；假完成率、漏报率有基线 |

第一版建议只做 Phase 0 + Phase 1 的飞书/Git 部分；agent 会话作为 Phase 1.5，因为日志格式最不稳定。LLM 放到最后，避免早期把“模型写得像”误当成“系统做得对”。

---

## 11. 评测

**固定 fixture**

| 场景 | 目的 |
|---|---|
| 普通工作日 | 5–8 条、栏目均衡 |
| 会议密集日 | 实际参会 vs 日历预约；不把预约写成参加 |
| 熬夜跨午夜 | 04:00 cutoff 正确归日 |
| cherry-pick + 多分支 | 同一提交只出现一次 |
| 同事提交 + 次日提交 | 不混入本人日报 |
| agent 说“已修复”但没有 commit/测试 | 只能写“待确认”，不能写“完成” |
| 飞书接口失败 | 来源标记 partial，不把未知当 0 |
| 空日 | 输出“今日无实质工作记录”，不硬凑 |

**指标**

- 假完成率：把未完成写成完成的比例（目标 0）。
- 事实错误数：数字、项目名、链接错误。
- 漏报率：有强证据但未出现在日报的工作项。
- 重复率：同一工作项跨栏目/跨条目重复。
- 可读性：5 分制人工评分。
- 延迟：采集 + 生成 + 渲染的 P50/P95。
- 成本：单日 input/output tokens、估算成本。
- 稳定性：连续 14 天成功率、partial 比例、适配器解析成功率。

评测用合成日志和脱敏 fixture，不把真实公司数据提交进仓库。

---

## 12. 参考

- today-done: <https://github.com/Boombalaala/today-done>
- ai-coding-daily-report: <https://github.com/TardisBooo/ai-coding-daily-report>
- reportsmith: <https://github.com/mesubash/reportsmith>
- debrief: <https://github.com/MasonSRE/debrief>
- worklog: <https://github.com/cathrynlavery/worklog>
- boss-ai: <https://github.com/yaojingang/boss-ai>
- smart-daily-report: <https://github.com/glufei/smart-daily-report>
- feishu-daily-report: <https://github.com/jackchen175x/feishu-daily-report>
- lark-daily-report-skills: <https://github.com/zhangluck2001-ops/lark-daily-report-skills>
- larksuite/cli: <https://github.com/larksuite/cli>

---

## 13. 开放问题

1. `lark-cli task +get-my-tasks` 的已完成任务过滤与完成时间字段在不同版本是否稳定；需要以本机版本做一次真实探测。
2. 会议纪要的 `note +detail` 在哪些 scope/组织策略下可读；不可读时是否提供可替代的“会议产物存在”证据。
3. Claude Code/Codex 的最终 assistant 文本在长会话中是否总是可定位；如果不可用，完成语义是否只能依赖 commit/测试。
4. 飞书文档发布的权限模型：应用身份与用户身份的可见范围差异；是否需要用户身份发布。
5. 本地模型在中文工作日报上的可用性；是否值得为隐私场景保留一条本地 writer 路径。
6. 公司对“工作日报自动生成”的合规要求；是否允许把项目名/提交主题发送到外部模型。
