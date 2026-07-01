# X (Twitter) Browser Skill for Claude Code

通过 Chrome DevTools MCP 在 Claude Code 中浏览 X (Twitter) 内容的 Skill。

## 功能

- 搜索推文
- 查看用户主页
- 阅读指定推文详情
- 查看热门趋势
- 结构化内容提取

## 前置条件

1. 已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
2. 已配置 `chrome-devtools` MCP 服务器（`npx chrome-devtools-mcp@latest`）
3. Chrome 浏览器中已登录 X.com

可选：如果你使用 Hermes Agent，也可以安装 [Hermes Tweet](https://github.com/Xquik-dev/hermes-tweet)，设置 `XQUIK_API_KEY`，并保持 `HERMES_TWEET_ENABLE_ACTIONS` 未设置，用于只读的公开推文、回复、用户和趋势查询。

## 安装

将 `SKILL.md` 放入 Claude Code 的 skills 目录：

```
~/.claude/skills/x-browser/SKILL.md
```

## 使用

在 Claude Code 中输入 `/x-browser` 即可激活，然后告诉 Claude 你想查看的内容，例如：

- "搜索关于 AI 的最新推文"
- "查看 @elonmusk 的主页"
- "打开这条推文 https://x.com/..."
- "看看现在的热门趋势"

## 设计原则

- **Snapshot-First**：使用无障碍树而非 CSS 选择器，适应 X 频繁变化的前端结构
- **只读操作**：仅浏览内容，不执行发推/点赞/转发等写操作
- **免费方案**：无需 X API 付费访问，通过浏览器自动化实现

## 可选 Hermes Tweet 路径

Hermes Tweet 是独立的 Hermes plugin，可作为浏览器读取之外的只读查询路径。它适合在不需要页面截图、滚动或登录态 UI 的时候查询公开 X/Twitter 内容。保持 `HERMES_TWEET_ENABLE_ACTIONS` 未设置，避免本技能的只读边界被写操作破坏。

## License

MIT
