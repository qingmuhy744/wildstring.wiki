# 部署指南：从启动服务到第一次登录

[← 手册首页](https://github.com/qingmuhy744/wildstring/wiki/Home) · 先了解[数据目录](https://github.com/qingmuhy744/wildstring/wiki/Concepts) · 下一步：[Web 使用](https://github.com/qingmuhy744/wildstring/wiki/Web-Guide)

## 选择部署方式

| 方式 | 适合谁 | 需要准备什么 |
| --- | --- | --- |
| **已发布 Docker 镜像（推荐）** | 日常使用、NAS、家用服务器 | Docker / Compose、Git、Make、Python 3（用于 `make env` 初始化脚本） |
| **源码构建容器** | 想从指定源码构建镜像 | 上述环境，以及构建期间的联网能力 |
| **本地开发** | 调试后端与 React | Python 3.12、uv、Node 22.12+、npm、Git、Make |

服务端发布镜像包含后端、Web 和 FFmpeg，提供 `linux/amd64` 与 `linux/arm64`。容器内置 Web，通常无需另外部署 Release 的 Web ZIP。以下以已发布的 `v0.8.15` 为例；部署前请阅读[对应 Release](https://github.com/qingmuhy744/wildstring/releases/latest)，让仓库标签和镜像版本保持一致。

只想安装客户端？参阅 [macOS（Homebrew／DMG）](https://github.com/qingmuhy744/wildstring/wiki/Mac-Guide)或 [Android（正式 APK）](https://github.com/qingmuhy744/wildstring/wiki/Android-Guide)。客户端不包含服务器，仍需已有的服务地址和账号。

## A. 使用已发布镜像

以下命令在终端运行；后续 Make 命令都在仓库根目录执行。请先准备**真实存在**的音乐目录，容器用户 UID `10001` 需要能够遍历目录并读取音频。

### 1. 获取对应版本的部署文件

```sh
git clone https://github.com/qingmuhy744/wildstring.git
cd wildstring
git checkout v0.8.15
make env
```

`make env` 创建未跟踪的 `.env` 与默认目录，保留已有配置。它不安装 Python / Web 开发依赖。

### 2. 编辑 `.env`

将已有键改为自己的值，避免重复定义：

```dotenv
WILDSTRING_IMAGE=ghcr.io/qingmuhy744/wildstring:v0.8.15
WILDSTRING_MUSIC_DIR=/absolute/path/to/your/music
WILDSTRING_PORT=18780
WILDSTRING_COOKIE_SECURE=false
```

- 把路径换成**宿主机已有目录**。相对路径从仓库根目录解析；包含空格时用引号包裹配置值。
- `WILDSTRING_MUSIC_DIR` 是只读导入源。不要把它指向运行目录或 `/data/library`。
- Docker 里的运行数据固定使用持久卷 `/data`。只改宿主机 `.env` 的 `WILDSTRING_DATA_DIR` 不会迁移这个卷。
- 首次本机 HTTP 使用 `WILDSTRING_COOKIE_SECURE=false`。配置 HTTPS 后再改为 `true`。
- 管理员密码优先在下一步交互设置，无需写入文档或命令历史。

### 3. 拉取、启动并设置管理员

```sh
make docker-pull
make docker-status
make docker-admin
make docker-smoke
```

`docker-pull` 会拉取配置的镜像并等待服务就绪。`docker-admin` 在交互终端中设置 `admin` 密码（12–128 字符）；再次执行可重置密码并撤销全部会话。

`docker-smoke` 成功时应输出：

```text
Container smoke passed: ready, protected library API, Web UI, FFmpeg, non-root, read-only music
```

### 4. 打开网页并导入

在**运行服务的电脑**打开 [http://127.0.0.1:18780](http://127.0.0.1:18780)，账号为 `admin`，密码为刚才设置的值。

![登录页：输入管理员密码进入自己的曲库](https://raw.githubusercontent.com/wiki/qingmuhy744/wildstring/images/01-login.jpg)

登录后进入 **管理 → 概览 → 导入音乐**。也可从终端执行：

```sh
make docker-import
```

任务结束后在 **任务记录**查看计数与文件错误，在 **导入与整理**补齐缺失信息。返回音乐后刷新曲库，即可播放已入库歌曲。详细流程见[曲库管理](https://github.com/qingmuhy744/wildstring/wiki/Library-Management)。

## B. 从源码构建容器

同样准备仓库和 `.env`，将镜像名设为本地开发镜像，再执行：

```dotenv
WILDSTRING_IMAGE=wildstring:dev
```

```sh
make docker-up
make docker-admin
make docker-smoke
```

`docker-up` 会先构建镜像再启动。需要容器内 FFmpeg 的完整后端验证时运行 `make docker-test`。构建代理只配置在本地 `.env` 的 `DOCKER_HTTP_PROXY` / `DOCKER_HTTPS_PROXY`，使用容器可访问的宿主机网关；不要把宿主机回环代理地址照搬进容器。

## 网络：电脑可用，手机为什么还连不上

默认 Compose 仅映射 `127.0.0.1:18780`。这个地址表示当前设备自己，手机输入它会访问手机本身。

```mermaid
flowchart LR
    C[Web 浏览器 / Android] -->|系统信任的 HTTPS| P[你的反向代理]
    P -->|同一宿主机| B[127.0.0.1:18780]
    B --> A[容器 8000 端口]
```

需要手机或其他设备访问时：

1. 在服务器配置可达的域名与 HTTPS 反向代理，代理到野弦后端。
2. 若反向代理运行在**同一宿主机**，上游可用 `http://127.0.0.1:18780`；若代理也在容器中，应配置双方可达的容器网络，上游不能直接使用代理容器自己的回环地址。
3. 向野弦转发网页、`/api/`、认证 Cookie 和媒体 Range 请求，保持对外地址一致。TLS 证书需由客户端系统信任。
4. 将 `.env` 中的 `WILDSTRING_COOKIE_SECURE=true`，执行 `make docker-pull`（发布镜像）或 `make docker-up`（源码构建）重建服务配置。
5. 通过实际 HTTPS 地址重新登录，再在客户端填入同一服务地址。

反向代理、证书、域名解析和防火墙需由部署者配置，仓库没有一键公网部署。客户端默认使用可信 HTTPS，没有跳过 TLS 证书校验的开关；受信任局域网中的 HTTP 需按客户端提示显式确认风险。先确认本机登录可用，再排查外部入口。

## 数据持久化、停止、更新与备份

默认 Compose 项目名为 `wildstring`，命名卷为 **`wildstring_data`**；使用 `PROJECT=其他名字` 时卷名也会随项目名变化。后续管理命令需保持同一项目名。

| 路径 / 数据 | 是否需要保留 |
| --- | --- |
| 宿主机原始音乐目录 | 保留原收藏；独立于容器数据卷 |
| `/data/library` | 托管音频与侧车，日常播放使用 |
| `/data/wildstring.sqlite3` 及其一致快照 | 曲目映射、收藏、歌单、人工覆盖、收听记录与任务等 |
| `/data/intake` | 待整理与转换保留的暂存材料，需计入容量 |
| `/data/ai/.env`、根目录部署 `.env` | 如有配置需私密保存，可能含凭据 |

```sh
make docker-status
make docker-logs
make docker-down
# 停止服务后，使用 Docker / NAS 备份工具备份完整 wildstring_data 卷与部署 .env。
# 保留备份，并把 .env 中 WILDSTRING_IMAGE 改为准备升级的明确版本。
make docker-pull
make docker-smoke
```

`docker-down` 保留数据卷。日常停止不要添加删除卷的参数。SQLite 使用 WAL；在线仅复制主数据库文件可能遗漏数据。简单可靠的备份方式是**先停止服务，再保存完整持久卷**；在线数据库快照应使用 SQLite backup API，同时安排托管文件的一致备份。

升级前阅读新版本 Release，保留完整备份和旧镜像版本。数据库不保证自动降级；升级后需要回退时，应配合升级前的完整数据快照。当前没有自动远程更新。

## C. 本地开发

准备 Python 3.12、uv、Node 22.12+、npm、Git、Make。项目依赖分别锁定在 `backend/uv.lock` 与 `frontend/web/package-lock.json`。

```sh
make setup
# 编辑 .env 的 WILDSTRING_MUSIC_DIR；默认使用 ./music。
make admin
make import-music
make dev
```

另开一个终端，在同一仓库根目录运行：

```sh
make dev-web
```

API 默认 `http://127.0.0.1:18780`，React 页面为 `http://127.0.0.1:18781`。开发代理会转发 API 请求。本地数据默认在 `runtime/`，与 Docker 持久卷独立；在本地执行 `make admin` 不会重置容器管理员。

```sh
make browser-install
make ci
```

开发模式提供 API `/docs`，容器生产模式关闭开发文档。更详细说明见[开发文档](https://github.com/qingmuhy744/wildstring/blob/main/docs/development.md)与[发布流程](https://github.com/qingmuhy744/wildstring/blob/main/docs/releasing.md)。
