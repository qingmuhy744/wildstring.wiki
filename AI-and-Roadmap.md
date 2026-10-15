# AI 与当前能力：先配置连接，再区分可用功能

[← 手册首页](https://github.com/qingmuhy744/wildstring/wiki/Home) · [关键词找歌和规则歌单](https://github.com/qingmuhy744/wildstring/wiki/Web-Guide) · [曲库管理](https://github.com/qingmuhy744/wildstring/wiki/Library-Management)

## 当前交付到哪一步

野弦的 AI 方向是自然语言找歌与生成歌单：根据真实曲库检索候选、说明依据、预览后保存，模型只操作经过服务端校验的曲目 ID。

**v0.1.0 已实现单个模型连接配置与连接测试。自然语言找歌、AI 歌单、整理 Agent、MCP、多供应商配置和模型列表发现尚未实现。** 当前搜索框是关键词检索，规则歌单是数据库条件筛选。

未配置 AI 或模型不可用，都不影响曲库导入、浏览、基础整理和播放。

## 1. 打开配置页

进入 **管理 → 设置 → AI 服务**。

![AI 服务设置：配置 API 地址、模型名称、API Key 和超时；截图未配置模型](https://raw.githubusercontent.com/wiki/qingmuhy744/wildstring/images/08-settings.jpg)

| 字段 | 填什么 |
| --- | --- |
| API 地址 | 兼容 Chat Completions 的服务基础地址，包含供应商要求的基础路径，例如 `https://your-api.example/v1` |
| 模型名称 | 服务支持的准确模型 ID，需要手工填写 |
| API Key | 服务要求的密钥；本地无鉴权服务可留空 |
| 请求超时 | 1–120 秒，默认 30 秒 |

地址示例只是格式占位。不要把 `/chat/completions` 完整端点当作基础地址重复填写；服务端会追加该路径。当前拒绝 URL 中夹带用户名密码、查询参数或片段。

若模型服务在宿主机、野弦在 Docker 中，`127.0.0.1` 指向野弦容器自己；应使用部署网络中实际可达的地址。

## 2. 保存并测试

1. 填写基础地址、模型与必要密钥。
2. 点击 **保存 AI 配置**。
3. 点击 **测试模型连接**。
4. 成功时显示“模型响应正常”，失败时按反馈核对地址、网络、模型 ID、密钥与超时。

测试使用**已保存**的配置；未保存改动时测试按钮不可用。保存后密钥输入框清空，表示不回显。后续留空保存会保留原密钥，只有显式勾选清除才删除。

测试会发送一条简短 Chat Completions 请求，可能消耗少量 token；请求不携带曲库内容。**连接成功只证明该模型能返回兼容响应，不证明支持工具调用，也不表示找歌或歌单 Agent 已接通。**

## 3. 密钥存放与备份

连接配置保存在服务端运行目录的 `ai/.env`；Docker 对应 `/data/ai/.env`，文件权限 0600。它是服务端明文凭据文件，应随私密运行数据保护，不发布到 GitHub、不放进截图或前端 `VITE_` 变量。

管理 API 不返回密钥。项目根目录的部署 `.env` 与界面保存的 AI 配置不是同一个文件；备份时需要分别确认。

## 4. 功能状态一览

| 功能 | v0.1.0 状态 |
| --- | --- |
| 关键词搜索真实曲库 | 已实现 |
| 普通 / 规则歌单 | 已实现，规则筛选不调用模型 |
| 单曲人工修正、差异预览 | 已实现，保存到数据库 |
| 一个 Chat Completions 服务的连接配置 / 测试 | 已实现 |
| 自然语言找歌、追问候选版本 | 规划，尚未实现 |
| AI 歌单草案、依据解释与确认保存 | 规划，尚未实现 |
| 整理 Agent、MCP、外部信息自动匹配 | 规划，尚未实现 |
| 批量编辑、已有文件标签写回 | 规划，尚未实现 |

规划不代表发布日期或验收完成。当前没有要求用户上传整份私人曲库的模型流程。

参考：[AI 连接接口](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/contracts/library-management.md#ai-api-连接) · [Agent 设计](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/docs/decisions/0002-ai-connections-and-agent.md) · [产品范围](https://github.com/qingmuhy744/wildstring/blob/v0.1.0/docs/product/scope.md)
