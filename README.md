# Classic for WebSpeak

Classic is a community visual homage to the classic TeamSpeak 3 light desktop client, covering both the connection page and the voice workspace. Layout, CSS and all five translations ship inside a portable `.wskin` archive. It contains no executable JavaScript and is not affiliated with TeamSpeak.

Classic 是一套向经典 TeamSpeak 3 浅色桌面客户端致敬的社区皮肤，覆盖首页连接窗口和语音工作区。页面、样式和五种语言文案均打在 `.wskin` 包内；不含可执行 JavaScript，与 TeamSpeak 官方无关联。

## 安装 / Install

在支持皮肤商店的 WebSpeak 管理控制台打开 **皮肤 → 皮肤商店 → Classic → 安装**，然后在“实例皮肤”中启用或设为默认。访客仍需批准页面替换及所需能力权限。

In a WebSpeak instance with the skin store, open **Skins → Skin store → Classic → Install**. Enable it or set the instance default under Instance skins. Visitors still approve surface replacement and requested capabilities.

You can also download `classic.wskin` from this repository's `v4.1.11` tag and import it at `/admin/skins`. Requires WebSpeak 0.3.0 with the current public skin API.

也可从本仓库的 `v4.1.11` 标签下载 `classic.wskin`，在 `/admin/skins` 导入。最低应用版本：WebSpeak 0.3.0。

## v4.1.11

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
