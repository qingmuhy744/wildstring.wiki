# 常见问题与验证记录

[← 手册首页](https://github.com/qingmuhy744/wildstring/wiki/Home) · [部署](https://github.com/qingmuhy744/wildstring/wiki/Deployment) · [导入与整理](https://github.com/qingmuhy744/wildstring/wiki/Library-Management) · [Android](https://github.com/qingmuhy744/wildstring/wiki/Android-Guide)

## 页面打不开或手机连不上

先在服务器执行：

```sh
make docker-status
make docker-smoke
make docker-logs
```

本机默认访问 `http://127.0.0.1:18780`，端口以 `.env` 为准。检查端口占用、容器健康和挂载目录。默认仅回环映射；另一台设备需要可达的网络入口。Android 正式版要求系统信任的 HTTPS，不能用手机的回环地址指向服务器。

如果通过反向代理可打开页面，却不能登录或播放，检查是否转发 `/api/`、Cookie 和 Range；HTTPS 使用 `WILDSTRING_COOKIE_SECURE=true`，纯 HTTP 开发时不要开启。修改部署环境后需重建容器配置。

## 无法登录，或显示尚未设置管理员

在交互终端执行 `make docker-admin`；本地开发则是 `make admin`。账号是 `admin`，密码 12–128 字符。启动时的 `WILDSTRING_ADMIN_PASSWORD` 仅初始化首次密码，不会覆盖已有管理员；重置命令会撤销现有会话。

本地开发数据和 Docker 数据卷互相独立，在一侧改密码不会改变另一侧。

## 导入后曲库仍为空

确认执行的是 **导入音乐**，而不只是“扫描曲库”或页面“刷新”。扫描只检查已经存在的托管副本。

在 **管理 → 任务记录**展开导入详情，检查源目录是否可读、格式是否支持、有没有错误或冲突；再到 **导入与整理**补充缺失信息。Docker 使用宿主机 `.env` 的源路径，容器内显示为 `/music`，并要求 UID `10001` 可读。

## 任务“部分失败”，成功文件还在吗

已成功复制和入库的项保留。损坏、权限、空间、解析或冲突问题逐项反馈；“待整理”也不等于已经发布到曲库。查看具体文件和原因后再处理，不要仅凭 HTTP 成功或扫描完成判断全部导入成功。

重复执行会复用已有映射，不会覆盖人工修改。源内容已改变、库内副本缺失或同名异内容时应先核对冲突原因。

## 我在导入源修改了歌词 / 封面，为什么没更新

播放读取托管副本。重复导入不会覆盖托管侧车或音频；源里的变化不会直接替换正在使用的副本。

当前没有网页封面 / 歌词编辑器。如需手动维护托管副本，先备份并确认正在操作的是托管目录；替换匹配的托管侧车后刷新相关资源。音频标签改变后扫描托管库。不要为了刷新副本而改动或删除源收藏。

封面优先内嵌正面图，其后同名图片与目录 `cover/folder/front`；歌词优先同名 LRC。无有效资源会显示空态，不自动从网络下载。

## 为什么歌曲能入库，却不能播放

可扫描与可解码分别成立。服务提供原文件串流，实际编码受浏览器或 Android 设备支持限制；M4A 等扩展名也不代表所有内部编码都能播放。先核对文件是否能在目标设备解码，再检查认证、媒体请求、Range 与网络错误。

WAV / CUE → FLAC 属于有范围限制的导入转换，不等于播放时自动转码，也不承诺全格式或无缝播放。

## 修改歌名后文件名没变，或者重扫后仍显示人工值

这是当前设计：单曲编辑保存数据库覆盖，不写音频标签、不重新归档目录。需要回到文件值时，进入编辑，选择 **全部使用文件值**，预览并保存。

同名专辑未必是同一发行版；专辑按名称、专辑艺人或目录聚合。版本识别与复杂合辑自动匹配尚未实现，修改歌曲艺人 / 专辑艺人前先核对实际归属。

## 规则歌单没有结果或不能手动加歌

检查字段、条件匹配方式、阈值、排序和数量限制。条件使用当前数据库生效值；没有被记录过的流派、年份或音色不能作为现成字段随意筛选。

规则歌单通过规则自动计算结果，不能手工加歌或重排；需要自己挑选和排序时创建普通歌单。规则更新也不会改写已经开始播放的队列。

## 刷新后队列没了，但收藏还在

Web 队列属于当前页面，刷新后需要重新组织；普通 / 规则歌单、收藏和收听记录保存在服务端。Android 可恢复自己的队列并保持暂停，但当前没有跨设备播放同步或离线音频。

## 停止或升级如何避免丢数据

`make docker-down` 保留卷。备份完整持久卷、部署 `.env` 和原音乐目录；AI 配置可能含密钥，应私密存放。

SQLite 使用 WAL，在线只复制 `wildstring.sqlite3` 可能不完整。先停止服务后备份完整卷，或使用 SQLite backup API 并协调托管文件备份。更换 Compose 项目名会使用另一套卷，不能据此判断旧数据已丢失。升级前保留快照，数据库不保证自动降级。

## 模型测试通过，在哪里输入自然语言找歌

v0.1.0 没有这一业务入口。当前已交付连接配置和兼容响应测试；关键词检索、普通 / 规则歌单可直接使用。自然语言找歌、AI 歌单与 Agent 仍在规划，见 [AI 与当前能力](https://github.com/qingmuhy744/wildstring/wiki/AI-and-Roadmap)。

## 本手册的验证记录

**基准：v0.1.0；本次核对日期：2026-10-15。**

| 证据 | 实际确认内容 | 验证边界 |
| --- | --- | --- |
| [Release v0.1.0](https://github.com/qingmuhy744/wildstring/releases/tag/v0.1.0) | 正式 APK、Web ZIP、SHA256SUMS、公开签名指纹已发布；正文提供容器版本与摘要 | 没有在本次重新安装正式 APK 或重新拉取各架构镜像 |
| [Release 工作流 #38724554445](https://github.com/qingmuhy744/wildstring/actions/runs/38724554445) | `source`、`verify / quality`、`verify / container`、`verify_android / apk`、`android`、`publish` 均成功 | 属于发布时验证，不代替用户设备的实际表现 |
| [main CI #38723957332](https://github.com/qingmuhy744/wildstring/actions/runs/38723957332) | 当前文档基准提交的主线 CI 成功 | 本次没有重新执行完整 `make ci` 或 Android 设备测试 |
| 本次 `make build-web` | 类型检查与 Web 生产构建成功 | 本机 Node 为 26；项目要求与 CI 使用 Node 22，部署开发仍按项目版本准备 |
| 本次现有容器 `make docker-smoke` | 就绪、受保护曲库 API、Web、FFmpeg、非 root、只读导入源通过 | 复用现有健康容器，没有重建或更改该服务配置 |
| 本次隔离 Web 操作与截图 | 登录、原音播放 / 暂停、全屏 LRC、管理概览、导入任务错误、待整理补充入库、收藏与规则歌单筛选；元数据差异预览 | 使用合成测试音频，不读取私人曲库；元数据截图停在预览，未把预览称为写回成功；没有调用外部模型 |
| 本次 Wiki 发布核验 | 发布后核对页面导航、截图资源和远程提交，并读取 GitHub description | Wiki 提交不触发主代码仓库 CI；不把已有工作流称为本次 Wiki 的 CI |

### 截图说明

10 张截图由真实运行的 Web 界面直接捕获，保存在本 Wiki 的 `images/` 目录。测试曲为合成音频，纯色封面和简短歌词用于说明操作。图中目录属于一次性测试实例，不能照抄为生产路径；不同步骤中的曲目数随示例入库变化。

Android 章节来自实际客户端源码与发布结果；本次没有新增原生 Android 截图，没有把 Web 截图作为原生界面。真机后台、省电兼容、所有格式与正式外网部署仍需单独验证。

### 源码依据

[产品范围](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/docs/product/scope.md) · [部署文件](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/deploy/compose.yaml) · [Makefile](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/Makefile) · [管理契约](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/contracts/library-management.md) · [自动导入](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/contracts/automatic-import.md) · [Android README](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/frontend/android/README.md)
