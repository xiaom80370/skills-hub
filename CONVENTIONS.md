# 格式文件：Skill 应该写成什么样

本文件只规定**格式**（改成什么样）。库是什么、怎么收录和维护，见 `AGENTS.md`。
新建 skill 时复制 `_meta/_template/` 到 `skills/<name>/` 再填写。

## 1. 命名

- 文件夹名 = `name`：小写字母、数字、连字符，如 `write-weekly-report`。
- 用“动词-对象”形式，要具体；避免 `helper`、`utils`、`misc`。

## 2. 目录结构

```
skills/<name>/
├── SKILL.md       # 必需
├── references/    # 可选：长文档、模板、示例
└── scripts/       # 可选：脚本
```

## 3. SKILL.md

```markdown
---
name: write-weekly-report
description: 当用户要求写周报、汇总本周工作时使用。说明做什么 + 何时触发。
status: draft         # draft | stable
updated: 2026-12-17   # YYYY-MM-DD
---

# 标题

## 适用场景
## 输入 / 前置条件
## 步骤
## 输出格式
## 注意事项
## 完成自检
```

- frontmatter 必填：`name`、`description`；建议同时写 `status`、`updated`。
- `description`：一到两句话，写清**做什么**和**何时用**，含触发关键词。
- 正文用祈使句，步骤编号，让无上下文的 agent 能直接执行。
- 控制在约 300 行内；更长的拆到 `references/`，并写明“何时读哪个文件”。
- 引用本 skill 的文件一律用相对路径。
- 用能力描述（“读取文件”“运行命令”），不写某个 agent 的专有工具名。
- 不写入密钥、密码、隐私信息。

## 4. INDEX.md

按主题分组，一行一个 skill，描述与 `description` 一致（可略缩）：

```markdown
# Skill 索引

## 写作
- `write-weekly-report` — 当用户要求写周报时使用，按固定模板汇总本周工作。
```

分类用分组标题，不用嵌套文件夹。

## 5. _meta/CHANGELOG.md

每行一条，新的在上，字段用 ` | ` 分隔：

```
日期 | 动作 | skill 名 | 说明
2026-12-17 | add | write-weekly-report | 初次创建
```

动作取值：`add` / `update` / `rename` / `archive` / `restore`。一次批量改动可每个 skill 一行。

## 6. _meta/FEEDBACK.md

每行一条，字段用 ` | ` 分隔，新的在上：

```
日期 | skill 名 | 问题 | 改进建议 | 状态
2026-12-18 | research-video-references | 搜索结果偏产品展示 | 第三步增加“先排除产品展示”的关键词 | open
```

状态取值：`open`（待用户确认）/ `done`（已采纳并修改）/ `rejected`（用户否决）。

## 7. 指向文件（兼容其他 agent）

只认 `CLAUDE.md`、`GEMINI.md` 等的 agent，放一个仅含一句话的文件：

```
请读取同目录下的 AGENTS.md。
```
