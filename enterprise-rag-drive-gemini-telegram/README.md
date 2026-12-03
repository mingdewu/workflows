# 企业 RAG 知识问答

将企业资料导入 Gemini File Search，通过 n8n 聊天或 Telegram 文字问题查询相关内容。工作流还预留 Retell 语音入口。

## 工作流程

![企业 RAG 工作流主要路径概览](workflow-overview.svg)

此图为主要路径概览，非 n8n 逐节点画布截图。

- Google Drive 文件夹新增受支持的文件后，工作流下载文件、上传到 Gemini 并检查索引状态。
- n8n 文字聊天和 Telegram 私聊文字共用知识库检索；有可用引用时返回来源。
- Retell Webhook 是预留的语音代理接入点，需要单独配置。

## 准备条件

- n8n 3.4.1（构建与隔离导入使用的版本）
- Google Drive 凭据和用于存放文档的文件夹
- Gemini API 凭据及已创建的 File Search Store
- 使用 Telegram 时，需要机器人凭据和 Telegram 可访问的 HTTPS Webhook
- 使用 Retell 时，需要完成 Retell 与 Webhook 的独立配置

## 导入与配置

1. 下载并在 n8n 导入 [`enterprise-rag-drive-gemini-telegram.json`](enterprise-rag-drive-gemini-telegram.json)。
2. 重新配置 Google Drive、Gemini 和 Telegram 所需凭据，选择 Drive 文件夹。
3. 打开「配置知识库并识别入口」，将 `fileSearchStores/REPLACE_ME` 替换为实际知识库资源名，核对模型是否可用。
4. 若使用 Retell，修改 Webhook 路径并配置认证。若使用 Telegram，配置公网 Webhook 并限制使用者访问。
5. 上传测试文档并确认索引成功，再通过文字提问核对答案和来源。

## 当前状态

工作流为草稿，真实 Google Drive、Gemini 和 Telegram 的完整链路尚未验证。当前 Telegram 分支只处理私聊文字消息，语音消息的转写和语音回复尚未实现。Drive 分支关注新增文件，修改、删除和去重需要另行处理。具体可用性以实际凭据、服务配置和测试结果为准。
