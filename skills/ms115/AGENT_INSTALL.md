# 喂给 Agent 的安装说明

把下面整段复制给 Cursor / Claude / Codex 等智能体，即可安装本 Skill。

```text
请帮我安装 MediaSync115（MS115）全功能 Skill，并在安装完成后立刻验证。

安装来源（公开仓库，不要去 private 库）：
https://github.com/wangsy1007/MediaSync115/tree/master/skills/ms115

请按下面步骤执行：

1. 下载 Skill 目录
   - 克隆或更新 https://github.com/wangsy1007/MediaSync115.git
   - 只使用其中的 skills/ms115 目录
   - 该目录至少应包含：SKILL.md、README.md、reference.md、examples.md、AGENT_INSTALL.md、scripts/ms115

2. 安装到当前环境可用的 Skill 目录
   - 如果这是某个项目内使用：安装到该项目的 .cursor/skills/ms115/
   - 如果要在本机所有项目里都能用：安装到 ~/.cursor/skills/ms115/
   - 若目标目录已存在旧版本，先备份再覆盖
   - 保持 scripts/ms115 可执行

3. 安装后检查
   - 确认 SKILL.md 的 name 是 ms115
   - 运行：python3 <skill目录>/scripts/ms115 self-check
   - 运行：python3 <skill目录>/scripts/ms115 health
   - 默认 API 地址是 http://127.0.0.1:9008；如果我的 MS115 不在本机，先问我地址，再设置环境变量 MS115_BASE_URL

4. 登录与使用约定
   - 需要登录时，向我询问 MS115 地址、账号和密码，不要猜测，也不要把密码写进仓库、Skill 文件或回复正文
   - 可用环境变量：MS115_BASE_URL、MS115_USERNAME、MS115_PASSWORD
   - 登录命令：python3 <skill目录>/scripts/ms115 login
   - 之后按 SKILL.md 执行搜索、找资源、转存、订阅、归档、STRM、同步等操作
   - 转存或订阅前必须检查是否已在库、已转存成功、已订阅；有则先告诉我，等我确认后再继续

5. 安全限制
   - 这个 Skill 可以做业务操作，但不能修改登录密码、115 Cookie、API Key、Token 等敏感信息
   - 不要回显 Cookie、API Key、Token、密码明文
   - 用户要改密钥时，请我到 MS115 设置页自行填写

6. 完成后告诉我
   - Skill 安装到了哪个路径
   - self-check 和 health 的结果
   - 接下来我可以直接说：搜索某部片、订阅、转存、执行订阅检查、归档或生成 STRM
```
