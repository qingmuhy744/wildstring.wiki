# macOS 安装与更新

[← 手册首页](https://github.com/qingmuhy744/wildstring/wiki/Home) · 前置：[服务端部署](https://github.com/qingmuhy744/wildstring/wiki/Deployment) · [最新正式版](https://github.com/qingmuhy744/wildstring/releases/latest)

野弦 Mac 是连接自托管野弦服务器的原生客户端，最低要求 **macOS 14 Sonoma**。安装客户端不会启动后端服务，也不包含演示曲库；请先部署服务器或向管理员取得连接地址和账号。

## 方式一：Homebrew

已安装 [Homebrew](https://brew.sh/) 后，在终端执行：

```sh
brew tap qingmuhy744/tap
brew install --cask qingmuhy744/tap/wildstring
```

先显式添加个人 Tap `qingmuhy744/tap`，再使用完整名称安装，兼容需要预先添加第三方 Tap 的 Homebrew 版本。它对应的 GitHub 仓库为 [`qingmuhy744/homebrew-tap`](https://github.com/qingmuhy744/homebrew-tap)。安装后从「应用程序」打开 **WildString**。

### 升级

先退出 WildString，再执行：

```sh
brew update
brew upgrade --cask wildstring
```

查看 Tap 当前提供的版本：

```sh
brew info --cask qingmuhy744/tap/wildstring
```

Cask 的版本以 Tap 中的定义为准。若 GitHub 已有新正式版、Homebrew 却提示无需升级，先执行 `brew update` 并对比 [Cask 定义](https://github.com/qingmuhy744/homebrew-tap/blob/main/Casks/wildstring.rb)与 [Release](https://github.com/qingmuhy744/wildstring/releases/latest)。Tap 尚未同步时，可按下方 DMG 方式安装，不需要重置服务器或删除本地资料。

### 安全说明

当前 Cask 在安装后的 `postflight` 中递归移除 `WildString.app` 的 `com.apple.quarantine` 属性，这会绕过 Gatekeeper 的下载隔离检查，**不代表应用已经通过 Developer ID 签名、公证或安全审查**。仅在信任项目及发布来源时使用此 Cask；不接受该取舍时，使用下方 DMG 方式并保留 macOS 的检查。

普通安装者不需要 GitHub token、PAT 或 `HOMEBREW_TAP_TOKEN`。

## 方式二：下载 DMG

1. 打开 [最新正式版 Release](https://github.com/qingmuhy744/wildstring/releases/latest)，下载 **`WildString-macOS.dmg`**。APK 是 Android 客户端，Web ZIP 不是 Mac 应用。
2. 可同时下载 `SHA256SUMS`，在下载目录运行以下命令，将结果与该文件中 DMG 的条目比较：

   ```sh
   shasum -a 256 WildString-macOS.dmg
   ```

3. 打开 DMG，将 **WildString.app** 拖入「应用程序」，然后弹出磁盘映像。
4. 从「应用程序」启动。签名与公证状态以该次 Release 说明为准；如 macOS 拦截未公证应用，先确认下载来源与校验和，再按系统提供的「隐私与安全性」提示决定是否允许打开。不要关闭全局 Gatekeeper。

手动更新时，退出应用，再用新 DMG 替换「应用程序」中的旧应用。升级前保留服务器数据备份；不要把删除应用数据当作升级步骤。

## 第一次连接

1. 使用已部署的服务器地址，以及管理员提供的账号和密码登录；不是 GitHub 账号或 token。
2. 优先使用系统信任的 HTTPS。服务器运行在另一台电脑时，Mac 上的 `127.0.0.1` 指向 Mac 自己，不能指向那台服务器。
3. 仅在受信任的局域网使用 HTTP，并按客户端提示确认未加密连接的风险。不要关闭 TLS 证书验证。
4. 登录后浏览曲库或电台。客户端安装不会自动导入本地音乐；曲库导入与存储由[服务器管理](https://github.com/qingmuhy744/wildstring/wiki/Library-Management)完成。

服务器与客户端应配套升级。0.8.12 及更早客户端不能正确对接 0.8.13 及更新服务器。

## 发布维护者：Tap 自动同步

普通用户可以跳过本节。稳定版发布时，WildString 的 Release 工作流使用 `HOMEBREW_TAP_TOKEN` 更新另一个仓库的 Cask：

1. 在 GitHub 创建 Fine-grained PAT，Repository access 选择 **Only select repositories → `qingmuhy744/homebrew-tap`**。
2. 新版权限界面点 **Add permissions**，添加 **Contents** 并设置为 **Read and write**；不增加 Account 权限，Metadata 保持默认只读。设置有效期并在到期前轮换。
3. 在 **`qingmuhy744/wildstring` → Settings → Secrets and variables → Actions → New repository secret** 保存，名称为 **`HOMEBREW_TAP_TOKEN`**，值为该 PAT。注意：token 授权的是 Tap 仓库，secret 存放在运行发布流程的 WildString 仓库。
4. 确保 Tap 默认分支允许该身份推送；在 Release 工作流的 **Update Homebrew Tap cask** 步骤核对结果，不要在日志、Issue 或聊天中粘贴 token。

预发布版本不会更新 Tap；没有配置 secret 时该步骤会跳过。完整流程见[发布文档](https://github.com/qingmuhy744/wildstring/blob/main/docs/releasing.md)。
