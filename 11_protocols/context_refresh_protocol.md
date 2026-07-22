# context_refresh_protocol｜上下文刷新协议

当 thread 过长或开启新 thread 时，通过文件恢复上下文，而不是依赖聊天历史。

默认学习节奏是一课一个 thread。用户开始新课时，只需要在新 thread 中说：

```text
开始下一课。
```

Codex 不应要求用户使用 `/new` 作为学习系统命令。

## 必须读取

- 根 `AGENTS.md`
- `00_system/CONTEXT_LOADING_RULES.md`
- `00_system/OPERATING_LOOP.md`
- `11_protocols/onboarding_protocol.md`
- `01_memory/learner_profile.md`
- `01_memory/teaching_preferences.md`
- `01_memory/known_knowledge.md`
- `01_memory/weak_spots.md`
- `02_roadmap/ROADMAP.md`
- `02_roadmap/COMPETENCY_MATRIX.md`
- `02_roadmap/ASSESSMENT_MODEL.md`
- `02_roadmap/ENTERPRISE_DELIVERY_MATURITY.md`
- `02_roadmap/QUALITY_ATTRIBUTE_MATRIX.md`
- `02_roadmap/PROJECT_QUALITY_LADDER.md`
- `03_curriculum/CURRICULUM_SYLLABUS.md`
- 最近相关 `07_reviews/`
- `01_memory/candidate_updates.md`
- `06_training_ground/current/README.md`

## 输出

刷新后应说明：

- 上一课是否已完成；如果未完成，说明缺什么。
- 当前学习阶段。
- 当前下一课。
- 最近证据和薄弱点。
- 是否有待确认的候选更新。
- 当前训练场状态：是否有未收口任务、是否需要归档/清理确认。
- 当前模块备课状态、目标质量阶梯、相关质量属性与项目成熟度。
