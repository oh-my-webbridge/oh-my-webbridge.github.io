# oh-my-webbridge (https://oh-my-webbridge.github.io/en/)

A local daemon and browser extensions that let an agent or script work in the Chrome or Firefox you already use.

> **Developer preview**
>
> Check the release notes before upgrading. **Future versions will include breaking changes.**

[Add to Chrome](https://chromewebstore.google.com/detail/gfhmonnkmdapbocacedanaplhgkofebi) (Chrome 156+)
[Add to Firefox](https://addons.mozilla.org/firefox/addon/oh-my-webbridge/) (Firefox 153+)


[Install the daemon and pair your browser](https://oh-my-webbridge.github.io/md/en/getting-started/content.md#install-the-daemon). Tabs share your current profile’s logins, cookies and extensions. The daemon listens only on `127.0.0.1:17373`.

[![An agent plays The Password Game in a borrowed tab: its pointer and a focus frame mark the password field, the password appears one character at a time, and the rules turn green one after another.](https://oh-my-webbridge.github.io/media/activity-form.png)](https://oh-my-webbridge.github.io/media/activity-form.mp4)

## What an agent can do [#what-an-agent-can-do]

- Open tabs in the background, in one tab group per session. The group title comes from `group_title` or the session name. Tab groups only separate tasks on screen; every tab shares the profile and its cookies.
- Read a page as text (`read_page`) or as an accessibility snapshot with `@e` references that later actions target (`snapshot`).
- Click, type and fill form fields. Chrome sends this input through the DevTools protocol, so pages receive trusted events; Firefox sends clicks and key presses as untrusted events that a page may ignore.
- Take screenshots in either browser, and save a page as PDF in Chrome.
- Read network requests in either browser, and console messages in Chrome.
- Send raw CDP commands in Chrome when no action covers the task.

## Where to go next [#where-to-go-next]

- [Getting started](https://oh-my-webbridge.github.io/md/en/getting-started/content.md): install the daemon and the extension, pair a browser and run the first commands.
- [Sessions and tabs](https://oh-my-webbridge.github.io/md/en/sessions/content.md): one session per task, with its own tabs and tab group.
- [Agent activity](https://oh-my-webbridge.github.io/md/en/activity/content.md): the glow, focus frame and toolbar icon that mark a tab an agent controls.
- [Actions](https://oh-my-webbridge.github.io/md/en/reference/actions/content.md): every action, its arguments and the errors it returns.
