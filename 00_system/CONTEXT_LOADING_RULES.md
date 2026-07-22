# CONTEXT_LOADING_RULES｜上下文加载规则

目的：避免每次任务都加载全仓库，控制上下文膨胀。Codex 应根据任务类型读取必要文件。

## 初始化学习系统

用户说“初始化我的学习系统”时，必须读取：

- `AGENTS.md`
- `START_HERE.md`
- `00_system/MEMORY_MODEL.md`
- `00_system/USER_INTERACTION_MODEL.md`
- `02_roadmap/CAPABILITY_DOMAINS.md`
- `02_roadmap/COMPETENCY_MATRIX.md`
- `02_roadmap/ROADMAP.md`
- `02_roadmap/ASSESSMENT_MODEL.md`
- `03_curriculum/CURRICULUM_SYLLABUS.md`
- `11_protocols/onboarding_protocol.md`
- `01_memory/candidate_updates.md`

然后按 `onboarding_protocol` 分模块问答，生成候选个人化文件。未经用户确认，不得把 onboarding 自述直接写入正式长期记忆或能力矩阵。

## 开始下一课

必须读取：

- `AGENTS.md`
- `00_system/USER_INTERACTION_MODEL.md`
- `01_memory/learner_profile.md`
- `01_memory/teaching_preferences.md`
- `01_memory/known_knowledge.md`
- `01_memory/weak_spots.md`
- `02_roadmap/ROADMAP.md`
- `02_roadmap/COMPETENCY_MATRIX.md`
- `02_roadmap/CAPABILITY_DOMAINS.md`
- `02_roadmap/ACTION_CAPABILITY_MATRIX.md`
- `02_roadmap/ENTERPRISE_DELIVERY_MATURITY.md`
- `02_roadmap/QUALITY_ATTRIBUTE_MATRIX.md`
- `02_roadmap/PROJECT_QUALITY_LADDER.md`
- `03_curriculum/CURRICULUM_SYLLABUS.md`
- 当前相关 `03_curriculum/` 模块
- `11_protocols/learning_protocol.md`
- `11_protocols/concept_to_action_learning_protocol.md`
- `02_roadmap/ASSESSMENT_MODEL.md`
- 最近相关 `07_reviews/`
- `01_memory/candidate_updates.md`
- `06_training_ground/current/README.md`
- 如果课程包含代码：`11_protocols/ai_assisted_coding_learning_protocol.md`

然后先说明上一课完成状态、当前下一课、待确认候选更新和训练场状态，再执行轻诊断。轻诊断只用于调整教学深度，不直接更新能力等级。

进入新的能力模块前，还必须检查当前课程、案例、实验、作业和通关证据是否满足 Syllabus 的模块备课门槛。

## 生成作业

必须读取当前课程模块、相关案例、`assignment_protocol`、`case_generation_protocol`、`ACTION_CAPABILITY_MATRIX` 和 `PROJECT_QUALITY_LADDER`。代码作业还必须读取 `ai_assisted_coding_learning_protocol`。

## 做作业 / 辅导作业

必须读取当前作业、训练场内容、`assignment_protocol`、教学偏好和目标质量阶梯。包含代码时读取 `ai_assisted_coding_learning_protocol`。

## 作业评审

必须读取当前作业、用户提交内容、`review_protocol`、`concept_to_action_learning_protocol`、能力矩阵和动词能力矩阵。

如果评审涉及能力等级变化，还必须读取：

- `02_roadmap/ASSESSMENT_MODEL.md`
- `10_portfolio/capability_evidence/`
- 如果评估具体项目：`ENTERPRISE_DELIVERY_MATURITY.md`、`QUALITY_ATTRIBUTE_MATRIX.md` 和 `PROJECT_QUALITY_LADDER.md`
- `01_memory/candidate_updates.md`

## 处理新灵感

必须读取 `12_inbox/raw_ideas/`、`case_generation_protocol` 和案例库规则。

## 周复盘

必须读取最近评审、学习负载、Roadmap、能力矩阵、项目质量阶梯、相关项目交付成熟度和路线更新协议。

## 能力升级判断

必须读取：

- `02_roadmap/COMPETENCY_MATRIX.md`
- `02_roadmap/ACTION_CAPABILITY_MATRIX.md`
- `02_roadmap/ASSESSMENT_MODEL.md`
- 最近相关 `07_reviews/`
- `10_portfolio/capability_evidence/`
- 如果能力证据来自具体项目，还需读取 `ENTERPRISE_DELIVERY_MATURITY.md` 和 `QUALITY_ATTRIBUTE_MATRIX.md`。

能力等级不能只基于一次口头回答升级，必须有作业、项目、解释能力或复盘证据。

## 原则

- 不要加载无关模块。
- 不要把历史 thread 当唯一上下文。
- 新 thread 必须通过文件恢复上下文。
- 如果上下文不够，先读取文件，不要凭空猜。
