# CAPABILITY_DOMAINS｜12 个 L6 AI 系统能力域

这 12 个能力域是完整能力地图，不是按顺序背完的课程表。Roadmap 会根据前置依赖、当前证据和真实项目，以螺旋方式穿越这些能力域。

企业级能力不仅看功能是否完成，还要同时参考：

- `QUALITY_ATTRIBUTE_MATRIX.md`：系统质量是否达标。
- `ENTERPRISE_DELIVERY_MATURITY.md`：系统处于 Demo、可维护、可运营还是企业级。
- `ACTION_CAPABILITY_MATRIX.md`：用户是否能完成真实系统动作。

## 1. 业务、产品与 AI 交互诊断

判断问题是否值得用 AI、应该做到 AI Product 的哪一层、谁是用户、价值闭环是什么。能够访谈利益相关者，区分真实需求与表面需求，定义功能需求、非功能需求、验收标准、AI 不确定性展示、引用、纠错、人工确认和运营反馈。

## 2. AI 解决方案与系统架构

理解入口、上下文、工具、数据、模型、工作流、Agent、评估、安全、运行和交付之间的关系。能够定义系统边界、模块边界、集成方式、多租户策略和架构权衡，使用 ADR 记录 Build vs Buy、单体 vs 服务化、同步 vs 异步等关键决策。

## 3. 计算机与软件工程基础

理解 Python、终端、进程、内存、文件系统、网络、前端、后端、Git、包与依赖、配置、环境变量、代码结构、类型、异常、测试、文档、重构和代码审查。能够使用 AI 编码，但不把生成代码当作已验收结果。

## 4. API / Tool Use / 外部系统连接

让 AI 安全、稳定地连接外部世界。包括 HTTP、REST、JSON、schema、认证、接口契约、版本管理、超时、重试、退避、幂等、限流、权限、人工确认、日志以及 MCP 等标准化工具连接方式。

## 5. 数据流、数据库与状态管理

理解数据从哪里来、到哪里去，如何存储、更新、查询、迁移和恢复。包括关系型数据库、SQL、schema、索引、事务、一致性、缓存、队列、临时状态、长期记录、数据质量、血缘、去重和租户隔离。

## 6. Model / Prompt / Structured Output

理解 Token、Context Window、Embedding、Temperature、模型能力边界、system/developer/user message、Prompt、结构化输出和 JSON Schema。能够进行模型选择、路由、fallback、版本管理，以及质量、延迟和成本权衡。

## 7. RAG / Knowledge System / Context Engineering

理解文档处理、chunking、embedding、索引、检索、查询改写、reranking、上下文加载、权限过滤、引用、知识更新、长期记忆和失败诊断。能够评估检索质量与回答忠实度，而不是只完成向量库 Demo。

## 8. Workflow Orchestration / 任务编排

理解顺序、分支、并行、循环、状态机、异步任务、人工确认、超时、重试、补偿、回滚和任务恢复。能够判断固定 Workflow 是否比 Agent 更稳定，必要时使用 LangGraph、n8n 等框架实现。

## 9. Agentic System / 多 Agent / Human-in-the-loop

理解 agent loop、planning、工具路由、记忆、多 Agent 分工、预算、停止条件、人类介入点、故障隔离和自主边界。将“自成长”设计为有评估、审批、版本和回滚的受控演进，而不是允许系统任意修改自己。

## 10. AI Runtime / Harness / Platform / Production Reliability

理解 Codex、OpenClaw、LangGraph、AutoGen 等 Harness 或 Framework 如何管理会话、工具、权限和子任务，同时掌握 Docker、环境、CI/CD、云端运行、并发、缓存、队列、服务降级、熔断、高可用、备份恢复和容量规划等生产运行基础。

## 11. Eval / Observability / Performance / Cost / Failure Diagnosis

设计离线与在线评估、测试集、错误分类、日志、trace、metrics、回归测试、质量监控、延迟预算、Token 与工具成本、SLO 和事故诊断。能够判断模型、Prompt、检索、工具或系统升级是否导致质量退化。

## 12. Security / Guardrails / Governance / Enterprise Delivery

设计认证、授权、RBAC、最小权限、租户隔离、密钥管理、加密、审计、数据生命周期、PII 保护、Prompt Injection 与 Tool Injection 防护、审批、灰度、回滚、培训、运营、组织变更和责任边界，能够把系统安全地交付给企业长期使用。
