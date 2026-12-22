# MediaSync115 Skill

给 Cursor / Claude / Codex 等智能体使用的 MediaSync115 操作 Skill。通过 HTTP API 完成搜索、资源、转存、订阅、归档、STRM 和同步，不修改密码、Cookie、API Key 等敏感信息。

## 喂给 Agent 安装

把 [AGENT_INSTALL.md](AGENT_INSTALL.md) 里的整段文字复制给智能体，即可自动下载并安装本 Skill。

## 手动安装

把本目录复制到智能体的 skills 目录，例如：

```bash
mkdir -p ~/.cursor/skills
cp -R skills/ms115 ~/.cursor/skills/ms115
```

或在项目中引用：

```text
https://github.com/wangsy1007/MediaSync115/tree/master/skills/ms115
```

## 配置

```bash
export MS115_BASE_URL=http://127.0.0.1:9008
export MS115_USERNAME=你的账号
export MS115_PASSWORD=你的密码
python3 skills/ms115/scripts/ms115 login
python3 skills/ms115/scripts/ms115 health
```

详细说明见 [SKILL.md](SKILL.md)。
