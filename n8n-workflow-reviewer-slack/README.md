# Slack n8n 工作流自动审查机器人（Slack + n8n API + GitHub Skills + AI Agent）

基于 **n8n** 构建的自动化工作流代码审查机器人（原工作流名称：`Review n8n workflows from Slack with Claude Opus and GitHub skills`，工作流文件：[`n8n-workflow-reviewer-slack.json`](n8n-workflow-reviewer-slack.json)）。

在 Slack 中通过 `@Bot` 提及或私聊（DM）发送任意 n8n 工作流链接后，机器人会自动提取工作流 ID，通过 n8n 原生 API 拉取目标工作流 JSON，结合 GitHub 上的审查清单（`REVIEW_CHECKLIST.md`）与 `n8n-io/skills` 官方技能规范索引，驱动 AI Agent 进行有理有据的审计，最终在原消息线程内以 **Slack Block Kit** 卡片回复评级（`Excellent` → `Critical`）以及按 `Must fix` / `Should fix` / `Nice to have` 分级的整改建议。

---

## 核心原理与工作流架构

### 工作流程

```mermaid
flowchart TD
    T["Slack: @mention or DM<br/>(Slack Trigger)"] --> F["Keep mentions and DMs<br/>(Filter: app_mention 或 im)"]
    F --> E0["Add Eyes Reaction<br/>(Slack: 添加 :eyes: 反应)"]
    E0 --> P["Parse URL<br/>(正则提取 /workflow/&lt;id&gt; 与 thread_ts)"]
    P --> V{"Valid URL?<br/>(IF: workflowId 非空?)"}

    V -->|False| RB["Remove Reaction (Bad URL)<br/>--> Post Error: Bad URL"]
    V -->|True| GWF["Get Top-Level Workflow<br/>(n8n API 获取主工作流 JSON)"]

    GWF -->|失败| RF["Remove Reaction (Fetch Failed)<br/>--> Post Error: Fetch Failed"]
    GWF -->|成功| CHK["Fetch Review Checklist<br/>(HTTP 拉取 REVIEW_CHECKLIST.md)"]

    CHK -->|失败| RC["Remove Reaction (Checklist Failed)<br/>--> Post Error: Checklist Failed"]
    CHK -->|成功| IDX["Fetch Skill Files Index<br/>(GitHub Trees API 拉取 n8n-io/skills 索引)"]

    IDX -->|失败| RI["Remove Reaction (Skills Index Failed)<br/>--> Post Error: Skills Index Failed"]
    IDX -->|成功| EXT["Extract Subworkflow IDs<br/>(扫描 executeWorkflow 提取去重子工作流 ID)"]

    EXT --> HAS{"Has any subworkflows?<br/>(IF: subworkflowIds 非空?)"}
    HAS -->|False| PASS["Pass Through<br/>(NoOp)"]
    PASS --> CMB["Combine Branches<br/>(Merge)"]

    HAS -.->|"True (当前快照待连线)"| SPL["Split Out Subworkflow IDs"]
    SPL --> GSUB["Get Each Subworkflow<br/>(n8n API 逐个获取)"]
    GSUB --> AGG["Aggregate Subworkflows"]
    AGG -.->|"待连线至 Input 1"| CMB

    CMB --> PAY["Build Agent Payload<br/>(组装主工作流/子工作流/清单/Skills 索引)"]
    PAY --> AGT["Reviewer Agent<br/>(LangChain AI Agent)"]

    GM["Google Gemini Chat Model<br/>(models/gemini-2.5-flash, 默认已连线)"] -.->|ai_languageModel| AGT
    OR["OpenRouter Opus 4.7<br/>(anthropic/claude-opus-4.7, 画布备选)"] -.->|未连线备用| AGT
    TOOL["Get Skill File<br/>(HTTP Tool: 按需拉取 n8n-io/skills Markdown)"] -.->|ai_tool| AGT
    OP["Block Kit Output Parser<br/>(Structured Output + autoFix)"] -.->|ai_outputParser| AGT
    FIX["OpenRouter (Fixer)<br/>(anthropic/claude-sonnet-4.6, temp=0)"] -.->|ai_languageModel| OP

    AGT -->|失败| RA["Remove Reaction (Agent Failed)<br/>--> Post Error: Agent Failed"]
    AGT -->|成功| RS["Remove Reaction (Success)"]
    RS --> REP["Post Review Reply<br/>(在原线程发送 Block Kit 报告)"]
    REP -->|失败| RA
```

### 核心设计原理

1. **Grounded Review（零先验知识约束 + 按需动态加载 Skills）**
   - `Fetch Skill Files Index` 先请求 GitHub Git Trees API（`https://api.github.com/repos/n8n-io/skills/git/trees/main?recursive=1`），`Build Agent Payload` 从树中筛选出 `skills/**/*.md`（排除 `README.md` 与 `LICENSE`）作为可用规范目录。
   - `Reviewer Agent` 的 System Prompt 明确约束模型**不得依赖训练记忆或主观猜测**，每一条审查发现都必须同时提供两项依据：目标工作流 JSON 中的实际节点配置，以及 `REVIEW_CHECKLIST.md` 或在本次运行中通过 `Get Skill File` 工具从 `https://raw.githubusercontent.com/n8n-io/skills/main/<path>` 并发拉取的官方规范文档。找不到规范支撑的问题必须舍弃。
2. **结构化输出与 Auto-Fix 容错**
   - `Block Kit Output Parser` 使用严格的 JSON Schema 约束 Agent 仅返回 `{ "grade", "overview", "blocks" }`，并限制 `blocks` 总数不超过 `45` 个、每个 `section` 的 `text.text` 不超过 `2800` 字符、每个 `header` 不超过 `150` 字符。
   - 解析器开启了 `autoFix: true` 与自定义重试提示词，并挂载温度设为 `0` 的 `OpenRouter (Fixer)`（`anthropic/claude-sonnet-4.6`）：当主模型输出不合法 JSON 或不符合 Schema 时，自动进行格式修复。
3. **一级子工作流联合审查设计**
   - `Extract Subworkflow IDs` 会扫描顶层工作流中所有 `n8n-nodes-base.executeWorkflow` 节点，提取去重后的 `workflowId` 列表（仅限 1 层直接子工作流，不递归深挖子工作流的子工作流），设计意图是将主工作流与直接子工作流合并为一个整体交由 Agent 共同审计。
4. **线程交互与永不静默失败（Never Silent）**
   - 触发校验通过后，`Add Eyes Reaction` 立即给用户消息加上 `:eyes:` 表情反馈表示「正在处理」。
   - 无论审查成功还是在任意环节出错（URL 无法解析、拉取工作流失败、拉取 Checklist 失败、拉取 Skills 索引失败、Agent 执行失败或发送回复失败），工作流都会先移除 `:eyes:` 反应，并在原线程（`thread_ts || ts`）发送对应的 Slack Block Kit 提示卡片与排查方向，避免机器人「静默失联」。
5. **严重度分级与 5 档总评规则**
   - **发现项严重度分级**：
     - `Must fix`：上线阻断项（安全漏洞、断链、会导致生产故障的缺陷）。
     - `Should fix`：实质性问题（反模式、缺少错误处理、契约不匹配）。
     - `Nice to have`：体验与可维护性打磨（命名、描述、规范细节）。
   - **总评等级（5 档）**：
     - `Critical`：至少存在 1 个涉及安全或断链的 `Must fix`。
     - `Needs work`：存在多个 `Must fix`，或存在大量 `Should fix`。
     - `Fair`：存在 1 个 `Must fix`，或存在若干 `Should fix`。
     - `Good`：0 个 `Must fix`，仅有少量 `Should fix`，其余整洁。
     - `Excellent`：0 个 `Must fix`，且至多 1 个 `Should fix`。

### 节点总览（共 44 个节点）

工作流包含 **35 个功能节点** 与 **9 个画布说明便签（Sticky Note）**：

| 阶段 | 关键节点 | 作用说明 |
| :--- | :--- | :--- |
| **触发与解析** | `Slack: @mention or DM`、`Keep mentions and DMs`、`Add Eyes Reaction`、`Parse URL`、`Valid URL?` | 监听 Slack `@mention` 与私聊消息，过滤 `app_mention` 或 `channel_type === "im"`，添加 `:eyes:` 反应并用正则 `/\/workflow\/([A-Za-z0-9_-]+)/` 提取工作流 ID 及线程 `thread_ts` |
| **数据与规范拉取** | `Get Top-Level Workflow`、`Fetch Review Checklist`、`Fetch Skill Files Index` | 通过 n8n API 拉取目标工作流 JSON；通过 HTTP Request 拉取 `REVIEW_CHECKLIST.md` 与 `n8n-io/skills` 目录树（开启 `retryOnFail` 与错误输出分支） |
| **子工作流与载荷组装** | `Extract Subworkflow IDs`、`Has any subworkflows?`、`Split Out Subworkflow IDs`、`Get Each Subworkflow`、`Aggregate Subworkflows`、`Pass Through`、`Empty Subworkflows`、`Combine Branches`、`Build Agent Payload` | 识别直接调用的 `executeWorkflow` 子工作流 ID，整理 `topLevelWorkflow`、`subworkflows`、`reviewChecklist` 与 `skillFiles` 作为 Agent 输入载荷 |
| **AI 审查核心** | `Reviewer Agent`、`Google Gemini Chat Model`、`OpenRouter Opus 4.7`、`Get Skill File`、`Block Kit Output Parser`、`OpenRouter (Fixer)` | AI Agent 结合清单与按需加载的 Skill Markdown 审计工作流并生成符合 Slack Block Kit 规范的 JSON 报告（`maxIterations: 50`、`maxTries: 2`） |
| **成功回复与错误兜底** | `Remove Reaction (Success)`、`Post Review Reply`，以及 `Bad URL` / `Fetch Failed` / `Checklist Failed` / `Skills Index Failed` / `Agent Failed` 共 5 组 `Remove Reaction` + `Post Error` 节点 | 成功时移除 `:eyes:` 并在原线程发送审查卡片；任一关键节点异常时均移除 `:eyes:` 并回复带有排查提示或 `$execution.id` 的错误卡片 |

---

## 准备条件与凭据清单

- **n8n 运行环境**：支持 `@n8n/n8n-nodes-langchain`（AI Agent / Structured Output Parser / Chat Model / HTTP Request Tool）的 n8n 实例，且具备可供 Slack Events API 访问的**公网 HTTPS Webhook 地址**。
- **需配置以下 4 类凭据**：

| 凭据类型（n8n Credential） | 涉及节点 | 配置与权限说明 |
| :--- | :--- | :--- |
| `slackApi` | 共 **14 个 Slack 节点**（1 个触发器 + 13 个 Reaction/消息节点） | 在 [Slack API](https://api.slack.com/apps) 创建 App：<br>1. **Bot Token Scopes** 添加：`app_mentions:read`、`im:history`、`chat:write`、`reactions:write`（如需扩展频道读取按需补充 `channels:history` / `groups:history`）。<br>2. **Event Subscriptions** 开启并填入 `Slack: @mention or DM` 节点的 Production Webhook URL，订阅事件 `app_mention` 与 `message.im`。 |
| `n8nApi` | `Get Top-Level Workflow`、`Get Each Subworkflow`（共 2 个节点） | 在 n8n 管理后台 **Settings → n8n API** 生成 API Key，并配置当前 n8n 实例 Base URL 与 Key。 |
| `googlePalmApi` | `Google Gemini Chat Model`（默认 `models/gemini-2.5-flash`） | 准备 Google Gemini (PaLM) API Key；当前工作流默认将该模型连线至 `Reviewer Agent`。 |
| `openRouterApi` | `OpenRouter (Fixer)`（默认 `anthropic/claude-sonnet-4.6`）、`OpenRouter Opus 4.7`（默认 `anthropic/claude-opus-4.7`） | 准备 OpenRouter API Key。`OpenRouter (Fixer)` 连接至 `Block Kit Output Parser` 用于 JSON 自动纠错；`OpenRouter Opus 4.7` 保留在画布中作为可切换的高阶主审查模型。 |

---

## 导入与配置步骤

1. **导入工作流**
   - 下载本目录中的 [`n8n-workflow-reviewer-slack.json`](n8n-workflow-reviewer-slack.json)，在 n8n 界面选择 **Import from File** 导入。
2. **绑定 Slack 凭据与 Webhook**
   - 为以下全部 **14 个 Slack 节点** 绑定你的 `slackApi` 凭据：
     - 触发与反馈：`Slack: @mention or DM`、`Add Eyes Reaction`、`Remove Reaction (Success)`、`Post Review Reply`
     - 错误路径（10 个）：`Remove Reaction (Bad URL)`、`Post Error: Bad URL`、`Remove Reaction (Fetch Failed)`、`Post Error: Fetch Failed`、`Remove Reaction (Checklist Failed)`、`Post Error: Checklist Failed`、`Remove Reaction (Skills Index Failed)`、`Post Error: Skills Index Failed`、`Remove Reaction (Agent Failed)`、`Post Error: Agent Failed`
   - 复制 `Slack: @mention or DM` 节点的 **Production URL**，填入 Slack App 的 **Event Subscriptions → Request URL** 并完成验证。
3. **配置触发用户白名单**
   - 打开 **`Slack: @mention or DM`** 节点，将 `Options → User IDs` 中的占位符 `YOUR_SLACK_USER_ID` 替换为你的实际 Slack Member ID（可在 Slack 个人资料中复制 Member ID）。
   - 如果希望工作区内的其他成员也能 `@Bot` 使用，直接删除 `User IDs` 选项即可。
4. **绑定 n8n API 凭据**
   - 打开 **`Get Top-Level Workflow`** 与 **`Get Each Subworkflow`** 节点，分别绑定你的 `n8nApi` 凭据（用于按 URL 中的 ID 读取工作流定义）。
5. **配置 AI 模型与输出修复器**
   - 打开 **`Google Gemini Chat Model`** 绑定 `googlePalmApi` 凭据，并打开 **`OpenRouter (Fixer)`** 绑定 `openRouterApi` 凭据。
   - **可选切换**：
     - 若不想使用 OpenRouter，可将 `Block Kit Output Parser` 的 `Chat Model` 连线改接到 `Google Gemini Chat Model`（或另外挂载任意低温模型）。
     - 若希望使用原模板推荐的 **Claude Opus 4.7** 审查，为 **`OpenRouter Opus 4.7`** 绑定 `openRouterApi` 凭据，断开 `Google Gemini Chat Model` 与 `Reviewer Agent` 的连线，并将 `OpenRouter Opus 4.7` 连接到 `Reviewer Agent` 的 `Chat Model` 输入端。
6. **核对审查清单 URL（建议调整为 Raw 地址）**
   - 打开 **`Fetch Review Checklist`** 节点，当前 `URL` 为 GitHub 网页视图地址：
     `https://github.com/mingdewu/n8n-workflow-lifecycle-references/blob/main/REVIEW_CHECKLIST.md`
   - 建议修改为纯文本 Markdown 的 Raw 地址，避免拉取到 GitHub HTML 包装页：
     - `https://raw.githubusercontent.com/mingdewu/n8n-workflow-lifecycle-references/main/REVIEW_CHECKLIST.md`
     - 或使用 `n8n-io/skills` 官方最新清单：`https://raw.githubusercontent.com/n8n-io/skills/main/skills/n8n-workflow-lifecycle-official/references/REVIEW_CHECKLIST.md`
7. **（可选）补全子工作流连线**
   - 如果需要同时审计包含 `Execute Sub-workflow` 的目标工作流，按下方「注意事项与已知限制」补全画布上的子工作流分支连线。
8. **保存并启用**
   - 保存工作流后，将右上角开关切换为 **Active**。

---

## 使用方法与输出示例

### 触发方式

1. **在频道中 `@mention` 触发**：先在目标频道执行 `/invite @你的机器人`，然后发送包含工作流 URL 的消息，例如：
   ```text
   @WorkflowReviewer 请帮我审查这个工作流 https://your-n8n-domain.com/workflow/AbCdEfGhIjKlMnOp
   ```
2. **私聊（DM）触发**：直接在 Slack 中向机器人发送包含 `/workflow/<id>` 路径的链接（支持自托管或本地 n8n 地址，如 `http://127.0.0.1:5678/workflow/<id>`，只要工作流 ID 存在于 `n8nApi` 所连接的同一 n8n 实例中即可）。

### 交互流程与回复结构

- 发送消息后，机器人会先在消息下方添加 `:eyes:` 反应。
- 审查完成后，`:eyes:` 反应自动移除，机器人会在原消息的线程（Thread）中回复如下结构的 Block Kit 报告：

```text
Workflow Review - Good

<一段不超过 600 字符的总览：概括工作流用途与核心发现>
----------------------------------------
Must fix
*<简短问题标题>* - <一句话问题描述>
`<受影响的节点名或子工作流名>`
-> <一句话修复建议（附引用的 Skill 规范名）>

Should fix
...

Nice to have
...

Reviewed sections: <本次遍历的 REVIEW_CHECKLIST.md 章节> | Skills fetched: <本次调用 Get Skill File 拉取的技能文件列表>
```

---

## 注意事项、当前状态与已知限制

- **脱敏说明**：本仓库上传的 JSON 已移除原 n8n 实例 ID、版本 ID、Webhook UUID、全部凭据 ID/名称与本地调试 `pinData`，并将原触发用户 ID 替换为占位符 `YOUR_SLACK_USER_ID`，导入后需按前文重新绑定所有凭据并启用。
- **审查清单地址为 `blob` 网页链接**：`Fetch Review Checklist` 当前保存的 URL 指向 GitHub `blob` 页面（返回 HTML 而非纯 Markdown），且 `Post Error: Checklist Failed` 错误卡片中的提示文本仍写有旧路径 `n8n-io/skills/main/skills/n8n-workflow-lifecycle/references/REVIEW_CHECKLIST.md`（官方仓库目录已更名为 `n8n-workflow-lifecycle-official`）。部署前请将 `Fetch Review Checklist` 的 URL 更新为 `raw.githubusercontent.com` 原始 Markdown 地址。
- **子工作流分支在当前导出中未连线**：在当前导出的工作流快照中，`Has any subworkflows?` 的 `true` 分支、`Aggregate Subworkflows` 的输出以及 `Empty Subworkflows` 均处于未连接状态（目前仅 `Has any subworkflows? (false)` → `Pass Through` → `Combine Branches` 连通）。
  - 如果目标工作流**不包含**子工作流，主路径可直接正常运行。
  - 如果目标工作流**包含**子工作流节点并希望一并审查，请在画布上将 `Has any subworkflows?` 的 `true` 出口连至 `Split Out Subworkflow IDs`，并将 `Aggregate Subworkflows` 的输出连至 `Combine Branches` 的 Input 1（或按需要接入 `Empty Subworkflows`）。
- **模型成本与能力要求**：画布便签提示应选择**代码能力强且上下文窗口较大**的 LLM（原模板作者估算使用 OpenRouter `Claude Opus 4.7` 审查本工作流单次约 2.80 美元，使用 `Kimi 2.6` 约 0.12 美元；当前导出已改为默认连接 `Google Gemini 2.5 Flash`）。若上下文过小，面对大型工作流 JSON 与多个 Skill 文档时可能截断或失败。
- **GitHub API 限流与单次无记忆模式**：`Fetch Skill Files Index` 未配置 GitHub Token，受 GitHub REST API 匿名 60 次/小时/IP 的速率限制；本工作流为单次触发（One-shot）设计，无对话记忆，不支持在线程内连续追问，且 Slack Block Kit 回复上限为 45 个 Block。
