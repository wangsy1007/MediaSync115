---
name: ms115
description: Operate a running MediaSync115 (MS115) instance through its HTTP API. Use when the user asks to search movies or TV, find 115 or magnet resources, transfer or offline-download, manage subscriptions, run archive or STRM generation, inspect logs, or control scheduler, workflow, Emby, and Feiniu sync. Before transferring or subscribing, check whether the title is already in the library, already transferred, or already subscribed, and tell the user first. Do not use this skill to change passwords, cookies, API keys, tokens, or other credentials.
---

# MediaSync115 Skill

通过已部署的 MediaSync115 实例执行业务操作。默认 API 地址是 `http://127.0.0.1:9008`，也可用 UI 同源地址 `http://127.0.0.1:5173`。

本 Skill 覆盖搜索、探索、资源、转存、离线、订阅、归档、STRM、网盘文件、定时任务、工作流、日志、分享中心、Emby/飞牛同步等能力。禁止修改用户敏感信息。

## 何时使用

用户提到 MS115、MediaSync115、找片、搜资源、转存、订阅、归档、STRM、缺集、Emby/飞牛同步时使用。

## 安装

若当前环境还没有本 Skill，按 [AGENT_INSTALL.md](AGENT_INSTALL.md) 从公开仓库安装：
https://github.com/wangsy1007/MediaSync115/tree/master/skills/ms115

## 准备

1. 确认实例可访问：`python3 scripts/ms115 health`
2. 登录。优先读环境变量，不要把密码写进仓库或回复：

```bash
export MS115_BASE_URL=http://127.0.0.1:9008
export MS115_USERNAME=admin
export MS115_PASSWORD=password
python3 scripts/ms115 login
```

3. 之后命令会复用 `~/.config/mediasync115/session.json`。会话失效时再登录。

把本目录中的 `scripts/ms115` 换成实际路径。命令输出是 JSON，密钥类字段会被脱敏。

## 禁止事项

不要执行、也不要尝试绕过这些操作：

- 修改登录账号或密码
- 写入或导出 115 Cookie、TMDB/Emby/飞牛/LLM/TG/飞书密钥、许可证
- 扫码登录、验证码登录、退出第三方账号等会改写凭据的流程
- 回显 Cookie、API Key、Token、密码明文

可以读取“是否已配置”，不能改这些值。用户要改密钥时，请他们到 MS115 设置页自行填写。

删除订阅、清空任务、停止服务、覆盖归档/STRM 配置前，先确认目标。

## 常用流程

### 找片并转存

1. `search` 拿到 `tmdb_id` 和 `media_type`，并查看返回里的 `holdings`
2. 多个同名结果时先问用户，不要猜
3. 转存前必须再执行 `holdings`，核对是否已在库、已转存成功、已订阅
4. 只要其中任意一项成立，先用中文告诉用户，例如“《九品芝麻官》已经在飞牛影视库中，最近也转存成功过”。停下来等用户确认，不要直接转存
5. 用户明确说继续后，才可以 `resources` 选资源，并用 `transfer --force`
6. 转存完成后如需立刻入库，再执行 `archive scan` 和 `strm generate`

```bash
python3 scripts/ms115 search 沙丘
python3 scripts/ms115 holdings movie 438631 --title '沙丘'
python3 scripts/ms115 resources movie 438631
python3 scripts/ms115 transfer --share-url 'https://115.com/s/xxxx' --folder-name '沙丘 (2021)' --title '沙丘' --tmdb-id 438631 --media-type movie
```

`transfer` 和 `subscribe` 默认会自己再查一遍。若返回 `needs_confirmation: true`，把 `prompt` 原意告诉用户，不要改用 `--force` 或原始 API 绕过。

没有可用 115 资源时，改用磁力/ED2K：`offline --url 'magnet:...'`。离线前同样先查 `holdings`。

### 订阅

```bash
python3 scripts/ms115 holdings tv 1399 --title '权力的游戏' --season 1
python3 scripts/ms115 subscribe --tmdb-id 1399 --media-type tv --title '权力的游戏' --season 1
python3 scripts/ms115 subscriptions
python3 scripts/ms115 run-subscriptions --channel all
python3 scripts/ms115 subscription-status
python3 scripts/ms115 cancel-subscriptions
```

剧集可加 `--season`。已在库、已转存或已订阅时先提示用户。批量订阅时逐条检查，再统一 `run-subscriptions`。

### 归档与 STRM

```bash
python3 scripts/ms115 archive scan
python3 scripts/ms115 archive tasks
python3 scripts/ms115 strm generate --mode incremental
```

### 其它能力

未单独封装的接口走通用调用：

```bash
python3 scripts/ms115 api GET /api/scheduler/jobs
python3 scripts/ms115 api POST /api/settings/emby/sync/run
python3 scripts/ms115 api GET /api/logs --query limit=20
python3 scripts/ms115 settings get
python3 scripts/ms115 settings set subscription_enabled=true
```

完整接口见 [reference.md](reference.md)，更多例子见 [examples.md](examples.md)。

## 执行规则

- 先搜索确认作品，再转存或订阅
- 转存、订阅、离线前必须检查是否已在库、已转存成功、已订阅；有则先提示用户并等待确认
- 转存、订阅扫描、归档、STRM 都可能是后台任务，随后查 status/tasks
- 115 请求保持克制，失败时换下一条资源，不要并发打满
- 回复用中文说明结果；不要输出密钥
- 命令失败时根据 JSON 里的 `error` 处理；401 就重新登录
