# 本地修复版 · SillyTavern-Auto-Rewrite-Studio

针对「同楼重写时请求以 assistant 结尾，Gemini 系后端返回
`HTTP 400 Requests ending with a model turn are not supported.`」的修复。

## 改了什么

### 1. `inplace-rewrite.js` · 修根因（插入深度）

重写时插件把「上一版正文」作为 assistant、「修改意见」作为 user 注入对话。
原来两者共用一个深度：

```js
const depth = type === 'swipe' ? 0 : tail.length;   // 旧
```

只要 ST 这次没走 swipe（原文没被摘掉、仍是最后一条），`tail.length` 就会 >= 1，
意见被插到原文**前面**，请求因此以 assistant 结尾。

修复：检测到「原文就是最后一条聊天消息」时，把意见深度钉死为 `0`（最末尾），
并且不再重复注入一遍原文（它本来就在末尾）。

### 2. `index.js` · 兜底（发包前强制 user 收尾）

在 `CHAT_COMPLETION_PROMPT_READY` 事件里（发包数组的最终形态）检查最后一条：

- 如果是 `assistant` / `model` → 追加一条 `user` 收尾指令；
- 重写阶段：无条件兜底（不受 MVU 解析中、注入开关影响）；
- 非重写阶段：仅当连接来源是 `custom / openai / makersuite / vertexai / google / openrouter 等`
  才兜底，避免影响用 Claude 预填的正常用法。

想只保留「重写阶段」兜底，把 `index.js` 里的
`const FORCE_USER_TAIL_GLOBAL = true;` 改成 `false`。

## 安装

1. 解压得到 `SillyTavern-Auto-Rewrite-Studio-fixed` 文件夹；
2. 备份你现有的
   `SillyTavern/public/scripts/extensions/third-party/SillyTavern-Auto-Rewrite-Studio`；
3. 用本文件夹**替换**它（名字要改回 `SillyTavern-Auto-Rewrite-Studio`，插件目录名必须和原来一致）；
4. 浏览器强制刷新（手机端清一次页面缓存 / 关掉标签页重开）。

## 怎么确认生效

- 重写时浏览器控制台（F12）应出现：
  `[Auto Rewrite] FIX: 末尾为 assistant，已补一条 user 收尾（scope=rewrite）`
- 「最近请求记录」里最后一条应该是 `USER`（这条兜底在浏览器发出之后才加，
  所以面板里不一定看得到；以控制台日志为准）。
- 上游不再返回 `ending with a model turn`。

## 已知边界

- 如果代理服务本身对 `messages` 做了二次改写（把 user 又合并回 model），本修复无效，
  需要代理侧修改。
- 如果 400 的报文已经不是 `ending with a model turn`，那是另一类问题（参数/额度/内容策略），
  与本修复无关。
