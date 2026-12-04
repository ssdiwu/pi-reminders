# 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) 的基本格式。带 tag 的发布以 Git tag 为版本号；已发布版本由发布负责人负责维护英文 `CHANGELOG.md`，本文件是对应版本的中文镜像。两份日志只记录用户可感知事实，日常用中文记录，准备发布（release）时按版本同步到英文，并都随 npm 包发布。

新发布使用 `## [x.y.z] - YYYY-MM-DD` 格式的标题；条目可唯一对应 GitHub issue 时，在末尾附 `(#xx)`。历史条目保留原有标题格式。

## [0.5.4] - 2026-12-04

- 开发与验证基线对齐到 Pi 1.8.0；`peerDependencies` 按 Pi 官方约定声明为 `"*"`，不限制宿主版本。

## [0.5.3] - 2026-11-25

### Changed

- `/reminders` 命令与 `reminders` 工具支持 Pi 1.6.0。

## [0.5.2] - 2026-07-19

### Fixed

- **长提醒在窄终端下导致渲染崩溃**：`reminders` 工具结果在折叠和展开状态下现在都返回真正的 `Text` 组件（此前返回原始字符串，绕过了宽度约束）；很长的提醒行（例如含完整 URL 的列表项）现在会在 `Text` 内自动换行，不再超出终端宽度并触发 pi-tui 断言崩溃。
- **短 ID 无法用于更新/完成/删除**：用户看到的是短 ID（完整 UUID 的第一段，例如 `EBFFC5B8`），但提醒是按完整 ID 精确比较定位的，短 ID 永远匹配不上；回退到按标题搜索该 ID 字符串同样失败，所以所有用短 ID 的操作都报“找不到”。现在用前缀匹配（`starts with`），短 ID 与完整 ID 都能正确定位提醒。

## [0.5.1] - 2026-07-16

### Changed

- **可读的工具结果投影**：`reminders` 默认显示操作摘要，展开时显示完整文本结果；内部 `details` 不再直接展示。

## [0.5.0] - 2026-07-10

### Added

- **`reminders(action=list)` 列表读取**：新增 `dueFrom` / `dueTo`（绝对闭区间，`YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM`）与正整数 `limit`；结果按到期时间升序排列，无日期的项排在最后。工具层使用严格日历校验，拒绝空字符串与 `02-30` / `24:00` 等无效值。
- **`reminders(action=delete)` 单次确认批量删除**：新增 `queries[]` 支持多个目标，逐个解析并按 ID 去重；一次确认摘要同时列出待删除项与未解析项；确认后按顺序尝试删除，并给出每项成功或失败原因。单个 `query` 仍然支持。

## [0.4.0] - 2026-07-10

### Changed

- **重做 `/reminders` slash 命令交互**：
  - `/reminders` 无参数时以零 LLM 成本确定性地列出“Upcoming Tasks”列表中当前未完成的事项
  - `/reminders <自然语言>` 把文本交回当前会话的 LLM 解释，再由它用合适的 `action` 调用 `reminders` 工具
- 移除旧的手打命令方案：`/reminders_list`、`/reminders_add`、`/reminders_complete`、`/reminders_delete`、`/reminders_update` 别名，以及 `/reminders add|list|complete|delete|update` 中手工解析的动词
- 把 `scripts/test-extension-rpc.py` 迁移到新路径：无参数等待真正的 `select`，非空输入等待当前 Pi 会话的 `agent_start`；模型解释、批量/更新操作或模型服务波动不再属于本扩展的回归责任

### Fixed

- 命令处理器在 agent 繁忙时不再直接抛出 `send_user_message` 错误；非空自然语言路径在繁忙时使用 `followUp` 队列
- `runOsa()` 错误信息现在带上 `stderr`，便于诊断真实的 AppleScript 失败
- 新增可复现的 TypeScript 类型检查入口：`tsconfig.json` + `npx tsc --noEmit`；工具结果也满足官方 `details` 契约

## [0.3.0] - 2026-07-08

### Added

- **新增 `update` 支持**：编辑提醒的 `title / due / body`（标题/日期/备注）字段，通过三个入口暴露：`/reminders update` 主命令、`/reminders_update` 别名与 `reminders` 工具的 `update` 动作。
  - 命令形式：`/reminders update <id_or_query> --title / --due / --body`（至少指定一个字段）
  - 风险级别与 `add / complete` 一致：直接执行，无确认对话框（提醒成本低且可逆；只有 `delete` 保留一次确认）
  - 日期必须使用绝对格式 `YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM`
- 把 `scripts/test-extension-rpc.py` 回归流程扩展到 `add → update(title/due/body) → list → complete → delete`

## [0.2.0] - 2026-07-06

### Breaking

- **弃用 rem CLI，改用 osascript（AppleScript 通道）**：在 macOS 26/27 上，rem 因缺少 Apple Developer ID 签名而被 TCC 静默拒绝（EventKit hardened-runtime 门槛），无法使用。数据操作现在通过 `osascript` 经 Apple Events 通道驱动 Reminders.app，复用该 app 的授权身份绕过签名死锁。
- **确认按风险分级**（此前每次写操作都提示确认，删除还要双重确认）：
  - `add` / `complete`：直接执行，无确认对话框（提醒成本低且可逆，对话里已表达意图）
  - `delete`：双重确认降为一次确认
  - `list`：无确认（不变）

### Removed

- 移除对 `rem` CLI 的依赖（`brew install BRO3886/tap/rem-cli`）；Quick start 不再需要安装 rem
- 移除 `runRem` / `runRemJson` 与 `confirmAdd` / `confirmAddMany` / `confirmDeleteTwice` / `summarizeAddDrafts`

### Fixed

- 修复 macOS 26/27 上 reminders 工具出现 `access denied`：根因是 rem 二进制缺少 hardened runtime 与 Developer ID 签名，TCC 静默拒绝且不弹授权提示

### Changed

- `scripts/test-extension-rpc.py` 的结果校验步骤也脱离 rem，改用 osascript 独立校验（因此回归测试可在没有 rem 的机器上运行）
- 新增 `doc/决策档案/0001-放弃rem改用osascript并按风险分级确认.md`，记录这次后端切换与确认分级的根因、取舍与技术细节

## [0.1.0]

- 首次仅扩展公开发布：`/reminders` 命令族 + `reminders` 工具，通过 rem CLI 操作 Apple 提醒事项
