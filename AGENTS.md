# Skills Hub 规则文件

读完本文件，你应该知道这个库是什么、结构、怎么用、怎么收录、怎么维护。
分工：本文件是**规则**；`CONVENTIONS.md` 是**格式**（skill、INDEX、CHANGELOG、FEEDBACK 怎么写），新建或修改前必读。

## 1. 这是什么

用户的个人 skill 库（`D:\skills-hub`），不绑定任何 agent，全是 Markdown。用户会换不同 agent 做任务，skill 用来固定做法、规则和格式。
用户可能只发给你某个 skill 或本文件，整理、分类、维护由你负责。

## 2. 结构

```
AGENTS.md       规则（本文件）
CONVENTIONS.md  格式
INDEX.md        目录：一行一个 skill，按主题分组
_inbox/         用户丢新 skill 草稿的收件箱，入库后清空
skills/<name>/  每个 skill 一个文件夹（SKILL.md，可选 references/ scripts/）
_meta/          库的维护文件：
  CHANGELOG.md    改动日志
  FEEDBACK.md     使用反馈
  _template/      新建模板
  _archive/       废弃 skill，不直接删
```

## 3. 使用 skill

1. 先读 `INDEX.md` 选 skill。没命中时，扫描 `skills/*/SKILL.md` 的 frontmatter 再判断。不得因为 INDEX 没写就认定 skill 不存在；若发现漏登记，补进 INDEX 并告知用户。
2. 读命中的 `SKILL.md`，按其步骤执行；`references/`、`scripts/` 仅在 SKILL.md 要求时才读或运行。
3. 没有合适 skill 就正常完成任务。仅当该任务有复用价值、需要固定做法时，结束时才问用户是否沉淀成新 skill（一次性任务和闲聊不问）。不得强行套用不适用的 skill。

## 4. 冲突与能力限制

- 用户当前明确的要求，优先于 skill 里的默认规则。
- 多个 skill 冲突时，不得擅自选择或合并；先判断是否影响执行，影响则问用户。
- 当前 agent 缺少所需工具或权限时，说明限制，不得假装执行。

## 5. 使用反馈

- 使用中发现 skill 的问题（没理解需求、结果不符、某方法常失效等），按 `CONVENTIONS.md` 格式记入 `_meta/FEEDBACK.md`：写具体问题和改进建议。
- 未经用户确认，不得根据反馈自动修改 skill。
- 无法写入库（只拿到单个 skill、不知道库路径）时，按格式输出反馈条目，供用户自行记录。

## 6. 收录新 skill

用户发来 skill 时，先审查再入库，不得直接丢进 `skills/`：

1. **审查**：有完整 frontmatter；结构清楚、步骤可直接执行；单一职责；不写死某个 agent 的工具名；无密钥和隐私信息。
2. **查重**：对照 `INDEX.md`。重叠或同名时问用户，不得擅自合并或覆盖。
3. **定位**：按 `CONVENTIONS.md` 命名（中文或不规范名改成规范英文名），放入 `skills/<name>/SKILL.md`，在 INDEX 选分组。
4. **修正**：补全 frontmatter，新入库默认 `status: draft`。不得悄悄改写 skill 的语义，改了要告知用户。
5. **登记**：更新 `INDEX.md`、`_meta/CHANGELOG.md`。
6. **汇报**：收录位置、改动、待决事项。

## 7. 更新技能库（批量）

用户说“更新一下技能库”时，按 4 步执行：

1. **发现变更**：扫描 `_inbox/` 全部文件；用 `git status` / `git diff` 找出 `skills/` 中新增、修改、删除的文件（无 git 时，对比 `skills/` 与 `INDEX.md`）。
2. **批量查重与审查**：本批 skill 既与现有 `INDEX.md` 对比，也与本批彼此对比；检查命名、格式、隐私、是否超 300 行、职责是否重叠。
3. **按风险分层处理**：
   - **直接执行，做完汇报，不逐条打断**：无歧义的草稿按规范命名迁入 `skills/<name>/SKILL.md`；补全 frontmatter（`status: draft` + `updated`）；统一 LF；更新 `INDEX.md` 和 `_meta/CHANGELOG.md`；清理已入库的 `_inbox/` 文件。
   - **先列方案，经用户确认再动**：重名或职责重叠（合并/拆分）；超 300 行需拆到 `references/`；改动会改变用户所写的核心语义；检测到用户在 `skills/` 里删了文件（确认是归档还是误删）。
4. **汇报**：本次新增/更新了什么；待确认的去重或格式建议；提醒用户查看 `git diff` 后自行 commit。

单个 skill 收录同样按第 6 节处理。

## 8. 维护

- 修改 skill：先读现有内容，改后更新 `updated`、`INDEX.md`、`_meta/CHANGELOG.md`。
- `status` 升为 `stable` 须用户同意。
- 合并、拆分、重命名、批量重构：先说明方案，经用户同意再做。
- 废弃：`status` 改为 `deprecated`，移到 `_meta/_archive/`，从 INDEX 移除，记 `_meta/CHANGELOG.md`；不直接删。恢复：移回 `skills/`，`status` 改为 `draft`，补回 INDEX，记 `restore`。
- 版本控制：库是 Git 仓库。每次改动对应一条清晰的变更；不自动 commit、不自动 push，是否提交由用户决定。
- 使用方式：当前是手动挂载的个人库，由用户把库路径或 skill 发给你；不假设你能被自动加载。
- 用户要求“整理”时：检查 INDEX 与文件夹是否一致、有无重叠、长期 `draft`、待处理的反馈，给出建议，经同意后执行。
- 去重判断：触发场景高度重合且目标一致 → 建议合并，说明保留哪个、吸收什么；同一领域但阶段不同（如“找参考”与“写分镜”）→ 不合并，建议在各自“适用场景”里写明不适用的情形来划清边界。
- 顺手提醒：发现 `_meta/FEEDBACK.md` 有 `open` 项，或有稳定使用的长期 `draft`，主动问用户是否处理或升为 `stable`。
- 去重、合并、改动语义、提交（commit）的决定权在用户；你只给建议。
- 只改与当前任务相关的内容；不确定就问；不写入密钥和隐私。

## 9. 修改/收录完成自检（仅在新增、修改、归档 skill 时执行；只是使用 skill 时不需要）

- [ ] frontmatter 完整，`name` 与文件夹名一致
- [ ] INDEX 与 `skills/` 一致
- [ ] CHANGELOG 已记录
- [ ] 已向用户汇报改动和待决事项
