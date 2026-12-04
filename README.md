# Classic for WebSpeak

Classic is a community visual homage to the classic TeamSpeak 3 light desktop client, covering both the connection page and the voice workspace. Layout, CSS and all five translations ship inside a portable `.wskin` archive. It contains no executable JavaScript and is not affiliated with TeamSpeak.

Classic 是一套向经典 TeamSpeak 3 浅色桌面客户端致敬的社区皮肤，覆盖首页连接窗口和语音工作区。页面、样式和五种语言文案均打在 `.wskin` 包内；不含可执行 JavaScript，与 TeamSpeak 官方无关联。

## 安装 / Install

在支持皮肤商店的 WebSpeak 管理控制台打开 **皮肤 → 皮肤商店 → Classic → 安装**，然后在“实例皮肤”中启用或设为默认。访客仍需批准页面替换及所需能力权限。

In a WebSpeak instance with the skin store, open **Skins → Skin store → Classic → Install**. Enable it or set the instance default under Instance skins. Visitors still approve surface replacement and requested capabilities.

You can also download `classic.wskin` from this repository's `v4.1.16` tag and import it at `/admin/skins`. Requires WebSpeak 0.3.3 with the current public skin API.

也可从本仓库的 `v4.1.16` 标签下载 `classic.wskin`，在 `/admin/skins` 导入。最低应用版本：WebSpeak 0.3.3。

## v4.1.16

- Built on the live Classic 4.1.15, keeping both official home widgets: the visitor count and the "Sign in with myts" entry (`home.identity-provider`). Adds the member right-click menu from the other 4.1.15 build, restyled as a classic TS3 popup: nickname header, per-member volume slider, action rows, move-to-channel submenu, phone bottom sheet and member-row hover.
- CSS only for the member menu: no new layout widgets, permissions or actions; the host recovery entry stays visible.

- 以现网 Classic 4.1.15 为底，保留两个官方首页控件：访客统计，以及「Sign in with myts」登录入口（`home.identity-provider`）。并入另一版 4.1.15 中按经典 TS3 弹窗重绘的成员右键菜单：昵称标题、成员音量滑杆、操作行、“移动到频道”子菜单、手机底部抽屉和成员行 hover 高亮。
- 成员菜单仅为 CSS 样式：未新增布局控件、权限或动作；宿主恢复入口保持可见。

## v4.1.15

- Right-clicking a member in the channel tree opens WebSpeak's member action card, restyled as a classic TS3 popup: nickname header, per-member volume slider, private message, poke, whisper target, copy nickname and the move-to-channel submenu.
- Phone layout keeps the host's bottom sheet, with classic square corners, finger-sized rows and a scrollable channel list.

- 右键频道树成员弹出 WebSpeak 成员操作卡片，并按经典 TS3 弹窗重绘：昵称标题、成员音量滑杆、私聊、Poke、悄悄话目标、复制昵称以及“移动到频道”子菜单。
- 手机端保留宿主底部抽屉形态，改为直角、手指尺寸行高与可滚动的频道列表。

## v4.1.14

- Classic window chrome, compact toolbar, full-height channel tree, server information pane and server log with chat.
- Speaking members highlight the icon in front of the name; muted members keep the muted icon.
- Reconnect card, server announcement, mobile audio settings, noise suppression and accompaniment controls.
- A faint WebSpeak wordmark in the server information pane.

当前发行包的源码位于 `skin/`。Sources for the current release are in `skin/`.

## 构建与发布 / Build and publish

The five files in `skin/` are packed at the zip root as `classic.wskin`. `skin.json` on the default branch advertises the current version, tag and SHA-256 to the store. Increment the manifest version, commit all release files, then create the matching `v<version>` tag. Never move a published tag.

索引 / Index: [Huddle-Up-Forge/webspeak-skins](https://github.com/Huddle-Up-Forge/webspeak-skins)

规范 / Contract: [WebSpeak skin development guide](https://github.com/EchoSixHIYA/WebSpeak-client-for-TeamSpeak/blob/master/docs/SKIN_DEVELOPMENT.md)

License: CC-BY-4.0. See [LICENSE](LICENSE).
