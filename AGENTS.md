# AGENTS.md — pi-reminders

## 项目定位与入口

`pi-reminders` 是 macOS-only 的 Pi extension：通过系统 `osascript` 操作 Apple Reminders，提供 `/reminders` 人类入口和 `reminders` tool。

- 先读 `README.md`、`scripts/README.md` 与 `index.ts`；功能、安装和命令示例归 README，测试脚本归 scripts README，实现以 `index.ts` 为准。
- 文档地图入口是 `doc/README.md`：定位与边界归 `doc/规格/`，实现与验证归 `doc/架构/`，版本历史归根 `CHANGELOG.md`，已发布版本的实施方案与验收记录在 `doc/references/`。
- 扩展入口和 npm 打包范围以 `package.json` 为权威；新增运行所需文件时同步检查 `files`，不在本合同复制当前清单。

## 行为与副作用边界

- 依赖 macOS 自带 `osascript` 与系统 Automation 权限，不引入 MCP、数据库、云同步或额外后台服务。
- 非空 `/reminders <文本>` 交由当前 Pi session 理解；不恢复别名、手写动词解析或分号批量语法。批量添加只保留 tool 的结构化 `items[]` 契约。
- 默认清单、`REMINDERS_LIST` 覆盖语义与确认策略的现行表述以 `index.ts`、`README.md` 和 `doc/规格/产品定位与原则.md` 为准；本文件只留执行纪律，不复述当前默认值。
- 日期必须在调用前落成绝对时间，不能把模糊自然语言原样透传给 Apple Reminders。
- `add`、`complete`、`delete`、`update` 会写入真实提醒事项：只有用户明确请求对应动作时执行；不把低风险动作机械升级为重复确认。
- 不硬编码密钥，不读写无关系统数据，不绕过 Automation 权限提示。AppleScript 格式变化时优先最小修复现有解析，不无证据重写整条链路。

## 验证

按影响运行：

```bash
npx tsc --noEmit
python3 scripts/test-extension-rpc.py
node --experimental-strip-types scripts/test-list-query.ts
node --experimental-strip-types scripts/test-batch-delete.ts
node --experimental-strip-types scripts/test-id-match.ts
```

- RPC 回归覆盖空参 select、非空文本交回当前 session、列表语义、批量删除确认与 short id 匹配；以 `scripts/README.md` 的当前说明为准。
- 需要读取本机真实 reminders 的脚本只能在明确允许访问本地数据时运行，不创建、完成、修改或删除测试提醒。
- mock 不能替代 AppleScript / Pi RPC 的项目关键边界；无法运行真实层时明确环境、影响和未覆盖项。

## Git 与发布

- 用户可感知行为变化同步 README；发布变更按项目现有 `CHANGELOG.md` / tag 事实处理，不倒填未发生的版本。
- 未经用户明确授权，不创建 commit，不执行 `git push`、推送 tag、`npm publish` 或其它对外发布。

## 双语与发布约定

- `README.md`（英文）与 `README-zh.md`（中文）是同一份公开说明的两版，改动时同一次提交内同步，语义必须一致；公开贡献说明以两版 README 与 `doc/README.md` 的导航为准，不得只改一版。
- 两份变更日志都在本 GitHub 仓库维护：`CHANGELOG.md` 是英文发布记录，`CHANGELOG-zh.md` 是中文日常记录；两份只写用户可感知事实，不写验证日志、内部过程或纯文档整理。
- 日常用中文把已完成的用户可感知变化写入 `CHANGELOG-zh.md`；准备发布（release）时按版本把同一版本的用户可感知条目同步进英文 `CHANGELOG.md`，两份都保留该版本记录，并核对版本、日期与 issue 链接。
- `README.md` 是英文默认版（npm 默认展示），`README-zh.md` 是同包附带的中文版；两份 README 与两份 changelog 都随 npm 包发布。发布前用 `npm pack --dry-run --ignore-scripts --json` 核对清单包含 `README.md`、`README-zh.md`、`CHANGELOG.md`、`CHANGELOG-zh.md`。
- `doc/` 下的内部资料可用中文，与公开 README 的语言无关；`doc/README.md` 顶部保留英文贡献导航，中文原文留在其后。
