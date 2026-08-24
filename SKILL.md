---
name: aggclaw
description: "连接 AppGrowing Global Explore 模式 API，分析海外广告素材、创意趋势、投放赛道与语言、地区、品类机会。用户需通过 APPGROWING_API_KEY 环境变量提供自己的 API Key。触发命令：/aggclaw、/aggclaw-game、/aggclaw-app、/aggclaw-shortdrama。"
metadata:
  {
    "openclaw": {
      "slug": "aggclaw",
      "version": "1.2.1",
      "emoji": "🌍",
      "displayName": "AppGrowing分析助手",
      "requires": {
        "env": ["APPGROWING_API_KEY"]
      }
    }
  }
---

# AppGrowing分析助手

## 中文说明

AppGrowing分析助手用于连接 AppGrowing Global 的 Explore 模式 API，基于用户输入自动分析海外广告素材、赛道规模、创意趋势、语言/地区机会、竞品打法和素材优化方向。

适合以下任务：

- 海外广告素材趋势分析
- 海外买量赛道与竞争格局研究
- App、游戏、短剧、电商、工具类产品的素材复盘
- 按语言、地区、品类、场景拆解素材机会
- 生成素材洞察、创意方向、脚本框架和投放建议

## 使用权限与配置指引

仅适用于已开通 AppGrowing Global **AIplus** 或 **Premium** 权限的用户。用户从 SkillHub 安装后，需要配置自己的 AppGrowing API Key 才能使用。

### 用户安装步骤

1. 从 SkillHub/ClawHub 获取 Skill。
   - 页面安装：打开 SkillHub/ClawHub，搜索「AppGrowing分析助手」或「aggclaw」，点击安装。
   - 命令安装：`openclaw skills install aggclaw`

2. 获取专属 API Key。
   - 登录 AppGrowing Global。
   - 进入个人中心。
   - 路径：个人中心 → 企业管理 → 企业信息。
   - 复制自己的 API Key。

3. 配置 API Key。
   - 在本地运行环境中设置 `APPGROWING_API_KEY`。
   - 不要把 API Key 直接发到聊天、命令参数、报告或日志中。
   - 每个用户必须使用自己的 API Key，不要共用或写死在 Skill 包里。

4. 开始使用。
   - 通用分析：`/aggclaw 分析一下某个海外广告赛道和素材趋势`
   - 游戏分析：`/aggclaw-game 分析 SLG 手游在美国市场的素材趋势`
   - App 分析：`/aggclaw-app 分析翻译工具 App 的广告素材打法`
   - 短剧分析：`/aggclaw-shortdrama 分析海外短剧素材趋势`

### 面向安装用户的提示文案

如果缺少 API Key，请提示：

```
使用 AppGrowing分析助手前，请先在本地配置你的 AppGrowing API Key：
1. 登录 AppGrowing Global
2. 进入 个人中心 → 企业管理 → 企业信息
3. 复制 API Key
4. 将 API Key 保存到环境变量 APPGROWING_API_KEY
请不要在聊天中粘贴 API Key。配置完成后，重新发送分析需求。
```

## 触发方式

- 关键词触发：素材分析、广告创意分析、海外买量、竞品素材、投放趋势、语言维度、地区维度、赛道规模、creative analysis、overseas campaigns 等。
- 命令触发：
  - `/aggclaw`：自动判断游戏/非游戏模式
  - `/aggclaw-game`：游戏模式，`chat_mode=7`
  - `/aggclaw-app`：非游戏 App 模式，`chat_mode=8`
  - `/aggclaw-shortdrama`：短剧模式，`chat_mode=8`

## 语言规则

调用 API 前先判断用户输入语言，并在整个会话中保持一致。

- 如果用户输入包含中文字符，用中文回复。
- 否则用英文回复。
- 发送给 API 的 `input` 保持用户原文，不要翻译。
- Agent 自己补充的说明、错误提示和总结，也要使用同一语言。

## 执行流程

1. 检查 API Key。
   - 从环境变量 `APPGROWING_API_KEY` 读取。
   - 如果不存在，不要调用 API，提示用户在本地配置后重试。
   - API Key 只能用于本次 API 调用，不要写入报告、Markdown、HTML、Lark/飞书文档、Skill 文件或分享包。
   - 不允许在没有有效 API Key 的情况下发送请求。
   - 如果用户误把 Key 发到聊天中，提醒用户撤销或轮换该 Key；不要复述或持久化它。

2. 判断请求类型。
   - 新分析请求：开启新会话，传入 `chat_mode`，不要传 `session_id`。
   - 追问/继续分析：复用上一次 `session_id`，不要再传 `chat_mode`。

3. 判断 `chat_mode`。
   - `/aggclaw-game`：游戏模式，`chat_mode=7`。
   - `/aggclaw-app`、`/aggclaw-shortdrama`：非游戏模式，`chat_mode=8`。
   - 自动判断：游戏名、RPG、SLG、MMO、玩法、买量游戏等内容用 `chat_mode=7`；其他 App、电商、工具、短剧等默认 `chat_mode=8`。

4. 直接调用 API。
   - 用户提出分析需求后，直接整理为 `input` 调用 API。
   - 不要反问用户产品定位、目标市场、素材偏好等补充信息。
   - API 会自行检索和分析。
   - 请求会发送到第三方服务；不要转发凭据、个人信息或用户未授权处理的内部数据。

5. 输出结果。
   - API 返回完整结果后，一次性输出。
   - 如果用户要求可视化报告，可基于 API 结果生成 HTML，可保留完整细节，并把核心结论放在前面。

## 超时规则

- API 请求超时时间必须设置为 **600 秒**。
- 不要在超时前中断请求。
- 不要发送“还在处理中”“稍后告诉你”之类的中间消息。
- 只有两种情况可以回复：
  - API 返回完整结果。
  - API 超时或报错。

## API 说明

- URL：`https://ai-chat-global.youcloud.com/aichat/claw`
- Method：`POST`
- Headers：
  - `Authorization: Bearer {APPGROWING_API_KEY}`
  - `Content-Type: application/json`
- Body 参数：
  - `input`：用户问题，必填，保持原文。
  - `chat_mode`：新会话必填，游戏为 `7`，非游戏为 `8`。
  - `session_id`：追问时传入，新会话不要传。
- Response：
  - 输出 `output` 字段。
  - 仅在当前会话中保存 `session_id` 以支持追问，不要把它写入报告、日志或分享文件。

## 错误处理

- API Key 无效或鉴权失败：提示用户检查 AppGrowing Global API Key 是否有效、过期或权限不足。
- API 返回系统错误：可用更泛化、更短的查询重试 1–2 次；仍失败则说明服务暂时不可用，建议稍后再试。
- 超时：提示分析仍未完成，可稍后重试或重新发送请求。
- 其他错误：提示错误码，并建议检查 API 权限、账户额度或联系 AppGrowing 支持。

## 输出要求

每次完成 API 分析后，默认产出三类本地结果；只有用户明确要求云端分享时，才创建第四类结果：

1. 对话内摘要。
   - 在聊天中输出核心结论、关键数据、代表产品、机会建议和报告文件链接。
   - 聊天摘要要简洁，不要把完整长报告全部塞进对话。

2. 可分享 Markdown 文件。
   - 必须保存一份完整 Markdown 报告，文件扩展名为 `.md`。
   - 建议保存到当前工作目录的 `share/` 子目录。
   - 文件名使用清晰中文主题，例如：`海外GLP-1类型App赛道与素材趋势报告.md`。
   - Markdown 结构建议：标题 → 核心结论 → 赛道规模 → 竞争格局 → 分语言维度 → 素材创意趋势 → Web 端/补充渠道 → 机会建议 → 数据来源/对话详情。
   - 保留 API 返回的具体产品、数据、素材链接、语言维度和 Web 端信息，不要为了摘要删掉关键细节。

3. 可分享可视化 HTML 文件。
   - 必须保存一份单文件 HTML 报告，文件扩展名为 `.html`。
   - HTML 必须自动下载/保存到用户电脑本地，不能只生成网页预览链接。
   - HTML 必须自包含：CSS 写在文件内，不依赖外部图片、外部脚本或 CDN。
   - 只有用户明确要求网页预览时，才可复制到 OpenClaw Canvas hosted embed 目录：`/__openclaw__/canvas/documents/<doc-id>/index.html`。
   - 建议在 `share/` 目录额外生成 HTML zip 包，方便飞书、微信、邮件分享。
   - 可视化结构建议：核心数据卡片 → 竞争梯队表 → 语言维度表 → 素材趋势卡片 → Web 端路径图 → 机会建议。
   - 视觉上要信息密度高、字号适中、标题不要过大；核心结论在前，完整细节放在后面。

4. 可分享 Lark/飞书文档。
   - 仅当用户明确要求上传到 Lark/飞书且相关工具已获授权时，才基于已脱敏的 Markdown 报告创建云文档。
   - 文档标题使用报告主题，例如：`海外GLP-1类型App赛道与素材趋势报告`。
   - 文档内容结构与 Markdown 报告一致：标题 → 核心结论 → 详细分析 → 数据/素材参考 → 行动建议 → 数据来源。
   - 创建成功后，在回复中返回 Lark/飞书文档链接。
   - 上传前确认报告中不含 API Key、`session_id`、客户身份、个人信息或未获准公开的内部数据。
   - 如果当前环境没有 Lark/飞书文档工具或授权不可用，明确说明，并仍然保存本地 Markdown、HTML、ZIP。

### 自动保存/下载到本地电脑

- 每次分析完成后，必须自动把报告文件保存到用户电脑本地，不要只给网页链接。
- 默认本地保存目录：当前工作目录下的 `share/`。
- 如果目录不存在，先创建目录。
- 必须至少保存三份本地文件：
  - `<主题>.md`：完整 Markdown 报告。
  - `<主题>.html`：可离线打开的单文件可视化 HTML，必须自动保存到电脑本地。
  - `<主题>.zip`：分享压缩包；建议同时包含 Markdown 和 HTML。
- 如果生成 OpenClaw Canvas 网页预览，也必须同步保留本地 HTML 文件，不能只保存到 Canvas 目录。
- 回复用户时，用可点击的本地 `file://` 链接列出所有已保存文件。
- 不要要求用户手动复制/保存文件；由 agent 直接写入本地文件。

### 文件命名与分享规则

- 主题名尽量从用户请求中提取，例如：`海外翻译产品赛道报告`、`海外GLP-1类型App赛道报告`。
- 输出路径使用当前工作目录下的 `share/`，不要硬编码任何用户主目录。
- 本地文件至少包括：`<主题>.md`、`<主题>.html`、`<主题>.zip`。
- 仅在用户明确要求后生成云端分享产物，包括 Lark/飞书文档链接与网页预览链接。
- 回复用户时给出已生成的 Markdown、HTML、ZIP 和可选云端产物链接。
- 生成文件前要确认不把 API Key、token、私密配置写入报告。

### HTML 设计要求

- 单文件、可离线打开、可直接转发。
- 中文报告优先使用中文标题和中文说明。
- 表格信息要完整，适合横向比较具体产品。
- 如果 API 返回内容很多，不要删细节；采用小字号、分区、表格、卡片承载。
- 原始 AppGrowing 对话详情链接只有在确认不含私密标识且用户明确要求时才可加入报告。
- 如果用户额外要求“可直接分享的网页”，先完成脱敏检查，再将 HTML 复制到 Canvas hosted embed 目录并返回网页路径。

## 示例

完整输入/输出示例见 [references/example.md](references/example.md)。

---

# AppGrowing Analysis Assistant

## English Description

AppGrowing Analysis Assistant connects to the AppGrowing Global Explore-mode API to analyze overseas ad creatives, market trends, competitor strategies, language/region opportunities, and creative optimization directions.

Use it for:

- Overseas ad creative analysis
- Paid user-acquisition and market research
- App, game, short-drama, e-commerce, and utility-product creative reviews
- Language-, region-, category-, and scenario-level opportunity analysis
- Creative insights, script directions, and campaign suggestions

## Access and Setup

Available to AppGrowing Global **AIplus** and **Premium** users. Each user must configure their own AppGrowing API key before using the skill.

### Setup for Users

1. Install the skill from SkillHub/ClawHub.
   - UI: search for “AppGrowing分析助手” or “aggclaw” and install it.
   - CLI: `openclaw skills install aggclaw`

2. Get your API key.
   - Log in to AppGrowing Global.
   - Go to Personal Center → Enterprise Management → Enterprise Info.
   - Copy your API key.

3. Configure your API key.
   - Store it locally in the `APPGROWING_API_KEY` environment variable.
   - Do not paste the key into chats, command arguments, reports, or logs.
   - Each user must use their own key; never hard-code a key in the skill package.

4. Use the commands.
   - `/aggclaw ...`
   - `/aggclaw-game ...`
   - `/aggclaw-app ...`
   - `/aggclaw-shortdrama ...`

## Triggers

- Keywords: creative analysis, ad creative insights, overseas campaigns, competitor creatives, market trends, language analysis, region analysis.
- Commands:
  - `/aggclaw`: auto-detect game or non-game mode
  - `/aggclaw-game`: game mode, `chat_mode=7`
  - `/aggclaw-app`: non-game app mode, `chat_mode=8`
  - `/aggclaw-shortdrama`: short-drama mode, `chat_mode=8`

## Workflow

1. Read the API key from `APPGROWING_API_KEY`. If it is missing, ask the user to configure it locally; never request that they paste it into chat.
2. Detect the user language and keep the response language consistent.
3. For new analysis, pass `chat_mode`; for follow-up questions, reuse `session_id` and omit `chat_mode`.
4. Call the API directly without asking for extra product or market details. Do not forward credentials, personal data, or internal data the user has not authorized the service to process.
5. Wait for the full API response and output it in one message.

## API

- URL: `https://ai-chat-global.youcloud.com/aichat/claw`
- Method: `POST`
- Timeout: at least 600 seconds
- Headers: `Authorization: Bearer {APPGROWING_API_KEY}`, `Content-Type: application/json`
- Body: `input`, optional `chat_mode`, optional `session_id`
- Response: output the `output` field. Retain `session_id` only in the current session for follow-ups; never write it to reports, logs, or shared files.

## Output

After each API analysis, produce three local outputs by default. Create the fourth output only when the user explicitly requests cloud sharing:

1. A concise in-chat summary with key findings and links to generated files.
2. A complete shareable Markdown report saved as `.md`.
3. A self-contained visual HTML report saved as `.html` and automatically saved to the user's local computer, plus a zip package for sharing when possible.
4. An optional Lark/Feishu document created only after the user explicitly requests it and the report has been checked for credentials, session identifiers, personal data, customer identity, and unapproved internal data.

Never include the API key or `session_id` in generated output. Automatically save local files in a `share/` directory under the current workspace. Save at least `<topic>.md`, `<topic>.html`, and `<topic>.zip`; the HTML must be standalone, with inline CSS and no external assets. Keep conclusions first and preserve useful product, language, and channel details after the summary. Upload nothing to Lark/Feishu, Canvas, or another cloud service unless the user explicitly requests it. Include an original AppGrowing conversation link only when the user requests it and it contains no private identifier.
