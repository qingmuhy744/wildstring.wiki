# Android 使用指南：连接自己的野弦服务

[← 手册首页](https://github.com/qingmuhy744/wildstring/wiki/Home) · 前置：[部署与 HTTPS](https://github.com/qingmuhy744/wildstring/wiki/Deployment) · 相关：[Web 使用](https://github.com/qingmuhy744/wildstring/wiki/Web-Guide)

## 1. 下载正式安装包

在[最新正式版 Release](https://github.com/qingmuhy744/wildstring/releases/latest) 下载名称以 **`wildstring-`** 开头、以 **`-release.apk`** 结尾的正式安装包，按 Android 系统提示允许该来源安装。服务器与客户端应配套升级；0.8.12 及更早客户端不能正确对接 0.8.13 及更新服务器。

| 项目 | 正式安装包 |
| --- | --- |
| 显示名称 | 野弦 |
| 正式包名 | `com.wildstring.app` |
| 最低系统 | Android 8.0 / API 26 |
| 版本 | 以所选 Release 的发布说明为准 |
| 发布附件 | 正式 APK、R8 mapping、`SHA256SUMS`、公开签名指纹、Web ZIP、Mac DMG 与插件 ZIP |

APK 使用固定发布签名。若需校验下载完整性，将 APK 和 `SHA256SUMS` 放在同一目录；Linux 可用 `sha256sum wildstring-*-release.apk`，macOS 可用 `shasum -a 256 wildstring-*-release.apk`，与校验和文件中的对应条目比较。

正式 APK 不包含演示曲库。Release 的 Web ZIP 是网页静态文件，需要后端配合运行，不能当作 Android 安装包使用。

## 2. 准备手机可达的服务地址

优先使用你实际配置且系统信任的 HTTPS 服务地址。只在受信任的局域网使用 HTTP，并按客户端提示显式确认未加密连接风险。

- 服务器默认只绑定回环地址；先配置[反向代理与网络入口](https://github.com/qingmuhy744/wildstring/wiki/Deployment#网络电脑可用手机为什么还连不上)。
- 手机里的 `127.0.0.1` 指手机自己，无法指向另一台电脑。
- 不支持跳过 TLS 校验；自签名或证书链不受系统信任时，应先修复证书配置。
- HTTP 的风险确认不等于跳过 HTTPS 证书校验；证书不受信任时仍需修复证书配置。

可以先用手机浏览器打开同一 HTTPS 地址，确认页面、登录、封面和歌曲都可用，再在原生客户端连接。

## 3. 连接与听歌

1. 打开野弦，输入服务地址，使用服务端管理员账号 `admin` 和对应密码登录。
2. 浏览歌曲、专辑、艺人，或输入关键词搜索。
3. 点歌曲开始原音串流；使用底部播放器控制播放、暂停与切歌。
4. 打开播放页查看封面与本地歌词。手机提供全屏歌词，平板提供播放与歌词双栏；窄分屏自动调整布局。
5. 按需要收藏、浏览 / 创建歌单、把歌曲加入歌单，调整队列、循环或随机模式。

当前有后台媒体服务和系统播放控制。首次建议实际锁屏并使用通知 / 系统控制检查自己的设备；厂商省电策略、后台限制和具体编码仍需真机验证。

## 4. 本机会保存什么

连接会话由 Android Keystore 管理的密钥加密保存，密码本身不落盘。队列仅保存曲目 ID、顺序与播放位置等；进程重建后恢复到暂停状态，元数据需在线核对。

音频保存与缓存受账号、服务器及个人下载设置约束；断网、账号退出或认证失效可能影响受保护资源的访问。服务端收藏、歌单与曲库不随卸载 APK 删除；手机连接、队列等本地状态可能丢失。当前功能范围以[产品文档](https://github.com/qingmuhy744/wildstring/blob/main/docs/product/scope.md)为准，不以早期版本的离线或 AI 限制推断现有能力。

## 5. 版本更新

从 Releases 下载新正式 APK，使用相同包名、签名与递增 versionCode 可覆盖升级。当前 Dev 包名为 `com.wildstring.app.dev`，与正式版独立安装；早期 `dev.wildstring.app.debug` 测试包也不能当作正式包升级。首次安装正式版需重新连接服务端。

Actions 的 **Android APK → wildstring-android-debug** 供开发验证，其临时签名可能变化，日常安装优先使用 Releases 的正式包。

本章按客户端源码、发布附件和发布流水线核对；本次新增截图来自 Web，不将 Web 手机布局称作原生 Android 实拍。原生模拟器测试与真机边界见[验证记录](https://github.com/qingmuhy744/wildstring/wiki/FAQ#本手册的验证记录)。

参考：[Android README](https://github.com/qingmuhy744/wildstring/blob/main/frontend/android/README.md) · [发布与签名说明](https://github.com/qingmuhy744/wildstring/blob/main/docs/releasing.md)
