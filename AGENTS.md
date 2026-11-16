# AGENTS.md — pi-reminders

## 项目定位与入口

`pi-reminders` 是 macOS-only 的 Pi extension：通过系统 `osascript` 操作 Apple Reminders，提供 `/reminders` 人类入口和 `reminders` tool。

- 先读 `README.md`、`scripts/README.md` 与 `index.ts`；功能、安装和命令示例归 README，测试脚本归 scripts README，实现以 `index.ts` 为准。
- 文档地图入口是 `doc/README.md`：定位与边界归 `doc/00-产品与原则/`，实现与验证归 `doc/10-架构与运行/`，版本历史归根 `CHANGELOG.md`，已发布版本的实施方案与验收记录在 `doc/references/`。
- 扩展入口和 npm 打包范围以 `package.json` 为权威；新增运行所需文件时同步检查 `files`，不在本合同复制当前清单。

## 行为与副作用边界

- 依赖 macOS 自带 `osascript` 与系统 Automation 权限，不引入 MCP、数据库、云同步或额外后台服务。
- 非空 `/reminders <文本>` 交由当前 Pi session 理解；不恢复别名、手写动词解析或分号批量语法。批量添加只保留 tool 的结构化 `items[]` 契约。
- 默认清单、`REMINDERS_LIST` 覆盖语义与确认策略的现行表述以 `index.ts`、`README.md` 和 `doc/00-产品与原则/产品定位与原则.md` 为准；本文件只留执行纪律，不复述当前默认值。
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
