# START HERE｜AI L6 Learning OS Template 启动说明

欢迎使用 **AI L6 Learning OS Template**。

这套系统的底层目标是固定的：帮助学习者从当前基础出发，逐步成长为具备 AI 系统架构能力的 AI Builder / AI System Architect。

但每个人的起点不同，所以第一次使用时需要先做 onboarding，生成自己的：

- 学习者画像。
- 教学偏好。
- 当前能力状态。
- 初始 Roadmap。
- 第一课建议。

## 第一次使用

1. 用 Codex App 打开本文件夹根目录。
2. 开启一个新的 Codex 任务 / thread。
3. 对 Codex 说：

```text
请阅读 AGENTS.md 和 START_HERE.md，按 onboarding_protocol 初始化我的学习系统。
```

也可以直接说：

```text
初始化我的学习系统。
```

Codex 会按模块询问你的目标、基础、偏好、时间精力、案例偏好和作业档位，并生成候选个人化文件。重要个人状态会先进入候选，等你确认后再写入正式长期记忆。

## 日常使用

建议默认一节课使用一个新的 Codex 任务 / thread。开始新课时，在新 thread 中输入：

```text
开始下一课。
```

Codex 会通过文件系统恢复上下文，不依赖旧聊天历史。你不需要输入 `/new` 之类的系统命令；是否新建 thread 取决于 Codex App 界面。

常用口令：

```text
我做完作业了，请按 review_protocol 评审。
```

```text
我有一个练习灵感，请加工成案例素材包。
```

```text
请做本周复盘，并给出下周学习建议。
```

```text
请判断这次练习是否有作品集潜力。
```

## 第一课后校准

新用户完成第一课后，Codex 必须主动做一次轻复盘校准，询问：

- 教学节奏是否合适。
- 概念难度是否合适。
- 案例是否贴近。
- 作业压力是否合适。
- 教学偏好和 Roadmap 是否需要调整。

校准结果先进入候选更新，等待用户确认。
