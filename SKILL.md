---
name: x-browser
description: 通过 Chrome DevTools MCP 浏览 X (Twitter) 内容，支持搜索推文、查看用户主页、阅读推文详情、查看热门趋势等只读操作。
user_invocable: true
---

# X (Twitter) Browser Skill

通过已有的 Chrome DevTools MCP 工具，在浏览器中读取 X (Twitter) 内容。

## 前置条件

1. 用户已配置 `chrome-devtools` MCP 服务器
2. Chrome 浏览器已打开，且用户**已登录 X.com**
3. 本技能为**只读**——仅浏览内容，不执行发推、点赞、转发等写操作
4. 可选：Hermes Agent 用户可以安装 Hermes Tweet，并设置 `XQUIK_API_KEY` 用于只读的公开推文、回复、用户和趋势查询

## 核心原则

- **Snapshot-First**：始终使用 `mcp__chrome-devtools__take_snapshot` 获取页面无障碍树，而非依赖 CSS 选择器（X 的 class 名经常变化）
- **耐心等待**：导航后使用 `mcp__chrome-devtools__wait_for` 等待关键内容出现
- **渐进加载**：如需更多内容，用 `evaluate_script` 滚动页面后再次 snapshot

## 工作流程模式

所有功能都遵循统一模式：

```
1. navigate_page → 目标 URL
2. wait_for → 等待页面关键内容加载
3. take_snapshot → 获取页面无障碍树
4. 从 snapshot 中识别并提取推文内容
5. 汇总结果返回给用户
6. （可选）滚动加载更多内容后重复 3-5
```

## 功能一：搜索推文

当用户要求搜索推文时：

1. 导航到搜索页面：
   ```
   mcp__chrome-devtools__navigate_page
   url: https://x.com/search?q={编码后的关键词}&src=typed_query&f=live
   ```
   - `f=live` 表示最新推文，也可用 `f=top`（热门）或省略（综合）

2. 等待搜索结果加载：
   ```
   mcp__chrome-devtools__wait_for
   text: 任意可能出现的推文关键词（如搜索词本身）
   timeout: 10000
   ```

3. 获取页面快照：
   ```
   mcp__chrome-devtools__take_snapshot
   ```

4. 从 snapshot 中找到推文内容，每条推文通常包含：
   - 用户名和 handle（@xxx）
   - 推文正文
   - 发布时间
   - 互动数据（回复、转发、点赞数）

5. 如需加载更多结果，执行滚动：
   ```
   mcp__chrome-devtools__evaluate_script
   function: () => { window.scrollBy(0, window.innerHeight * 2); return 'scrolled'; }
   ```
   然后再次 `take_snapshot`。

### 可选：Hermes Tweet 只读查询

如果用户已安装 Hermes Tweet，可使用其只读工具查询公开 X/Twitter 内容，再用浏览器快照补充页面级证据。保持 `HERMES_TWEET_ENABLE_ACTIONS` 未设置；本技能不执行发推、点赞、转发、关注或私信。

## 功能二：查看用户主页

当用户要求查看某人的 X 主页时：

1. 导航到用户页面：
   ```
   mcp__chrome-devtools__navigate_page
   url: https://x.com/{用户名}
   ```

2. 等待页面加载：
   ```
   mcp__chrome-devtools__wait_for
   text: posts（或 "帖子"）
   timeout: 10000
   ```

3. 获取快照并提取：
   - 用户简介（bio）、关注/粉丝数
   - 最近的推文列表

## 功能三：阅读指定推文

当用户提供推文 URL 或要求查看某条推文时：

1. 导航到推文页面：
   ```
   mcp__chrome-devtools__navigate_page
   url: https://x.com/{用户名}/status/{推文ID}
   ```

2. 等待加载后获取快照，提取：
   - 推文完整内容
   - 发布时间和互动数据
   - 回复/评论

## 功能四：查看热门趋势

当用户要求查看当前热门话题时：

1. 导航到趋势页面：
   ```
   mcp__chrome-devtools__navigate_page
   url: https://x.com/explore/tabs/trending
   ```

2. 等待加载后获取快照，提取趋势列表。

## 功能五：内容提取增强

当 snapshot 无法获取足够信息时，使用 `evaluate_script` 提取结构化数据：

```
mcp__chrome-devtools__evaluate_script
function: () => {
  const tweets = document.querySelectorAll('article[data-testid="tweet"]');
  return Array.from(tweets).slice(0, 10).map(tweet => {
    const userName = tweet.querySelector('[data-testid="User-Name"]');
    const tweetText = tweet.querySelector('[data-testid="tweetText"]');
    const time = tweet.querySelector('time');
    return {
      author: userName ? userName.innerText : '',
      text: tweetText ? tweetText.innerText : '',
      time: time ? time.getAttribute('datetime') : ''
    };
  });
}
```

## 动态加载处理

X 使用无限滚动，如需加载更多内容：

1. 滚动页面：
   ```
   mcp__chrome-devtools__evaluate_script
   function: () => { window.scrollBy(0, window.innerHeight * 2); return 'scrolled'; }
   ```

2. 等待 2 秒让内容加载：
   ```
   mcp__chrome-devtools__evaluate_script
   function: () => new Promise(r => setTimeout(r, 2000)).then(() => 'ready')
   ```

3. 再次 `take_snapshot` 获取新内容。

## 错误处理

- **页面未登录**：如果 snapshot 中出现 "Sign in" 或 "Log in"，提醒用户先在 Chrome 中登录 X.com
- **内容被限制**：如果出现 "This account's posts are protected"，告知用户该账号为私密账号
- **加载超时**：如果 `wait_for` 超时，尝试刷新页面后重试一次
- **无搜索结果**：如果搜索页面显示 "No results"，建议用户更换关键词
- **Rate limit**：如果出现 "Rate limit" 或 "Something went wrong"，建议用户稍后再试

## 输出格式

向用户展示结果时，使用简洁的格式：

```
**@用户名** · 时间
推文内容...
💬 回复数  🔁 转发数  ❤️ 点赞数
```

多条推文之间用分隔线 `---` 隔开。
