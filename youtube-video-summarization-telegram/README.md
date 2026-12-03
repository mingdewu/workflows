# AI YouTube 视频总结与分析（Telegram + DeepSeek）

通过 Telegram 机器人发送 YouTube 视频链接，自动获取视频信息与字幕内容，调用 DeepSeek 大模型生成结构化的简体中文总结并回传到 Telegram。

## 工作流程

```mermaid
flowchart LR
    A["Receive Youtube link<br/>(Telegram Trigger)"] --> B["Send a text message<br/>回复「正在处理」"]
    B --> C["Get YouTube URL<br/>提取消息文本"]
    C --> D["YouTube Video ID<br/>正则提取 11 位视频 ID"]
    D --> E["Get YouTube Video<br/>获取标题与简介"]
    E --> F["transcript<br/>Supadata API 获取字幕"]
    F -->|成功| G["Concatenate<br/>拼接字幕文本"]
    F -->|失败| H["message report<br/>回复「请稍后重试」"]
    G --> I["Summarize & Analyze Transcript<br/>简体中文结构化总结"]
    M["DeepSeek Chat Model<br/>(deepseek-v4-pro)"] -.->|ai_languageModel| I
    I --> J["Response Object<br/>整理返回字段"]
    J --> K["Reply message<br/>HTML 转义并回复 Telegram"]
```

### 节点说明（共 12 个节点）

1. **`Receive Youtube link`**（`Telegram Trigger`）：监听 Telegram Bot 收到的 `message` 消息。
2. **`Send a text message`**（`Telegram`）：收到消息后立即向同一会话回复「正在处理」，告知用户任务已开始。
3. **`Get YouTube URL`**（`Set`）：从触发消息的 `message.text` 中读取文本并保存为 `youtubeUrl`。
4. **`YouTube Video ID`**（`Code`）：使用正则表达式从 `youtube.com` 或 `youtu.be` 链接中提取 11 位视频 ID（`videoId`）。
5. **`Get YouTube Video`**（`YouTube`）：调用 YouTube Data API 获取视频的标题（`snippet.title`）、简介（`snippet.description`）和视频 `id`。
6. **`transcript`**（`HTTP Request`）：请求 Supadata Transcript API（`https://api.supadata.ai/v1/transcript?url=https://www.youtube.com/watch?v=<id>&text=true`）获取纯文本字幕。
   - 已开启失败重试（`retryOnFail: true`），每次重试间隔 5000 毫秒（5 秒）。
   - 若最终仍失败，工作流进入错误分支，由 **`message report`**（`Telegram`）向用户回复「请稍后重试」。
7. **`Concatenate`**（`Summarize`）：将字幕返回的 `content` 字段按空格拼接整理为单段文本。
8. **`Summarize & Analyze Transcript`**（`Basic LLM Chain`）与 **`DeepSeek Chat Model`**（`DeepSeek`）：
   - 使用 DeepSeek 模型（默认配置为 `deepseek-v4-pro`）分析字幕内容。
   - 无论原视频是英文、日文、韩文还是其他语言，Prompt 均要求统一翻译并输出为**简体中文**，包含「核心总结」和「主要话题」两部分，同时保留关键术语原文。
9. **`Response Object`**（`Set`）：汇总最终结果对象，包含 `summary`、`topics`（默认 `[]`）、`title`、`description`、`id` 与 `youtubeUrl`。
10. **`Reply message`**（`Telegram`）：对标题、链接与总结文本执行 `&`、`<`、`>` 的 HTML 转义后，以 `parse_mode: HTML` 格式将总结发送回原 Telegram 会话。

## 准备条件

- **n8n**：建议使用 n8n `3.4.1` 或兼容版本（需内置 `@n8n/n8n-nodes-langchain` DeepSeek 与 Basic LLM Chain 节点）。
- **Telegram Bot 凭据**：通过 `@BotFather` 创建机器人并取得 Token；n8n 实例需具备 Telegram 可访问的公网 Webhook 地址。
- **YouTube OAuth2 凭据**：在 Google Cloud Console 中创建项目、启用 **YouTube Data API v3**，并配置 OAuth2 凭据。
- **Supadata API Key**：注册 [Supadata](https://supadata.ai/) 获取用于拉取 YouTube 字幕的 API Key。
- **DeepSeek API 凭据**：准备有效的 DeepSeek API Key，并确认账号有权限调用 `deepseek-v4-pro`（若无权限或模型名不同，可在节点中改用 `deepseek-chat` 等可用模型）。

## 导入与配置

1. 下载本目录中的工作流文件 [`youtube-video-summarization-telegram.json`](youtube-video-summarization-telegram.json)，在 n8n 中选择 **Import from File** 导入。
2. 为以下 4 个 Telegram 节点绑定你的 Telegram API 凭据：
   - `Receive Youtube link`
   - `Send a text message`
   - `message report`
   - `Reply message`
3. 打开 **`Get YouTube Video`** 节点，绑定你的 YouTube OAuth2 凭据。
4. 打开 **`transcript`**（HTTP Request）节点，将 Header 参数 `x-api-key` 的占位符 `YOUR_SUPADATA_API_KEY` 替换为真实的 Supadata API Key（建议改为使用 n8n 的 Header Auth 凭据管理密钥）。
5. 打开 **`DeepSeek Chat Model`** 节点，绑定你的 DeepSeek API 凭据，并确认所选模型在当前账号下可用。
6. 保存并开启（Active）工作流，向你的 Telegram 机器人发送一条 YouTube 视频链接即可验证完整流程。

## 回复内容格式

机器人处理完成后会按以下结构返回消息：

```text
📺 <视频标题>

🔗 <原始 YouTube 链接>

📝 视频总结

# 核心总结
...

# 主要话题
## 话题 1：...
- **核心概念**：...
- **具体细节**：...
```

## 注意事项与已知限制

- **脱敏说明**：导出的工作流 JSON 已移除原实例的凭据 ID、Webhook ID、账户共享信息及硬编码的 Supadata API Key，导入后必须重新配置所有凭据。
- **链接校验**：工作流默认假定收到的消息包含有效的 `youtube.com` 或 `youtu.be` 链接；若收到普通文本导致正则提取出 `videoId: null`，`Get YouTube Video` 节点会报错，可按需在 `YouTube Video ID` 后添加 `IF` 节点进行空值拦截。
- **字幕可用性**：总结质量与可用性依赖 Supadata API 是否能获取到视频字幕；对于无字幕视频或接口限流情况，将触发错误分支并返回「请稍后重试」。
- **消息长度限制**：Telegram 单条消息存在 4096 字符上限，超长视频总结可能触发发送失败，建议视需要增加分段发送逻辑。
- **格式渲染**：`Reply message` 当前启用了 `parse_mode: HTML` 并对正文做了基础 HTML 转义，LLM 输出的 `#`、`*` 等 Markdown 符号会按原样文本展示；如需加粗/标题样式渲染，可额外添加 Markdown 转 Telegram HTML 处理步骤。
