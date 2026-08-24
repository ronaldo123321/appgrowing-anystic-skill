# AppGrowing Analysis Assistant (`aggclaw`)

一个连接 AppGrowing Global Explore API 的开源 Agent Skill，用于分析海外广告素材、创意趋势、投放赛道及语言、地区、品类机会。

## 安全说明

- 仓库不包含 API Key、访问令牌、客户数据、员工信息或本机绝对路径。
- API Key 只从本地环境变量 `APPGROWING_API_KEY` 读取，请勿粘贴到聊天、命令参数、Issue 或报告中。
- 分析请求会发送到 `https://ai-chat-global.youcloud.com/aichat/claw`。仅提交获准由该服务处理的数据。
- `share/`、`.env`、日志和常见凭据文件默认不会被 Git 跟踪。

## 安装

将仓库放入 Agent 的 Skills 目录，确保 `SKILL.md` 可被发现。不同运行时的 Skill 安装方式可能不同，请按对应运行时文档操作。

配置凭据：

```bash
export APPGROWING_API_KEY="your_api_key"
```

运行示例：

```text
/aggclaw 分析某个海外广告赛道和素材趋势
/aggclaw-game 分析 SLG 手游在美国市场的素材趋势
/aggclaw-app 分析翻译工具 App 的广告素材打法
/aggclaw-shortdrama 分析海外短剧素材趋势
```

## 内容

- `SKILL.md`：Skill 的完整工作流与安全约束。
- `references/example.md`：不含真实业务数据的合成输出示例。
- `SECURITY.md`：漏洞和凭据泄露处理方式。

## 开源与服务关系

本仓库只包含客户端 Skill 指令，不包含 AppGrowing 数据、API 凭据或服务端代码。使用 API 时仍须遵守 AppGrowing Global 的账户权限、服务条款和数据使用规则。

## License

[MIT](LICENSE)
