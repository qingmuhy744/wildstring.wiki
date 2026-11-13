# 野弦 WildString 使用手册

**自己的曲库，自己的音乐空间。** 野弦是一款 AI native 的自托管音乐播放器，提供 Python 服务端、React Web 和全平台客户端（Kotlin/Compose Android、SwiftUI macOS 与 iOS）。

> 音乐不设限，自由有回响。

安装说明更新于 **2026-11-13**，正式版本以 [GitHub Releases](https://github.com/qingmuhy744/wildstring/releases/latest) 为准。本次补齐 macOS Homebrew／DMG 安装与更新；其他功能章节包含历史版本记录，当前能力以[产品范围](https://github.com/qingmuhy744/wildstring/blob/main/docs/product/scope.md)和对应版本发布说明为准。

![野弦 Web 曲库：左侧切换视图，中间浏览歌曲，底部控制播放](https://raw.githubusercontent.com/wiki/qingmuhy744/wildstring/images/02-library.jpg)

*实拍界面。本文的歌曲、封面和歌词均来自独立合成测试曲库；安装后的正式服务没有内置这些演示曲目。*

## 从这里开始

| 你想做什么 | 阅读章节 | 能学到什么 |
| --- | --- | --- |
| 先理解野弦如何保存音乐 | [概念与数据](https://github.com/qingmuhy744/wildstring/wiki/Concepts) | 导入源、托管曲库、元数据、歌单、多曲库与队列 |
| 在电脑、NAS 或家用服务器运行 | [部署指南](https://github.com/qingmuhy744/wildstring/wiki/Deployment) | Docker 镜像、源码运行、管理员、HTTPS、持久化 |
| 第一次听歌 | [Web 使用指南](https://github.com/qingmuhy744/wildstring/wiki/Web-Guide) | 登录、搜索、播放、歌词、收藏、歌单、收听记录与播客 |
| 增加和整理音乐 | [曲库管理](https://github.com/qingmuhy744/wildstring/wiki/Library-Management) | 手动导入、自动发现、待整理、任务、单曲/专辑封面编辑 |
| 用 Android 手机听歌 | [Android 使用指南](https://github.com/qingmuhy744/wildstring/wiki/Android-Guide) | 下载 APK、连接 HTTPS 服务、后台播放、桌面小组件与更新 |
| 在 Mac 安装或升级客户端 | [macOS 安装与更新](https://github.com/qingmuhy744/wildstring/wiki/Mac-Guide) | Homebrew、DMG、首次连接、Gatekeeper 安全边界 |
| 配置模型并开启 AI 体验 | [AI 与当前能力](https://github.com/qingmuhy744/wildstring/wiki/AI-and-Roadmap) | API 地址、模型选择、自然语言找歌、生成歌单草案与助手 |
| 访问失败、导入失败或歌曲播不了 | [常见问题与验证](https://github.com/qingmuhy744/wildstring/wiki/FAQ) | 按症状排查、备份范围、诊断编号与当前验证证据 |

## 第一次部署的顺序

1. 准备现有音乐目录，作为**只读导入源**。
2. 按[部署指南](https://github.com/qingmuhy744/wildstring/wiki/Deployment)选择已发布版本启动容器并设置 `admin` 密码。
3. 在浏览器打开 `http://127.0.0.1:18780`，登录后进入 **管理中心 → 概览 → 导入音乐**。
4. 到 **任务记录**查看结果；缺信息的曲目到 **导入与整理**补充。
5. 返回音乐，播放一首歌，点底栏封面查看歌词；再尝试收藏和创建歌单。
6. 需要手机或桌面访问时配置可信 HTTPS 入口，再安装对应客户端。

## 当前版本能做什么

| 已实现 | 特性说明 |
| --- | --- |
| 只读源导入、独立托管副本与扫描 | 单实例多用户，支持多独立音乐库与按用户权限隔离 |
| 歌曲 / 专辑 / 艺人、关键词与自然语言搜索 | 支持 FLAC、WAV、APE、ALAC、MP3、AAC、OGG、Opus 原音串流与动态转码 |
| 本地与在线封面、逐字时间轴滚动歌词、双语对照 | 支持 LRC/内嵌歌词、双语译文与注音、拟物黑胶全屏模式 |
| 收藏、普通 / 规则歌单、每日推荐临时歌单 | 支持跨设备播放进度接续与多端同步记忆 |
| 播客与网络电台订阅、Apple Podcasts 多区搜索 | 支持单集后台下载、OPML 批量导入导出与零引用垃圾回收 |
| AI 原生体验：自然语言曲库搜索、智能歌单草案与音乐助手 | 支持多模型连接配置、对话轮数设置与 MCP 工具扩展 |
| 专辑与单曲元数据覆盖、自定义封面上传与写回 | 支持在 Web 端直接上传、替换与移除专辑封面 |
| 全平台客户端覆盖 | React Web 端、Kotlin/Compose Android 原生端、SwiftUI macOS 原生端、SwiftUI iOS 端 |

[下载最新正式版](https://github.com/qingmuhy744/wildstring/releases/latest) · [项目源码](https://github.com/qingmuhy744/wildstring) · [产品范围](https://github.com/qingmuhy744/wildstring/blob/main/docs/product/scope.md) · [GPLv3 许可证](https://github.com/qingmuhy744/wildstring/blob/main/LICENSE)
