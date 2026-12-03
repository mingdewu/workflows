# generate-youtube-content-from-top-trends-AI

基于 **n8n** 的自动化中文 YouTube 长视频口播文案生成与归档工作流（工作流文件：[`youtube-news-script-generation.json`](youtube-news-script-generation.json)）。

该工作流按关键词获取 Google News 最近 7 天的新闻，按发布时间选择最新一条，结合 **OpenAI** 与 **Google Gemini** 双模型完成「初稿生成 → 字数不足自动扩写 → 结构与字数终审」的闭环，并将合格文案切片向量化存入 **Weaviate**，同时通过 **Telegram** 自动分段推送完整文案。

> **当前阶段说明（测试阶段）**：
> 根据画布中的 `Workflow Scope` 便签说明，当前版本仅负责**文案生成与存储**，不包含视频渲染、TTS 配音、图片生成或 YouTube 自动上传/发布节点。工作流默认处于**禁用（`active: false`）**状态，需手动开启或调试后启用。

---

## 工作流架构图

![新闻生成 YouTube 口播文案的主要步骤示意](workflow-overview.png)

图片展示主要步骤，详细节点及连线以导入的工作流为准。

```mermaid
flowchart TD
    A["Daily Trend Research Run<br/>(定时触发: 0 9 * * *)"] --> B["Channel & Script Configuration<br/>(全局参数配置)"]
    B --> C1["Read Travel Trend Feed<br/>(Google News RSS: travel)"]
    B --> C2["Read Tokyo Trend Feed<br/>(Google News RSS: tokyo)"]
    C1 --> D["Merge Trend Feeds<br/>(合并双路 RSS)"]
    C2 --> D
    D --> E["Normalize & Select Trend<br/>(清洗、去重、按时间排序选 Top 1)"]
    E --> F["Build Long-form Script Prompt<br/>(组装中文口播文案提示词)"]
    F --> G["Generate Initial Long-form Script<br/>(LLM 链: 生成初始长文案)"]
    M1["OpenAI Script Model<br/>(OpenAI Chat Model)"] -.->|ai_languageModel| G
    G --> H["Parse Initial Script<br/>(解析 JSON 并校验字段)"]
    H --> I{"Check Script Expansion<br/>(字数 < 1800 且 扩写次数 < 3 ?)"}
    I -->|True: 需要扩写| J["Build Expansion Prompt<br/>(构建事实保留扩写提示词)"]
    J --> K["Expand Script<br/>(LLM 链: 扩写文案)"]
    M2["Google Gemini Chat Model<br/>(Gemini Chat Model)"] -.->|ai_languageModel| K
    K --> L["Parse Expanded Script<br/>(解析扩写 JSON 并更新字数)"]
    L --> I
    I -->|False: 达标或达上限| N["Final Script Validation & Prepare Document<br/>(终审校验并组装结构化文档)"]
    N --> O["Store Script in Weaviate<br/>(写入动态配置的 Weaviate 集合)"]
    P1["Load Script Document<br/>(加载 summary 与 12 项元数据)"] -.->|ai_document| O
    P2["Split Long Script for Vector Storage<br/>(文本切片: 1200 / overlap 180)"] -.->|ai_textSplitter| P1
    P3["Embeddings Google Gemini<br/>(Gemini 向量模型)"] -.->|ai_embedding| O
    N --> Q["Prepare Telegram Script Messages<br/>(按 3500 字分页切片)"]
    Q --> R["Notify Script Stored<br/>(Telegram 发送通知)"]
```

---

## 核心特性

1. **双路 RSS 热点聚合与去重**
   - 并行拉取 Google News RSS 近 7 天（`when:7d`）的 `travel` 与 `tokyo` 资讯。
   - 自动剥离 HTML 标签、按标题忽略大小写去重、按发布时间降序排列，选取最新 1 条作为主趋势（`trend`），并保留前 10 条作为参考候选（`sourceCandidates`）。
2. **双模型协同（OpenAI + Google Gemini）**
   - **OpenAI**：负责根据主趋势和最多 4 条补充来源撰写结构化的 5–10 分钟中文口播长文案初稿。
   - **Google Gemini**：当初始文案低于最低字数阈值（`1800` 字）时，自动触发扩写循环，仅扩写 `script` 字段并严格保留原有事实、来源与 JSON 结构。
3. **严格的字数与质量门禁**
   - 最低要求 `1800` 中文字符、目标 `2500` 字、参考上限 `3200` 字。
   - 终审节点会强制校验：`script.length >= 1800`、`outline.length >= 4`、`source_urls.length > 0`。若达到最大扩写次数后仍不足最低字数，工作流将显式报错中断，避免劣质或过短文案写入数据库。
4. **Weaviate 向量化归档**
   - 使用 `RecursiveCharacterTextSplitter`（`chunkSize: 1200`、`chunkOverlap: 180`）配合 Google Gemini Embeddings 将文案切片并存入 `weaviateCollection` 指定的 Weaviate 集合，同时附带 12 项完整元数据以便后续检索与去重。
5. **Telegram 自动分段推送**
   - 针对 Telegram 单条消息 4096 字符的限制，代码节点会自动将「标题 + 完整文案 + 事实核查说明 + 来源链接」按每段最多 `3500` 字符切分，并自动添加 `第 X/Y 部分` 前缀逐条发送。

---

## 节点详解（共 24 个节点）

工作流包含 **22 个功能节点** 与 **2 个画布说明便签（Sticky Note）**，按执行顺序分为以下 8 个阶段：

### 阶段 1：定时触发与全局配置

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Daily Trend Research Run` | `n8n-nodes-base.scheduleTrigger` | 定时触发器，Cron 表达式为 `0 9 * * *`（每天 09:00 自动运行一次）。 |
| `Channel & Script Configuration` | `n8n-nodes-base.set` | 集中管理频道主题、语言、目标时长、字数阈值、最大扩写次数、Telegram Chat ID 及 Weaviate 集合名。 |

### 阶段 2：热点抓取与筛选

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Read Travel Trend Feed` | `n8n-nodes-base.rssFeedRead` | 读取 Google News RSS：`https://news.google.com/rss/search?q=<nicheOne> when:7d&hl=en-US&gl=US&ceid=US:en`。 |
| `Read Tokyo Trend Feed` | `n8n-nodes-base.rssFeedRead` | 读取 Google News RSS：`https://news.google.com/rss/search?q=<nicheTwo> when:7d&hl=en-US&gl=US&ceid=US:en`。 |
| `Merge Trend Feeds` | `n8n-nodes-base.merge` | 合并两路 RSS 返回的条目列表。 |
| `Normalize & Select Trend` | `n8n-nodes-base.code` | 清洗摘要中的 HTML 标签与多余空白；过滤无标题/链接项；按标题小写去重；按 `isoDate`/`pubDate` 降序排序。若无结果则抛出异常；否则取第 1 条为 `trend`，前 10 条为 `sourceCandidates`，并生成 `dedupeKey`。 |

### 阶段 3：初始长文案生成

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Build Long-form Script Prompt` | `n8n-nodes-base.code` | 取 `trend` 及最多 4 条不同链接的 `sourceCandidates`，构造严谨的中文 YouTube 旅行频道编导提示词，要求包含 20 秒开场 Hook、趋势背景、至少 3 个主体章节、旅行建议、风险提示、总结与 CTA，并强制只返回合法 JSON。 |
| `Generate Initial Long-form Script` | `@n8n/n8n-nodes-langchain.chainLlm` | LLM 调用链节点，接收 `scriptPrompt` 生成初始文案 JSON。 |
| `OpenAI Script Model` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | 为初始文案生成链提供语言模型支持（需绑定 `openAiApi` 凭据）。 |
| `Parse Initial Script` | `n8n-nodes-base.code` | 去除模型输出可能附带的 Markdown 代码块包裹并 `JSON.parse`；校验 8 个必填字段及 `outline`、`source_urls` 数组类型；统计 `scriptCharacters` 并初始化 `expansionAttempt = 0`。 |

### 阶段 4：字数检查与自动扩写循环

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Check Script Expansion` | `n8n-nodes-base.if` | 条件判断节点（`AND` 逻辑）：当 `scriptCharacters < minimumScriptCharacters`（默认 1800）**且** `expansionAttempt < maxExpansionAttempts`（默认 3）时走 `True` 分支进入扩写；否则走 `False` 分支进入终审。 |
| `Build Expansion Prompt` | `n8n-nodes-base.code` | 计算距目标字数还差多少字（`targetScriptCharacters - currentLength`），将 `expansionAttempt` 加 1，构建「只扩写 `script` 字段、不得编造未经证实数字或政策、保持原 JSON 结构」的扩写提示词。 |
| `Expand Script` | `@n8n/n8n-nodes-langchain.chainLlm` | LLM 调用链节点，接收 `expansionPrompt` 执行扩写。 |
| `Google Gemini Chat Model` | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | 为扩写链提供 Gemini 模型支持（需绑定 `googlePalmApi` 凭据）。 |
| `Parse Expanded Script` | `n8n-nodes-base.code` | 清洗并解析扩写后的 JSON，校验必填字段与数组类型，更新 `script` 与 `scriptCharacters`，随后回环连回 `Check Script Expansion` 再次检查。 |

### 阶段 5：终审校验与文档组装

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Final Script Validation & Prepare Document` | `n8n-nodes-base.code` | 终审门禁：校验 `script.length >= minimumScriptCharacters`、`outline.length >= 4`、`source_urls.length > 0`（不满足则报错中断）；生成包含标题、趋势、字数、扩写次数、Hook、大纲、正文、核查说明与来源的 `summary` 文本，以及标准化输出字段。 |

### 阶段 6：向量化并存入 Weaviate（并行分支 A）

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Load Script Document` | `@n8n/n8n-nodes-langchain.documentDefaultDataLoader` | 以 `expressionData` 模式加载终审节点的 `summary` 文本，并注入 12 项元数据（详见下文数据结构）。 |
| `Split Long Script for Vector Storage` | `@n8n/n8n-nodes-langchain.textSplitterRecursiveCharacterTextSplitter` | 递归字符文本切分器：`chunkSize = 1200`，`chunkOverlap = 180`。 |
| `Embeddings Google Gemini` | `@n8n/n8n-nodes-langchain.embeddingsGoogleGemini` | 使用 Google Gemini Embedding 模型生成文本向量（需绑定 `googlePalmApi` 凭据）。 |
| `Store Script in Weaviate` | `@n8n/n8n-nodes-langchain.vectorStoreWeaviate` | 以 `insert` 模式将向量与元数据写入 `Channel & Script Configuration` 中动态配置的 `weaviateCollection` 集合（`textKey: "summary"`，需绑定 `weaviateApi` 凭据）。 |

### 阶段 7：Telegram 分段推送（并行分支 B）

| 节点名称 | 节点类型 | 作用与核心配置 |
| :--- | :--- | :--- |
| `Prepare Telegram Script Messages` | `n8n-nodes-base.code` | 拼接通知头部（标题、趋势、字数、扩写次数、预计时长）、完整口播文案、事实核查说明和来源链接，按每段最多 `3500` 字符拆分为多条消息并加上 `第 X/Y 部分` 前缀。 |
| `Notify Script Stored` | `n8n-nodes-base.telegram` | 将分段消息发送至配置中的 `telegram_chat_id`，已关闭 n8n 归因后缀（`appendAttribution: false`，需绑定 `telegramApi` 凭据）。 |

### 阶段 8：画布说明便签

| 节点名称 | 节点类型 | 说明内容 |
| :--- | :--- | :--- |
| `Workflow Scope` | `n8n-nodes-base.stickyNote` | 说明当前处于测试阶段（仅生成与存储文案），不包含视频制作或上传节点，默认禁用。 |
| `Length & Retry Policy` | `n8n-nodes-base.stickyNote` | 说明字数策略（最低 1800 / 目标 2500 / 参考上限 3200）及扩写失败后的报错处理原则。 |

---

## 配置参数说明

所有核心参数均集中在 `Channel & Script Configuration`（Set 节点）中，导入后可根据自身频道需求直接修改：

| 参数名 | 默认值 | 类型 | 说明 |
| :--- | :--- | :--- | :--- |
| `nicheOne` | `travel` | String | 第一个趋势检索关键词（用于第 1 路 Google News RSS） |
| `nicheTwo` | `tokyo` | String | 第二个趋势检索关键词（用于第 2 路 Google News RSS） |
| `language` | `zh-CN` | String | 目标输出语言标识 |
| `targetDuration` | `5-10 minutes` | String | 目标视频时长描述（传入提示词与元数据） |
| `minimumScriptCharacters` | `1800` | Number | 文案最低中文字符数（低于此值将触发扩写或终审报错） |
| `targetScriptCharacters` | `2500` | Number | 期望生成的目标中文字符数 |
| `maximumScriptCharacters` | `3200` | Number | 文案长度参考上限 |
| `maxExpansionAttempts` | `3` | Number | 最大允许自动扩写次数上限 |
| `telegram_chat_id` | `YOUR_TELEGRAM_CHAT_ID` | String | 接收文案推送的 Telegram Chat ID（**使用前请替换为你的 ID**） |
| `weaviateCollection` | `YOUR_WEAVIATE_COLLECTION` | String | 目标 Weaviate 集合名称（`Store Script in Weaviate` 会动态读取此项） |

---

## 输出与数据结构

### 1. LLM 生成的 JSON 结构

`Generate Initial Long-form Script` 与 `Expand Script` 均要求严格返回包含以下 9 个字段的合法 JSON：

- `title`：不超过 90 字符的中文视频标题
- `description`：适合 YouTube 的中文简介（含来源链接与标签）
- `tags`：字符串数组，视频标签
- `hook`：20 秒开场钩子
- `outline`：章节对象数组，每项包含 `section`（章节名）与 `purpose`（章节目的），终审要求至少 4 个章节
- `script`：完整中文口播正文
- `fact_check_notes`：事实核查与信息局限说明
- `source_urls`：参考来源 URL 数组，终审要求至少 1 条
- `estimated_duration_minutes`：预估视频时长（分钟）

### 2. 存入 Weaviate 的元数据（12 项）

`Load Script Document` 会在写入 Weaviate 时附加以下元数据：

- `content_type`（固定值 `youtube_long_form_script`）
- `title`
- `trend_title`
- `trend_url`
- `dedupe_key`
- `language`
- `target_duration`
- `script_characters`
- `expansion_attempts`
- `generated_at`（ISO 时间戳）
- `source_urls`（JSON 字符串）
- `fact_check_notes`

---

## 前置条件与凭据配置

在 n8n 中运行本工作流前，需提前配置以下 **4 种凭据**：

| 凭据类型（n8n Credential） | 使用节点 | 用途 |
| :--- | :--- | :--- |
| `openAiApi` | `OpenAI Script Model` | 调用 OpenAI 模型生成初始长文案 |
| `googlePalmApi` | `Google Gemini Chat Model`、`Embeddings Google Gemini` | 调用 Gemini 模型进行文案扩写与向量嵌入 |
| `weaviateApi` | `Store Script in Weaviate` | 连接 Weaviate 向量数据库并写入数据 |
| `telegramApi` | `Notify Script Stored` | 通过 Telegram Bot 发送分段文案通知 |

---

## 快速开始（导入与使用步骤）

1. **导入工作流**
   - 下载本仓库中的 [`youtube-news-script-generation.json`](youtube-news-script-generation.json)。
   - 在 n8n 画布右上角菜单中选择 **Import from File**，导入该 JSON 文件。
2. **绑定凭据**
   - 依次打开 `OpenAI Script Model`、`Google Gemini Chat Model`、`Embeddings Google Gemini`、`Store Script in Weaviate` 和 `Notify Script Stored`，绑定你自己的 API 凭据。
3. **修改配置**
   - 打开 `Channel & Script Configuration` 节点，将 `telegram_chat_id`（`YOUR_TELEGRAM_CHAT_ID`）和 `weaviateCollection`（`YOUR_WEAVIATE_COLLECTION`）替换为你的实际值，并根据需要调整 `nicheOne`、`nicheTwo` 和字数阈值。
4. **测试运行**
   - 点击 n8n 画布下方的 **Test workflow** 手动执行一次，观察各节点输出是否正常、Weaviate 是否写入成功以及 Telegram 是否收到分段消息。
5. **启用定时任务**
   - 确认测试无误后，将工作流右上角开关切换为 **Active**，即可在每天 09:00 自动运行。

---

## 验证状态与使用边界

- 在 n8n 3.4.1 本地环境中，已验证新闻读取、合并、筛选和提示词组装。AI 初稿、扩写、Weaviate 归档和 Telegram 推送尚未完成端到端验证，使用前需要绑定凭据并自行测试。
- 程序按发布时间而非热度选择新闻；RSS 标题和摘要不能代替阅读全文或事实核查，发布前请人工检查选题、来源与关键事实。
- 归档与通知是并行分支，Telegram 消息不代表 Weaviate 一定已写入成功，应分别检查两项结果。
- 字数使用 JavaScript 字符串长度统计，包含标点等字符；目标和参考上限用于提示，终审主要检查最低长度、章节数量和来源字段。

## 注意事项

1. **占位符配置替换**：工作流已移除个人 Chat ID 与集合名称的硬编码，运行前请在 `Channel & Script Configuration` 中将 `YOUR_TELEGRAM_CHAT_ID` 和 `YOUR_WEAVIATE_COLLECTION` 替换为实际值（若为自托管 n8n 且已开启环境变量访问，也可将其改为表达式如 `={{ $env.TELEGRAM_CHAT_ID }}` 与 `={{ $env.WEAVIATE_COLLECTION }}`）。
2. **扩写上限说明**：默认允许最多 `3` 次自动扩写（`maxExpansionAttempts: 3`），画布便签与节点配置已保持一致；若希望减少扩写次数，直接调整 `Channel & Script Configuration` 中的 `maxExpansionAttempts` 即可。
