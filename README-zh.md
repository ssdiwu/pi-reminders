# pi-reminders

[English](./README.md) | 简体中文

通过系统 `osascript`（AppleScript 命令行）操作 Apple Reminders 的 macOS Pi 扩展。

本仓库以 **extension（扩展）优先**：

- 常驻 `/reminders` 智能斜杠命令
- 空参 `/reminders` = 确定性列出 `近期待办` 中当前未完成的提醒事项
- `/reminders <自然语言>` = 把文本交回当前会话的 LLM，由 LLM 带 `action` 调用 `reminders` 工具
- `reminders` 工具供模型显式调用
- 按风险分级确认：add 与 complete 直接执行，只有 delete 询问一次
- 默认清单：`近期待办`

开发与验证基线为 Pi 1.8.0；宿主 Pi 版本由 `peerDependencies` 声明。

## 功能

- `/reminders` → 确定性列表，零 LLM 成本
- `/reminders <自然语言>` → 交给当前 LLM 理解 add / update / complete / delete 意图
- `reminders(action=list)` 支持 `query`（标题包含）、闭区间 `dueFrom` / `dueTo`（绝对格式 `YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM`）以及正整数 `limit`；结果按到期日升序，无日期项置后
- `reminders(action=delete)` 接受 `queries[]` 做一次批量确认：解析成功后一次确认即删除，未解析项逐条报告
- `reminders` 工具保持结构化 `action=add|list|complete|delete|update` 契约不变
- 有界的真实 RPC 冒烟测试：空参确定性列表 + 非空交回当前 Pi session

## 快速开始

1. 无需安装 —— `osascript` 是 macOS 自带的。首次使用时按提示授予自动化权限（系统设置 → 隐私与安全性 → 自动化）。
2. 把本仓库路径加入 `~/.pi/agent/settings.json` 的 `packages`。
3. 重载 pi。
4. 使用：
   ```bash
   /reminders
   /reminders 明天上午九点提醒我给 Curio 发测试邀请
   /reminders 把 ID 为 1234ABCD 的提醒事项标题改成 给 Curio 发正式邀请
   /reminders 把 ID 为 1234ABCD 的提醒事项标记为完成
   /reminders 删除 ID 为 1234ABCD 的提醒事项
   ```

## 真实运行时回归测试

通过真实的 `pi --mode rpc --no-session` 协议驱动扩展：

```bash
npx tsc --noEmit
python3 scripts/test-extension-rpc.py
node --experimental-strip-types scripts/test-list-query.ts
node --experimental-strip-types scripts/test-batch-delete.ts
node --experimental-strip-types scripts/test-id-match.ts
```

冒烟测试会自动选中空参列表 UI，并验证非空 `/reminders` 输入会启动一次 Pi agent run，把原文精确交回当前会话。`test-list-query.ts` 确定性覆盖列表阅读语义（到期窗口、排序、limit、校验）与工具结果渲染不溢出终端宽度，不碰 LLM 也不碰真实提醒事项。`test-id-match.ts` 是只读的真实 osascript 集成测试，验证展示给用户的 short id 能正确定位到 update/complete/delete 的目标。自然语言理解与 action 选择仍是当前 LLM 的职责；本扩展不绑定模型，也不自动化模型行为矩阵。

需要读取本机真实提醒事项的脚本只能在明确允许访问本地数据时运行，且不得创建、完成、修改或删除测试提醒。mock 不能替代 AppleScript / Pi RPC 的项目关键边界；真实层无法运行时必须说明环境、影响与未覆盖项。

## 仓库结构

```text
pi-reminders/
├── README.md
├── README-zh.md
├── AGENTS.md
├── CHANGELOG.md
├── package.json
├── tsconfig.json
├── index.ts
├── scripts/
│   ├── README.md
│   ├── test-extension-rpc.py
│   ├── test-list-query.ts
│   ├── test-batch-delete.ts
│   └── test-id-match.ts
└── doc/
    ├── README.md
    ├── 架构/
    ├── 规格/
    ├── references/
    ├── 术语表.md
    └── 决策档案/
```

## 设计说明

- 扩展通过 `osascript` 直接与 `Reminders.app` 对话。
- 不使用 MCP 后端。
- 公开仓库只含扩展本身。
- 目标是一个小巧、常驻、不打扰人的提醒事项工作流。
- `reminders` 工具契约面向 LLM；斜杠命令只是人类入口。

## 文档与核心契约入口

| 入口 | 回答什么问题 |
|------|-------------|
| [`AGENTS.md`](./AGENTS.md) | Agent 边界：osascript 依赖、绝对日期、写入副作用、验证、文档与 Git 规则 |
| [`doc/架构/架构与运行.md`](./doc/架构/架构与运行.md) | 当前命令路由、tool 契约、数据通道与验证方式 —— 实现权威 |
| [`doc/规格/产品定位与原则.md`](./doc/规格/产品定位与原则.md) | 定位、体验与职责边界 |
| [`doc/规格/路线图.md`](./doc/规格/路线图.md) | 版本维度编排与后续候选 |
| [`doc/决策档案/`](./doc/决策档案/) | 难逆转决策，以「后记」追加修订 |
| [`scripts/README.md`](./scripts/README.md) | 测试脚本职责与当前命令 |
| [`doc/README.md`](./doc/README.md) | 文档导航 |
| [`CHANGELOG.md`](./CHANGELOG.md) | 已发布版本历史（英文） |

扩展入口和 npm 打包范围以 `package.json` 为权威；结构化 `action` 契约在 `index.ts` 与 `doc/架构/架构与运行.md`。

## 贡献

欢迎提交 PR 与 issue。

- 本 README 有两个语言版本：[`README.md`](./README.md)（英文）与 [`README-zh.md`](./README-zh.md)（中文）。改动请在同一次提交里更新两份，语义必须保持同步。
- 贡献与协作规则见 [`AGENTS.md`](./AGENTS.md) 与 [`doc/README.md`](./doc/README.md)。
- 日常 changelog 在本仓用中文写入 [`CHANGELOG-zh.md`](./CHANGELOG-zh.md)；英文 [`CHANGELOG.md`](./CHANGELOG.md) 在发布时按版本同步更新，且只记录用户可感知的事实。两份 changelog 与两版 README 都随 npm 包发布。
- 未获维护者明确批准，不执行 commit、push、tag 或 `npm publish`。

## 许可证

MIT
