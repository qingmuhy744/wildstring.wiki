# 野弦 WildString 使用手册

**自己的曲库，自己的音乐空间。** 野弦是一款 AI native 的自托管音乐播放器，提供 Python 服务端、React Web 和 Kotlin/Compose/Media3 Android 客户端。

> 音乐不设限，自由有回响。

本手册面向 **v0.1.0**，更新于 **2026-10-15**。先跑通本地曲库，再按需要接入手机与模型。**当前 AI 只提供连接配置与测试，自然语言找歌、AI 歌单和整理 Agent 尚未交付。**

![野弦 Web 曲库：左侧切换视图，中间浏览歌曲，底部控制播放](https://raw.githubusercontent.com/wiki/qingmuhy744/wildstring/images/02-library.jpg)

*实拍界面。本文的歌曲、封面和歌词均来自独立合成测试曲库；安装后的正式服务没有内置这些演示曲目。*

## 从这里开始

| 你想做什么 | 阅读章节 | 能学到什么 |
| --- | --- | --- |
| 先理解野弦如何保存音乐 | [概念与数据](https://github.com/qingmuhy744/wildstring/wiki/Concepts) | 导入源、托管曲库、元数据、歌单和队列 |
| 在电脑、NAS 或家用服务器运行 | [部署指南](https://github.com/qingmuhy744/wildstring/wiki/Deployment) | Docker 镜像、源码运行、管理员、HTTPS、持久化 |
| 第一次听歌 | [Web 使用指南](https://github.com/qingmuhy744/wildstring/wiki/Web-Guide) | 登录、搜索、播放、歌词、收藏、歌单、收听记录 |
| 增加和整理音乐 | [曲库管理](https://github.com/qingmuhy744/wildstring/wiki/Library-Management) | 手动导入、自动发现、待整理、任务、单曲编辑 |
| 用 Android 手机听歌 | [Android 使用指南](https://github.com/qingmuhy744/wildstring/wiki/Android-Guide) | 下载 APK、连接 HTTPS 服务、后台播放与更新 |
| 配置模型并了解 AI 边界 | [AI 与当前能力](https://github.com/qingmuhy744/wildstring/wiki/AI-and-Roadmap) | API 地址、模型、密钥、连接测试、已实现与规划 |
| 访问失败、导入失败或歌曲播不了 | [常见问题与验证](https://github.com/qingmuhy744/wildstring/wiki/FAQ) | 按症状排查、备份范围、当前验证证据 |

## 第一次部署的顺序

1. 准备现有音乐目录，作为**只读导入源**。
2. 按[部署指南](https://github.com/qingmuhy744/wildstring/wiki/Deployment)启动 v0.1.0 容器并设置 `admin` 密码。
3. 在浏览器打开 `http://127.0.0.1:18780`，登录后进入 **管理 → 概览 → 导入音乐**。
4. 到 **任务记录**查看结果；缺信息的曲目到 **导入与整理**补充。
5. 返回音乐，播放一首歌，点底栏封面查看歌词；再尝试收藏和创建歌单。
6. 需要手机访问时配置可信 HTTPS 入口，再安装 Android 客户端。

## 当前版本能做什么

| 已实现 | 当前边界 |
| --- | --- |
| 只读源导入、独立托管副本与扫描 | 单实例、单管理员、单导入源 |
| 歌曲 / 专辑 / 艺人、关键词搜索与原音串流 | 实际可播放编码取决于浏览器或设备；没有播放时自动转码 |
| 本地封面、LRC / 内嵌歌词、全屏播放 | 没有在线歌词聚合、逐字高亮 |
| 收藏、普通 / 规则歌单、收听记录 | Web 队列只保存在当前页面；没有跨设备播放同步 |
| 管理任务、单曲数据库覆盖编辑、待整理 | 没有批量编辑、已有音频标签写回和目录重整 |
| 有范围限制的 WAV / 单镜像 CUE → FLAC 导入转换 | 没有复杂多镜像 CUE、DSD 或全格式播放转码 |
| Android 原生后台播放、手机歌词和平板布局 | 没有离线下载、Android Auto 和完整歌单编辑 / 排序 |
| 模型连接配置与测试 | 找歌、AI 歌单、Agent、MCP 尚未实现 |

“已实现”描述产品行为；发布流水线与本次操作分别验证了哪些内容，见[验证记录](https://github.com/qingmuhy744/wildstring/wiki/FAQ#本手册的验证记录)。

[下载 v0.1.0](https://github.com/qingmuhy744/wildstring/releases/tag/v0.1.0) · [项目源码](https://github.com/qingmuhy744/wildstring) · [产品范围](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/docs/product/scope.md) · [GPLv3 许可证](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/LICENSE)
