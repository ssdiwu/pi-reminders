# pi-reminders 文档入口

English navigation, with the original Chinese text preserved below.

| Document | What it answers |
|----------|-----------------|
| [../README.md](../README.md) | User guide and install (English) |
| [../README-zh.md](../README-zh.md) | The same guide in Chinese |
| [../AGENTS.md](../AGENTS.md) | Agent rules |
| [架构正文](./架构/) | Current mechanism and implementation authority |
| [规格正文](./规格/) | Contracts, interfaces and product rules |
| [决策档案](./决策档案/) | Hard-to-reverse decisions |
| [证据与历史](./references/) | Sources, verification and historical records |
| [../CHANGELOG.md](../CHANGELOG.md) | Released version history (English) |

**Contributing**: keep the English `README.md` (npm default) and the Chinese `README-zh.md` in sync in the same commit; daily changelog entries live in Chinese in `../CHANGELOG-zh.md`, and the English `../CHANGELOG.md` is updated per version at release time with user-perceivable facts only. Both READMEs and both changelogs ship in the npm package. Verification entry points are recorded in `../AGENTS.md` and [`scripts/README.md`](../scripts/README.md). Do not commit, push, tag or publish without explicit maintainer approval.

---

1. [术语表](./术语表.md)
2. [架构正文](./架构/)
3. [规格正文](./规格/)
4. [决策档案](./决策档案/)
5. [证据与历史](./references/)
6. [代理协作规则](../AGENTS.md)
7. [工程入口](../README.md)（英文）、[中文入口](../README-zh.md)

`doc/架构/` 是当前机制的唯一正文；`doc/规格/` 是契约、接口与产品规则的唯一正文；`doc/决策档案/` 是难逆转决策的刻碑；`doc/references/` 只保存来源、验证证据与历史阶段记录，不作为并行需求或现行实现权威。

## 架构正文（`doc/架构/`）

| 文件 | 回答什么 | 权威性 |
|---|---|---|
| [架构与运行.md](./架构/架构与运行.md) | 当前命令路由、tool 契约、数据通道和验证方式 | 当前实现权威 |

## 规格正文（`doc/规格/`）

| 文件 | 回答什么 | 权威性 |
|---|---|---|
| [产品定位与原则.md](./规格/产品定位与原则.md) | 项目定位、体验与职责边界 | 长期有效权威 |
| [路线图.md](./规格/路线图.md) | 版本维度编排与后续候选 | 路线图唯一权威 |

## 决策与术语

- [决策档案/README.md](./决策档案/README.md)：ADR 索引。修订以「后记」追加，不改写原文。
- [术语表.md](./术语表.md)：项目特有术语定义。

## 证据与历史（`doc/references/`）

只保存来源、验证记录与历史阶段，不维护第二份现行正文：

| 文件 | 内容 |
|---|---|
| [v0.5.0-列表阅读与批量删除确认.md](./references/v0.5.0-列表阅读与批量删除确认.md) | v0.5.0 的历史实施方案与验收记录 |

## 维护规则

- 机制变化 → 更新 `doc/架构/` 对应正文；契约与产品规则变化 → 更新 `doc/规格/`；难逆转决策 → 新增 ADR 并同步索引；版本历史 → 根 `CHANGELOG.md`。
- 实现细节以 `index.ts` 为准，用户可感知的说明以根 `README.md` 与 `README-zh.md` 为准，测试脚本说明以 `scripts/README.md` 为准。
- 决策档案中的实测补充段落属于当时的验证记录，不改变决策结论。
- 未来出现外部能力事实或过时方案时，再惰性创建对应目录。
- `README.md`（英文默认）与 `README-zh.md`（中文）需在同一次提交中同步；日常 changelog 在本仓用中文写入 `../CHANGELOG-zh.md`，英文 `../CHANGELOG.md` 发布时按版本同步更新，只记用户可感知事实；两份 README 与两份 changelog 都随 npm 包发布。
