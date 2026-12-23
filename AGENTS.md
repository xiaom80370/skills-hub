# Skills Hub 规则文件

这是用户的个人 skill 库（即本文件所在目录），不绑定任何 agent，全是 Markdown。用户会换不同 agent 做任务，skill 用来固定做法、规则和格式。
本文件是**规则**；`CONVENTIONS.md` 是**格式**，写或改 skill 前必读。
远程读取（网页端/手机端无本地文件时）：文中相对路径都拼在 `https://raw.githubusercontent.com/xiaom80370/skills-hub/master/` 后面，例如 `.../master/INDEX.md`。

## 1. 结构

```
AGENTS.md       规则（本文件）
CONVENTIONS.md  格式
INDEX.md        目录：一行一个 skill，按主题分组
_inbox/         用户丢新 skill 草稿的地方，入库后清理
skills/<name>/  每个 skill 一个文件夹（SKILL.md，可选 references/ scripts/）
_meta/
  CHANGELOG.md  改动日志
  FEEDBACK.md   使用反馈
  _template/    新建模板
  _archive/     废弃的 skill
```

## 2. 使用 skill（默认只读）

1. 联网且本地工作区干净时，可先 `git pull --ff-only` 同步其他设备的最新 skill（拉取失败则直接读本地）。读 `INDEX.md` 选 skill；没命中再扫描 `skills/*/SKILL.md` 的 frontmatter。INDEX 没写不代表不存在。
2. 读命中的 `SKILL.md` 并按步骤执行；`references/`、`scripts/` 仅在 SKILL.md 要求时使用。
3. 冲突处理：用户当前明确的要求优先于 skill 默认规则；多个 skill 冲突且影响执行时问用户；缺少所需工具或权限时如实说明，不得假装执行。
4. 禁止乱翻本机磁盘：使用任何 skill 时，**只读取用户明确提供的文件或目录，严禁自行扫描本机 C/D/E 等全盘或无关目录查找图片、资料或文档**；缺资料直接一句话问用户。
5. 不强行套用不适用的 skill。任务有复用价值时，结束后可问用户是否沉淀成新 skill。
6. 只是使用 skill 时**不修改库**。发现 skill 有问题或 INDEX 漏登记，告诉用户，并按 `CONVENTIONS.md` 格式给出反馈条目（能写入时记入 `_meta/FEEDBACK.md`）。

## 3. 收录与更新（用户要求时才做）

触发：用户发来新 skill，或说“更新一下技能库”。

1. **同步与发现变更**：先检查 `git status`，若远端有更新则先 `git pull` 同步其他设备改动（保留本地未提交变更；如遇合并冲突暂停并请用户确认，不强行覆盖）；再盘点新 skill、`_inbox/` 全部文件，以及 `git status` / `git diff` 显示的 `skills/` 中新增、修改、删除的文件。
2. **审查**：frontmatter 完整；步骤可直接执行；单一职责；不写死某个 agent 的工具名；不超过约 300 行；**公开库隐私审查**（本库为公开仓库，必查无 API Key/密码/Token、无真实姓名/联系方式/账号、无客户或商业机密、无未脱敏的私人路径或样本；若发现疑似私人/敏感信息，先暂停入库与推送，提示用户脱敏或确认）。
3. **查重**：与 `INDEX.md` 对比，也与本批彼此对比。
   - 触发场景高度重合且目标一致 → 建议合并，说明保留哪个、吸收什么。
   - 同一领域但阶段不同（如“找参考”与“写分镜”）→ 不合并，在各自“适用场景”写明边界。
4. **处理**：按下方权限表执行；通过审查且无敏感信息后，直接执行 `git commit` 与 `git push`。
5. **汇报**：新增/更新了什么、隐私审查结果、提交状态及待确认事项。

## 4. 权限：直接做 vs 先问

**直接做，做完汇报：**
- 按 `CONVENTIONS.md` 命名，迁入 `skills/<name>/SKILL.md`（中文或不规范名改为规范英文名）
- 补全 frontmatter（新入库 `status: draft`，填 `updated`），统一 LF，修正格式
- 更新 `INDEX.md`、`_meta/CHANGELOG.md`；清理已入库的 `_inbox/` 文件
- 改库前 `git pull` 同步远端（无冲突时）；确认通过隐私审查后执行 `git commit` 与 `git push`

**必须先列方案，用户确认后再做：**
- 发现疑似私人信息、密钥或商业机密（先请用户脱敏或确认，再决定是否入库/推送）
- 多设备同步出现 `git` 合并冲突
- 合并、拆分、重命名、拆到 `references/`
- 改变用户所写的核心语义（包括根据反馈修改 skill）
- 重名、职责重叠
- 用户在 `skills/` 删了文件（确认是归档还是误删）
- `status` 升为 `stable`

## 5. 维护

- 修改 skill：先同步远端并读现有内容，改后更新 `updated`、`INDEX.md`、`_meta/CHANGELOG.md`。
- 归档：移到 `_meta/_archive/`，从 INDEX 移除，记 CHANGELOG，不直接删。恢复：移回 `skills/`，`status: draft`，补回 INDEX，记 CHANGELOG。
- 所有维护改动（修改、归档、恢复）完成后，均需通过隐私审查并执行 `git commit` 与 `git push`。
- 维护时顺带提醒：`_meta/FEEDBACK.md` 有 `open` 项，或有长期稳定使用的 `draft`。
- 只改与当前任务相关的内容；不确定就问。

## 6. 改动后自检（仅在收录、修改、归档后）

- [ ] frontmatter 完整，`name` 与文件夹名一致
- [ ] 已完成公开库隐私与敏感信息审查（无密钥、账号、客户信息或私人隐私）
- [ ] INDEX 与 `skills/` 一致
- [ ] CHANGELOG 已记录
- [ ] 已执行 `git commit` 与 `git push`
- [ ] 已向用户汇报改动、隐私审查结果和待决事项
