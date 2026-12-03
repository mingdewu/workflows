# ArticleCraft AI 英语词汇学习机器人（Telegram + Notion + Gemini + Google Translate）

基于 n8n 构建的端到端英语词汇学习与阅读强化机器人。通过 Telegram 机器人与 Notion 生词本联动，支持**生词自动翻译与去重入库**、**基于遗忘优先级的 CEFR 自适应英文短文生成**、**一键批量标记已掌握**，以及**结合原文语境的 AI 生词精讲卡片**。

## 核心功能与指令说明

| 指令 / 交互方式 | 功能说明 | 示例 |
| :--- | :--- | :--- |
| `new <word1> <word2> ...` 或直接发送英文单词 | 对输入单词转小写并去重，检查 Notion 是否已存在后，调用 Google Translate 翻译为简体中文并写入 Notion 生词本 | `new vintage eloquent` 或 `serendipity` |
| `article` 或 `article <数量>` | 从 Notion 拉取未掌握单词（`Mastered` 未勾选），优先挑选从未练习或最久未复习的词汇（默认 5 个，支持 1–20 个），调用 Gemini 生成自适应 CEFR 难度的英文短文并附带交互按钮 | `article` 或 `article 8` |
| 点击 `all_mastered` 按钮（或发送 `all_mastered`） | 提取当前短文中所有加粗的目标生词，在 Notion 中批量勾选 `Mastered` 为已掌握并回复确认清单 | 点击短文下方按钮 `all_mastered` |
| 点击 `not yet` 按钮（或发送 `not_yet`） | 发送带 `ForceReply` 的复习引导消息（附带原文），提示用户回复需要重点复习的生词 | 点击短文下方按钮 `not yet` |
| 回复包含「重点复习」的引导消息并输入单词 | 调用 Gemini 结合原文上下文生成结构化精讲卡片（音标、记忆巧思、原文语境剖析、拓展搭配、避坑指南） | 回复引导消息并发送 `eloquent` |
| `help` / `/help` / `/start` / `帮助` | 返回清晰的功能菜单与使用示例 | `help` |
| 其他无法识别的输入 | 进入 Fallback / Error 分支，提示输入 `help` 查看帮助 | 任意非指令文本或非文本消息 |

## 优化亮点

相比基础版工作流，本版本包含以下关键修复与体验升级：

- **批量加词不再刷屏**：`Send a text message1` 启用 `executeOnce: true`，一次添加多个单词仅汇总发送一条确认通知。
- **Notion 写入前自动判重**：新增 `Check Existing in Notion` 与 `Filter New Words` 节点，自动跳过已存在于 Notion 的单词，避免重复建页；全部重复时返回友好提示。
- **专用帮助菜单与路由安全防护**：新增 `Send Help Menu` 分支并在 `Command Clear` 中统一提取 `callback_data` 与 `reply_to_text`，解决原版 `help` 被误当生词入库以及空字段引用触发异常的问题。
- **统一 Telegram HTML 渲染**：所有富文本响应统一使用 `parse_mode: "HTML"`（生词以 `<b>word</b>` 标记并对动态文本做 HTML 转义），确保 Telegram 稳定生成 `bold` entity，避免 `all_mastered` 漏抓生词。
- **智能复习优先级与空词库保护**：`random shuffle words` 优先选取无 `Last Forgotten At` 记录或距今最早的未掌握词汇并在同组内 Fisher-Yates 洗牌；词库暂无待复习词时通过 `Check Has Unmastered Words` 友好提示，不再调用 Gemini 报错。
- **画布泳道分组与无交叉连线布局**：使用 9 个彩色 `Sticky Note`（1 个总览便签 `画布说明：配置与使用指南` + 8 个泳道分组便签 `画布分组：0` 至 `画布分组：7`）将全部 29 个功能节点划分为清晰泳道，按 `280px` 统一列距、从上到下严格对齐 `Switch` 输出端口，实现无交叉连线的清晰画布视图。

## 工作流程

```mermaid
flowchart LR
    subgraph L0["0. 入口与路由"]
        T["Commands Input<br/>(Telegram Trigger)"] --> C["Command Clear<br/>提取文本/ChatID/回调/回复原文"]
        C --> S{"New finish mastered Function<br/>(Switch 路由)"}
    end

    subgraph L1["1. 生词语境精讲"]
        GWC["Generate Word Card<br/>(Gemini 2.5 Flash)"] --> EWA["Explain Words By AI<br/>(Telegram HTML 精讲卡片)"]
    end

    subgraph L2["2. 帮助菜单"]
        SHM["Send Help Menu<br/>(Telegram 帮助菜单)"]
    end

    subgraph L3["3. 批量标记已掌握"]
        GMW["Get Mastered Words<br/>(Code 提取加粗单词)"] --> FWN["Find Words in Notion<br/>(Notion 检索页面)"]
        FWN --> MC["mastered check<br/>(Notion 勾选 Mastered)"]
        MC --> AMM["All_Mastered message<br/>(Telegram 汇总反馈)"]
    end

    subgraph L4["4. 生成自适应英文短文"]
        GNW["Get the new Words<br/>(Notion 拉取未掌握词)"] --> RSW["random shuffle words<br/>(遗忘优先 + 随机洗牌)"]
        RSW --> CHW{"Check Has Unmastered Words<br/>(IF 是否有词)"}
        CHW -->|"true"| MAD["Mark a Date<br/>(Notion 记录批次ID与日期)"]
        CHW -->|"true"| GAK["Get Article Keywords<br/>(Set 提取关键词)"]
        GAK --> AGG["Aggregate to 1 array<br/>(Aggregate 聚合数组)"]
        AGG --> AG["Article Generate<br/>(Gemini 2.5 Flash 自适应短文)"]
        AG --> RTU["Reply to User<br/>(Telegram + 内联按钮)"]
        CHW -->|"false"| NUW["No Unmastered Words Reply<br/>(Telegram 空词库提示)"]
    end

    subgraph L5["5. 重点复习引导"]
        RR["Review Reminder<br/>(Telegram ForceReply 引导)"]
    end

    subgraph L6["6. 批量加词与去重"]
        ANV["add new Vab<br/>(Code 清洗去重)"] --> CEN["Check Existing in Notion<br/>(Notion 判重查询)"]
        CEN --> FNW["Filter New Words<br/>(Code 过滤已存在单词)"]
        FNW --> HNW{"Has New Words<br/>(IF 是否有新词)"}
        HNW -->|"true"| TTL["Translate to target Language<br/>(Google Translate zh-CN)"]
        TTL --> CE["Create a elaborate<br/>(Notion 新建词条)"]
        CE --> STM["Send a text message1<br/>(Telegram 汇总通知)"]
        HNW -->|"false"| AER["Already Exists Reply<br/>(Telegram 重复提醒)"]
    end

    subgraph L7["7. 兜底与错误处理"]
        RFH["Reply for help command<br/>(Telegram 兜底提示)"]
    end

    S -->|"0: 回复含「重点复习」"| GWC
    S -->|"1: /start /help help 帮助"| SHM
    S -->|"2: all_mastered"| GMW
    S -->|"3: article [数量]"| GNW
    S -->|"4: not_yet"| RR
    S -->|"5: new ... / 英文单词"| ANV
    S -->|"6: Fallback / 7: Error"| RFH
```

### 节点说明（共 29 个功能节点 + 9 个画布便签）

> 画布中包含 1 个总览说明便签（`画布说明：配置与使用指南`，位于入口左上方，方便导入后直接在画布内查看凭据绑定与使用方式），以及 `画布分组：0. 入口与路由` 至 `画布分组：7. 兜底与错误处理` 共 8 个彩色 `Sticky Note` 泳道背景图层，分别对应下方 8 组逻辑区域，节点按统一列距排布，避免连线交叉。

#### 入口与路由（3 个节点）
1. **`Commands Input`**（`Telegram Trigger`）：监听 Telegram Bot 的 `message` 与 `callback_query` 事件。
2. **`Command Clear`**（`Set`）：统一规整 `message.text`（去首尾空白）、`message.chat.id`（兼容普通消息与按钮回调）、`callback_data`（小写）及 `reply_to_text`，防止后续表达式访问空对象报错。
3. **`New finish mastered Function`**（`Switch`）：根据输入特征分发至 7 条分支，配置 `fallbackOutput: "extra"` 与 `onError: "continueErrorOutput"` 兜底异常消息。

#### 分支 1：语境词汇精讲卡片（2 个节点）
4. **`Generate Word Card`**（`Google Gemini`）：使用 `models/gemini-2.5-flash`，结合用户回复的生词与被引用文章原文，按 Telegram HTML 格式生成含音标、记忆巧思、原句精析、拓展搭配与避坑指南的精讲卡片。
5. **`Explain Words By AI`**（`Telegram`）：以 `parse_mode: "HTML"` 将精讲卡片发送给用户。

#### 分支 2：帮助菜单（1 个节点）
6. **`Send Help Menu`**（`Telegram`）：响应 `help`、`/help`、`/start` 或 `帮助`，返回完整指令列表与用法示例。

#### 分支 3：批量标记已掌握（4 个节点）
7. **`Get Mastered Words`**（`Code`，`executeOnce: true`）：从回调原消息的 `entities`（`type === 'bold'`）提取所有加粗生词（失败时回退匹配 `<b>...</b>`），去重并转为小写。
8. **`Find Words in Notion`**（`Notion`）：按 `Word|title` 精确查询对应的 Notion 数据库页面。
9. **`mastered check`**（`Notion`）：将匹配到的页面 `Mastered|checkbox` 更新为 `true`。
10. **`All_Mastered message`**（`Telegram`，`executeOnce: true`）：对结果做 HTML 转义后，汇总发送已标记掌握的单词与中文释义清单。

#### 分支 4：自适应英文短文生成（9 个节点）
11. **`Get the new Words`**（`Notion`，`alwaysOutputData: true`）：从 Notion 拉取最多 200 条未勾选 `Mastered` 的生词。
12. **`random shuffle words`**（`Code`）：解析 `article <数量>`（默认 5 个，限制在 1–20 个），清洗去重后按 `Last Forgotten At` 日期升序分组（未练过优先、最久未复习优先），在每组内执行 Fisher-Yates 随机洗牌并截取目标数量；若无可用生词则返回 `hasWords: false`。
13. **`Check Has Unmastered Words`**（`IF`）：判断 `hasWords` 是否为 `true`。
14. **`No Unmastered Words Reply`**（`Telegram`，`executeOnce: true`）：当没有待复习单词时，引导用户使用 `new` 添加新词汇。
15. **`Mark a Date`**（`Notion`）：与短文生成并行执行，为本轮抽中的生词记录 `Last Practice Set ID`（`$execution.id`）和 `Last Forgotten At`（`$now.format('yyyy年M月d日')`）。
16. **`Get Article Keywords`**（`Set`）：仅保留 `property_word` 字段供聚合使用。
17. **`Aggregate to 1 array`**（`Aggregate`）：将多条单词记录聚合成单个 `property_word` 数组。
18. **`Article Generate`**（`Google Gemini`）：使用 `models/gemini-2.5-flash` 根据词汇整体 CEFR 难度自适应创作英文短文，要求全部目标词以 `<b>keyword</b>` 标记并控制在 3500 字符内。
19. **`Reply to User`**（`Telegram`）：以 `HTML` 模式发送生成短文，并在消息底部附加 `all_mastered` 与 `not yet` 内联按钮。

#### 分支 5：重点复习引导（1 个节点）
20. **`Review Reminder`**（`Telegram`）：提取短文中首个加粗生词作为示例，通过 `ForceReply` 发送带原文的引导提示消息，方便用户直接回复单词触发精讲。

#### 分支 6：批量加词与 Notion 去重（8 个节点）
21. **`add new Vab`**（`Code`）：剥离可选的 `new` 前缀，按空白拆分、转小写、过滤空值并在单次输入内去重。
22. **`Check Existing in Notion`**（`Notion`，`alwaysOutputData: true`）：逐词检索 Notion 是否已存在同名词条。
23. **`Filter New Words`**（`Code`，`executeOnce: true`）：对比请求单词与 Notion 已有记录，拆分为待新增列表 `toAdd` 与已跳过重复列表 `skipped`。
24. **`Has New Words`**（`IF`）：判断是否存在需要新增的单词（`hasNew === true`）。
25. **`Already Exists Reply`**（`Telegram`，`executeOnce: true`）：当提交的单词全部已存在时，返回重复提示列表。
26. **`Translate to target Language`**（`Google Translate`）：将待新增单词翻译为简体中文（`zh-CN`）。
27. **`Create a elaborate`**（`Notion`）：在 Notion 生词本中创建新页面，写入 `Word` 与 `Chinese Meaning`。
28. **`Send a text message1`**（`Telegram`，`executeOnce: true`）：汇总发送本次新增成功的单词及释义，并在有重复时附带跳过提示。

#### 分支 7：兜底与错误处理（1 个节点）
29. **`Reply for help command`**（`Telegram`）：处理未匹配规则的输入或上游异常，引导用户输入 `help`。

## Notion 数据库结构（`English Vocabulary`）

请在 Notion 中创建（或复用）包含以下属性的数据库：

| 属性名（Property Name） | 类型（Type） | 用途说明 |
| :--- | :--- | :--- |
| `Word` | `Title` | 英文单词（工作流写入时自动规范化为小写） |
| `Chinese Meaning` | `Rich text` | 由 Google Translate 自动填充的简体中文释义 |
| `Mastered` | `Checkbox` | 是否已掌握；勾选后不再参与 `article` 抽词 |
| `Last Practice Set ID` | `Rich text` | 最近一次参与文章练习的 n8n 执行 ID（`$execution.id`） |
| `Last Forgotten At` | `Rich text` | 最近一次抽取练习的日期（`yyyy年M月d日` 格式，用于复习优先级排序） |

## 准备条件

- **n8n**：建议使用兼容 `@n8n/n8n-nodes-langchain`（Google Gemini 节点 v1.2）与 `Switch` v3.4 / `IF` v2.2 的 n8n 版本（本工作流导出环境支持 `executionOrder: "v1"`）。
- **Telegram Bot 凭据**：通过 `@BotFather` 创建机器人并获取 Bot Token；n8n 实例需具备 Telegram 可访问的公网 HTTPS Webhook 地址。
- **Notion OAuth2 凭据与数据库**：创建 Notion Integration 并配置 OAuth2 凭据，且务必将目标数据库（`English Vocabulary`）与该 Integration 共享授权（Connect to）。
- **Google Translate OAuth2 凭据**：在 Google Cloud Console 中启用 Cloud Translation API 并配置 OAuth2 凭据。
- **Google Gemini API 凭据**：准备有效的 Google Gemini（PaLM）API Key，并确保账号有权限调用 `models/gemini-2.5-flash`。

## 导入与配置

1. 下载本目录中的工作流文件 [`articlecraft-ai-vocab-bot-telegram.json`](articlecraft-ai-vocab-bot-telegram.json)，在 n8n 中选择 **Import from File** 导入。
2. 为以下 **10 个 Telegram 节点** 绑定你的 Telegram API 凭据：
   - `Commands Input`（触发器）
   - `Explain Words By AI`
   - `Send Help Menu`
   - `All_Mastered message`
   - `No Unmastered Words Reply`
   - `Reply to User`
   - `Review Reminder`
   - `Already Exists Reply`
   - `Send a text message1`
   - `Reply for help command`
3. 为以下 **6 个 Notion 节点** 绑定你的 Notion OAuth2 凭据，并在其中 **4 个检索/创建节点** 中将 `YOUR_NOTION_DATABASE_ID` 替换为你的实际 Notion 数据库（或从下拉列表中选择 `English Vocabulary`）：
   - 需替换数据库 ID：`Find Words in Notion`、`Get the new Words`、`Check Existing in Notion`、`Create a elaborate`
   - 仅需绑定凭据（按页面 ID 更新）：`mastered check`、`Mark a Date`
4. 为以下 **2 个 Google Gemini 节点** 绑定你的 Google Gemini (PaLM) API 凭据：
   - `Generate Word Card`
   - `Article Generate`
5. 打开 **`Translate to target Language`** 节点，绑定你的 Google Translate OAuth2 凭据。
6. 保存并开启（Active）工作流，先向 Telegram 机器人发送 `help`，再依次测试 `new apple`、`article`、按钮交互及回复生词精讲。

## 注意事项与已知限制

- **脱敏说明**：本目录中的工作流 JSON 已移除原 n8n 实例 ID、Webhook ID、全部凭据 ID 及原 Notion 数据库 ID（已替换为 `YOUR_NOTION_DATABASE_ID`），导入后必须按上文重新配置凭据与数据库引用。
- **智能复习排序机制**：`random shuffle words` 会按 `Last Forgotten At`（格式 `yyyy年M月d日`）升序优先抽取从未练习过或距今最早的未掌握生词，且每次最多从 Notion 拉取 `200` 条未掌握记录、`article <数量>` 单次限制抽取 `1–20` 个单词。
- **HTML 渲染与加粗识别**：`Article Generate` 与 `Generate Word Card` 的 Prompt 已约束模型输出 Telegram HTML 标签（`<b>`、`<i>`、`<code>`）并控制长度不超过 3500 字符，从而确保 `all_mastered` 能稳定识别加粗生词；若极端情况下模型输出未转义的 `<` / `>` / `&`，可能导致 Telegram 接口报错。
- **大小写判重习惯**：工作流写入 `Word` 时会统一转换为小写，但 Notion 原生标题精确筛选可能区分大小写；若此前曾手动录入首字母大写的单词，建议统一改为小写以确保判重与 `all_mastered` 精准匹配。
- **`Reply for help command` 的按钮保护**：`Reply for help command` 同样兼容 `callback_query` 来源的 Chat ID，但建议所有新交互尽量通过 `Commands Input` 与 `Switch` 路由规则明确覆盖。
