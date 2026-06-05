# MEMORY_MODEL｜记忆模型

本系统不把所有内容都叫 memory，而是将记忆分层管理。

## 1. 工作记忆

位置：`06_training_ground/current/` 和当前 Codex thread。

含义：当前正在做的作业、代码、草稿、临时实验。

## 2. 原始记忆

位置：`12_inbox/`。

含义：用户随手输入的灵感、外部文章、聊天摘要、未经加工的资料。

## 3. 学习过程记忆

位置：`07_reviews/`、`08_thinking/`、`01_memory/insight_log.md`、`01_memory/mistake_log.md`。

含义：学习中的错误、顿悟、评审、复盘、心得和反思。

## 4. 个人画像记忆

位置：`01_memory/learner_profile.md`、`teaching_preferences.md`、`known_knowledge.md`、`weak_spots.md`。

含义：关于用户长期稳定的信息。

首次使用公开模板时，这些文件处于待 onboarding 状态。Codex 应按 `11_protocols/onboarding_protocol.md` 生成候选画像和偏好，用户确认后再写入正式个人画像记忆。

## 5. 路线状态记忆

位置：`02_roadmap/`。

含义：当前学习路径、能力等级、依赖关系、待学内容。

## 6. 资产记忆

位置：`03_curriculum/`、`04_case_bank/`、`09_decisions/`、`10_portfolio/`、`11_protocols/`。

含义：课程、案例、决策框架、作品、方法论和协议。

## 7. 记忆更新原则

普通记录可以自动生成。长期判断必须候选化。用户确认后才能写入关键长期记忆。
