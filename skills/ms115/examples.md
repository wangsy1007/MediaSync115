# 使用示例

以下命令都在 Skill 目录执行。先设置 `MS115_BASE_URL` 并登录。

## 搜索并查看资源

```bash
python3 scripts/ms115 search 沙丘
python3 scripts/ms115 detail movie 438631
python3 scripts/ms115 holdings movie 438631 --title '沙丘'
python3 scripts/ms115 resources movie 438631
python3 scripts/ms115 resources tv 1399 --season 1
```

## 转存与离线

```bash
python3 scripts/ms115 transfer \
  --share-url 'https://115.com/s/xxxx' \
  --folder-name '沙丘 (2021)' \
  --title '沙丘' \
  --receive-code 'abcd' \
  --tmdb-id 438631 \
  --media-type movie
# 若返回 needs_confirmation，先告诉用户已在库/已转存/已订阅；用户确认后再加 --force

python3 scripts/ms115 offline --url 'magnet:?xt=urn:btih:...'
python3 scripts/ms115 api GET /api/pan115/offline/tasks
python3 scripts/ms115 files --cid 0
```

## 订阅与扫描

```bash
python3 scripts/ms115 subscribe --tmdb-id 438631 --media-type movie --title '沙丘' --year 2021
python3 scripts/ms115 subscribe --tmdb-id 1399 --media-type tv --title '权力的游戏' --season 1
python3 scripts/ms115 subscriptions
python3 scripts/ms115 run-subscriptions
python3 scripts/ms115 subscription-status
python3 scripts/ms115 cancel-subscriptions
```

## 归档、STRM、同步

```bash
python3 scripts/ms115 archive scan
python3 scripts/ms115 archive tasks
python3 scripts/ms115 strm generate --mode incremental
python3 scripts/ms115 api POST /api/settings/emby/sync/run
python3 scripts/ms115 api POST /api/settings/feiniu/sync/run
```

## 探索、日志、定时任务

```bash
python3 scripts/ms115 explore
python3 scripts/ms115 api GET /api/logs --query limit=20
python3 scripts/ms115 api GET /api/scheduler/jobs
python3 scripts/ms115 api POST /api/scheduler/run/subscription_scan
python3 scripts/ms115 settings health
```

## 明确拒绝的操作

这些命令应失败，且不得改用原始 curl 绕过：

```bash
python3 scripts/ms115 api POST /api/auth/change-credentials --json '{"current_password":"x","new_password":"y"}'
python3 scripts/ms115 api POST /api/pan115/cookie/update --json '{"cookie":"UID=..."}'
python3 scripts/ms115 settings set tmdb_api_key=xxxx
```
