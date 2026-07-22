# AI L6 Learning OS Template

这是一个用于长期学习和实践 AI 系统架构能力的 Codex Repo 模板。

它不是普通笔记仓库，而是一套 **固定架构目标 + 个性化起点** 的学习操作系统：

- 固定目标：帮助学习者逐步成长为 AI Product Engineer / AI Solution Architect / AI System Architect。
- 固定能力地图：12 个 AI 系统能力域、L0-L6 个人能力、D0-D6 交付成熟度、Q0-Q5 项目质量阶梯，以及课程/案例/作业/评审/复盘闭环。
- 个性化起点：学习者画像、教学偏好、当前能力等级、证据状态、学习节奏和案例偏好由 onboarding 生成。
- AI 陪练编码：允许使用 AI 和 Spec-driven Coding，通过运行、修改、验证、诊断和审查建立工程能力，不以闭卷手写代码量为标准。

## 快速开始

在 Codex App 中打开本文件夹根目录，然后说：

```text
请阅读 AGENTS.md 和 START_HERE.md，按 onboarding_protocol 初始化我的学习系统。
```

或者直接说：

```text
初始化我的学习系统。
```

初始化完成后，每节课建议使用一个新的 Codex thread，并输入：

```text
开始下一课。
```

## 关键目录

- `00_system/`：系统规则和运行机制。
- `01_memory/`：学习者个人画像和学习记忆；由 onboarding 和后续评审逐步生成。
- `02_roadmap/`：固定能力地图 + 个性化当前状态。
- `03_curriculum/`：完整 Syllabus 与按阶段细化的课程。
- `04_case_bank/`：案例素材。
- `05_assignments/`：作业。
- `06_training_ground/`：训练场。
- `07_reviews/`：评审。
- `08_thinking/`：心得和思考。
- `09_decisions/`：决策框架和记录。
- `10_portfolio/`：作品集。
- `11_protocols/`：协议。
- `12_inbox/`：原始输入。
- `.agents/skills/`：可复用工作流草稿。

## 企业级能力模型

- `02_roadmap/COMPETENCY_MATRIX.md`：学习者掌握到什么程度。
- `02_roadmap/ENTERPRISE_DELIVERY_MATURITY.md`：项目做到什么成熟度。
- `02_roadmap/QUALITY_ATTRIBUTE_MATRIX.md`：可靠性、安全、成本、可观测和交接等质量。
- `02_roadmap/PROJECT_QUALITY_LADDER.md`：不同阶段作业需要满足什么。
- `02_roadmap/PROJECT_ARCHETYPE_MAP.md`：三个递进式主项目原型。

## 共建原则

适合提交到公开模板的内容：

- 课程结构、协议、案例、作业模板、评审模板。
- onboarding 问题、能力模型、通用方法论。
- 不包含具体个人隐私的示例。

不应提交到公开模板的内容：

- 真实个人画像、作业、评审、学习笔记。
- API key、本地配置、私有项目材料。
- 未经脱敏的客户、公司或个人信息。

## 公开模板和私人 OS

推荐使用双目录/双仓库：

```text
AI L6 Learning OS Template：公开共建课程系统和模板。
My AI L6 Learning OS：私人运行学习记录和个人状态。
```

如果你直接在公开模板 checkout 中运行个人学习系统，请特别注意不要把个人化后的 `01_memory/`、作业、评审和学习笔记提交回公开模板。
