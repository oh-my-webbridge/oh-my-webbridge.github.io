# oh-my-webbridge (https://oh-my-webbridge.github.io/zh-cn/)

本机 daemon 加上浏览器扩展程序，让 Agent 或脚本在你平常使用的 Chrome 或 Firefox 里工作。

> **技术预览**
>
> 更新前请先阅读发布说明。**后续版本将包含不兼容的变更。**

[安装 Chrome 扩展程序](https://chromewebstore.google.com/detail/gfhmonnkmdapbocacedanaplhgkofebi) (Chrome 156+)
[安装 Firefox 扩展程序](https://addons.mozilla.org/firefox/addon/oh-my-webbridge/) (Firefox 153+)


[安装 daemon 并配对浏览器](https://oh-my-webbridge.github.io/md/zh-cn/getting-started/content.md#install-the-daemon)。标签页沿用目前的登录状态、Cookie 和扩展程序。daemon 只监听 `127.0.0.1:17373`。

[![Agent 在借用的标签页中玩 The Password Game：指针与焦点框标出密码字段，密码逐字出现，规则一条接一条变成绿色。](https://oh-my-webbridge.github.io/media/activity-form.zh-cn.png)](https://oh-my-webbridge.github.io/media/activity-form.zh-cn.mp4)

## Agent 能做什么 [#what-an-agent-can-do]

- 在背景打开标签页，每个会话使用一个标签页分组。分组标题取自 `group_title` 或会话名称。标签页分组只在画面上区隔不同任务；所有标签页共用同一个个人资料及其 cookie。
- 以文字读取页面（`read_page`），或取得带有 `@e` 引用的无障碍快照（`snapshot`），供后续动作指定目标。
- 点击、输入与填写表单字段。Chrome 通过 DevTools 协议发送这些输入，因此页面收到的是受信任事件；Firefox 以不受信任事件发送点击与按键，页面可能忽略这些事件。
- 在两种浏览器中截图，并可在 Chrome 中把页面存成 PDF。
- 在两种浏览器中读取网络请求，并可在 Chrome 中读取控制台消息。
- 没有现成动作能完成任务时，可在 Chrome 中发送原始 CDP 命令。

## 接下来看哪里 [#where-to-go-next]

- [快速开始](https://oh-my-webbridge.github.io/md/zh-cn/getting-started/content.md)：安装 daemon 与扩展程序，配对浏览器，并运行第一批命令。
- [会话与标签页](https://oh-my-webbridge.github.io/md/zh-cn/sessions/content.md)：每项任务一个会话，各有自己的标签页与标签页分组。
- [Agent 活动](https://oh-my-webbridge.github.io/md/zh-cn/activity/content.md)：光晕、焦点框与工具栏图标，用来标示 Agent 正在控制的标签页。
- [动作](https://oh-my-webbridge.github.io/md/zh-cn/reference/actions/content.md)：所有动作、其参数，以及会返回的错误。
