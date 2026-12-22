# MediaSync115 API 参考

基址默认 `http://127.0.0.1:9008`。除登录、健康检查和播放直链外，`/api/*` 需要会话 Cookie `mediasync_session`。CLI 请求会带上 `User-Agent: MediaSync115-Skill/1.0` 和 `X-MS115-Client: skill`，便于在日志中心识别 Skill 调用。

CLI 会拦截敏感写操作。下列清单用于 `scripts/ms115 api`。

## 认证与健康

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/healthz` | 健康检查 |
| GET | `/api/auth/session` | 当前登录状态 |
| POST | `/api/auth/login` | 登录，正文 `username`/`password` |
| POST | `/api/auth/logout` | 退出 |

禁止：`POST /api/auth/change-credentials`

## 搜索与探索

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/search?query=&page=` | TMDB 综合搜索 |
| GET | `/api/search/movie/{tmdb_id}` | 电影详情 |
| GET | `/api/search/tv/{tmdb_id}` | 剧集详情 |
| GET | `/api/search/tv/{tmdb_id}/season/{n}` | 季详情 |
| GET | `/api/search/tv/{tmdb_id}/season/{n}/episode/{m}` | 集详情 |
| GET | `/api/search/collection/{collection_id}` | 合集 |
| GET | `/api/persons/{person_id}` | 演职员 |
| GET | `/api/search/explore/home` | 探索首页 |
| GET | `/api/search/explore/sections` | 分区列表 |
| GET | `/api/search/explore/section/{section_key}` | TMDB/猫眼分区 |
| GET | `/api/search/explore/douban-section/{section_key}` | 豆瓣分区 |
| GET | `/api/search/douban/subject/{douban_id}` | 豆瓣条目 |
| POST | `/api/search/explore/resolve` | 探索条目解析到 TMDB |
| POST | `/api/search/emby/status-map` | Emby 入库标记 |
| POST | `/api/search/feiniu/status-map` | 飞牛入库标记 |
| GET | `/api/search/bridge/imdb/{imdb_id}` | IMDb 映射 |

## 资源搜索

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/search/{movie\|tv}/{tmdb_id}/resources?season=` | 统一搜资源 |
| GET | `/api/search/movie/{tmdb_id}/115` | 电影 115 |
| GET | `/api/search/tv/{tmdb_id}/115?season=` | 剧集 115 |
| GET | `/api/search/movie/{tmdb_id}/115/pansou` | 盘搜 115 |
| GET | `/api/search/movie/{tmdb_id}/115/tg` | TG 115 |
| GET | `/api/search/movie/{tmdb_id}/magnet` | 电影磁力 |
| GET | `/api/search/tv/{tmdb_id}/magnet?season=` | 剧集磁力 |
| GET | `/api/search/pansou/magnet/by-keyword?keyword=` | 盘搜磁力 |
| GET | `/api/search/tg/115/by-keyword?keyword=` | TG 关键词 115 |
| GET | `/api/juying/{media_type}/{tmdb_id}/resources` | 聚影资源 |
| POST | `/api/juying/resource/{resource_id}/resolve` | 解析聚影资源 |
| GET | `/api/moviepilot/{media_type}/{tmdb_id}` | MoviePilot 资源 |
| POST | `/api/moviepilot/download` | MoviePilot 下载 |
| GET/POST | `/api/pansou/search` | 盘搜 |
| GET | `/api/pansou/health` | 盘搜健康 |

## 转存、离线与网盘

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/pan115/share/parse` | 解析分享 |
| GET | `/api/pan115/share/files` | 分享文件列表 |
| POST | `/api/pan115/share/save-to-folder` | 转存到文件夹 |
| POST | `/api/pan115/share/save-files-to-folder` | 按文件转存 |
| POST | `/api/pan115/share/save` | 转存单个文件 |
| POST | `/api/pan115/share/save-batch` | 批量转存文件 |
| POST | `/api/pan115/share/save-all` | 转存分享全部 |
| POST | `/api/pan115/share/extract-files` | 提取分享文件 |
| GET | `/api/pan115/transfer/status` | 转存状态 |
| POST | `/api/pan115/offline/task` | 添加离线，正文 `url` |
| GET | `/api/pan115/offline/tasks` | 离线任务 |
| DELETE | `/api/pan115/offline/tasks` | 删除离线任务 |
| POST | `/api/pan115/offline/restart` | 重试离线 |
| POST | `/api/pan115/offline/clear` | 清空已完成离线 |
| GET | `/api/pan115/offline/quota` | 离线配额 |
| GET | `/api/pan115/files?cid=` | 文件列表 |
| GET | `/api/pan115/files/{fid}` | 文件详情 |
| GET | `/api/pan115/search` | 网盘内搜索 |
| POST | `/api/pan115/folder` | 创建文件夹 |
| POST | `/api/pan115/rename` | 重命名 |
| POST | `/api/pan115/copy` | 复制 |
| POST | `/api/pan115/move` | 移动 |
| DELETE | `/api/pan115/files` | 删除文件 |
| GET | `/api/pan115/user` | 115 用户信息 |
| GET | `/api/pan115/cookie/check` | Cookie 是否有效 |
| GET | `/api/pan115/cookie` | 脱敏 Cookie 状态 |
| GET/POST | `/api/pan115/default-folder` | 默认转存目录 |
| GET/POST | `/api/pan115/offline/default-folder` | 默认离线目录 |
| GET | `/api/local-upload/status` | 本地上传状态 |
| GET | `/api/local-upload/videos` | 本地视频 |
| POST | `/api/local-upload/tasks` | 开始本地上传 |

禁止：更新 Cookie、115 扫码登录相关接口。

`save-to-folder` 常用字段：`share_url`、`folder_name`、`receive_code`、`tmdb_id`、`media_type`。

CLI 的 `search` / `detail` / `holdings` / `transfer` / `subscribe` 会核对飞牛、Emby、订阅和最近成功转存。已存在时返回 `needs_confirmation`，不要直接转存或订阅。

## 订阅

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/subscriptions` | 列表 |
| POST | `/api/subscriptions` | 创建 |
| GET | `/api/subscriptions/{id}` | 详情 |
| PUT | `/api/subscriptions/{id}` | 更新 |
| DELETE | `/api/subscriptions/{id}` | 删除 |
| POST | `/api/subscriptions/toggle` | 启用/停用 |
| GET | `/api/subscriptions/status-map` | 状态图 |
| GET | `/api/subscriptions/{id}/episodes` | 分集 |
| GET | `/api/subscriptions/{id}/tv/missing-status` | 缺集 |
| GET | `/api/subscriptions/missing-status/tv` | 批量缺集 |
| GET | `/api/subscriptions/{id}/downloads` | 下载记录 |
| POST | `/api/subscriptions/cleanup` | 清理已完成 |
| POST | `/api/subscriptions/actions/run/background` | 后台扫描 |
| GET | `/api/subscriptions/actions/run/status` | 扫描状态 |
| POST | `/api/subscriptions/actions/run/cancel` | 停止扫描 |
| GET | `/api/subscriptions/actions/logs` | 执行日志 |
| GET | `/api/subscriptions/actions/logs/steps` | 步骤日志 |

创建订阅常用字段：`tmdb_id`、`title`、`media_type`（`movie`/`tv`）、`year`、`tv_scope`、`tv_season_number`。

扫描正文：`{"channel":"all","force_auto_download":false,"force":true}`。`channel` 可为 `all` / `pansou` / `tg`。

## 归档与 STRM

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/PUT | `/api/archive/config` | 归档配置 |
| GET | `/api/archive/folders` | 目录 |
| GET | `/api/archive/tasks` | 任务 |
| POST | `/api/archive/scan` | 开始扫描 |
| POST | `/api/archive/scan/cancel` | 取消扫描 |
| POST | `/api/archive/tasks/{id}/retry` | 重试 |
| POST | `/api/archive/library-dedupe` | 库内去重 |
| POST | `/api/archive/failed-folder/cleanup` | 清理失败目录 |
| GET/PUT | `/api/strm/config` | STRM 配置 |
| POST | `/api/strm/generate` | 生成，正文 `mode=incremental\|full\|overwrite` |
| POST | `/api/strm/generate/cancel` | 取消生成 |
| GET | `/api/strm/diagnose` | 诊断 |

转存或订阅执行完成后，如需马上入库，再手动触发归档和 STRM。

## 设置、同步与系统

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/settings/runtime` | 读取设置，CLI 会脱敏 |
| PUT | `/api/settings/runtime` | 只允许非敏感字段 |
| GET | `/api/settings/health/all` | 连通性检查 |
| GET | `/api/settings/app-info` | 版本信息 |
| GET | `/api/settings/update-check` | 检查更新 |
| POST | `/api/settings/emby/check` | 检查 Emby，不要带 API Key |
| POST | `/api/settings/feiniu/check` | 检查飞牛，不要带密钥 |
| GET/POST | `/api/settings/emby/sync/status` `/run` | Emby 同步 |
| GET/POST | `/api/settings/feiniu/sync/status` `/run` | 飞牛同步 |
| GET/POST | `/api/settings/library-cover/*` | Emby 封面 |
| GET/POST | `/api/settings/feiniu-library-cover/*` | 飞牛封面 |
| GET | `/api/settings/tg-bot/status` | TG Bot 状态 |
| POST | `/api/settings/tg-bot/restart` | 重启 TG Bot |
| POST | `/api/settings/tg-bot/stop` | 停止 TG Bot |
| GET | `/api/scheduler/jobs` | 内置任务 |
| POST | `/api/scheduler/run/{job_id}` | 立即运行任务 |
| GET/POST | `/api/scheduler/tasks` | 自定义定时任务 |
| GET/POST | `/api/workflow` | 工作流 |
| POST | `/api/workflow/{id}/run` | 运行工作流 |
| GET | `/api/logs` | 日志 |
| GET | `/api/license/status` | 许可证状态 |
| GET | `/api/agent/status` | 内置助手状态 |
| GET/PUT | `/api/share-center/config` | 分享中心配置，不要写令牌 |
| GET | `/api/share-center/resources` | 分享中心资源 |
| POST | `/api/share-center/acquire` | 获取分享中心资源 |
| POST | `/api/search/explore/queue/subscribe` | 探索页订阅入队 |
| POST | `/api/search/explore/queue/save` | 探索页转存入队 |

禁止写入：`tmdb_api_key`、`emby_api_key`、`feiniu_api_key`、`feiniu_secret`、`llm_api_key`、`tg_bot_token`、`tg_api_hash`、`tg_session`、`feishu_app_secret`、`juying_password`、`moviepilot_password`、`douban_wish_cookie`、`license_key`、`pan115_cookie`，以及其它名称中含 password/token/secret/cookie/session 的字段。

可改示例：订阅开关与间隔、画质偏好、归档目录 ID、STRM 开关与输出目录、Emby/飞牛 URL、同步开关、封面样式。
