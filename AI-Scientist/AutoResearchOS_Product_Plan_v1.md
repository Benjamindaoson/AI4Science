# AutoResearch OS — 产品方案 V1.0

**目标**：为追求 NeurIPS / ICLR / ICML / CVPR 等顶会的 AI 研究者，提供从研究方向到证据充分、可复现、符合会议规则的投稿候选稿件的自主科研工作台。

**产品原则**：事前发现风险；证据优先于自我打分；小规模试验优先于昂贵训练；可停止、可恢复、可审计；不承诺录用。

## 1. 产品定位与用户

- 定位：Autonomous Research Agent / Research Operating System，核心不是 AI 论文写手，而是科学研究决策与自动实验系统。
- 第一目标用户：个人 AI 研究者、小型 Agent / LLM 算法团队，以及希望提高研究产出质量的企业实验室。
- 首个技术垂直领域：Agent / LLM 算法研究；不把 World Models 或机器人作为强制入口。
- 用户输入：研究方向、目标会议、论文与代码（可选）、数据/算力约束、截止日期、研究质量门槛。
- 用户输出：可核验的新颖性对照、候选研究问题、可证伪假设、实验合同、完整运行证据、论文候选稿、投稿前风险报告。

## 2. 产品能力架构

### A. Research Discovery（借鉴 ScientistTwo，优先自研）
- 动态文献检索：OpenReview、arXiv、会议官方录用清单、Semantic Scholar/OpenAlex（按各源许可与限频使用）。
- 研究差异矩阵：逐项比较任务定义、机制、假设、监督信号、实验协议、评价指标。
- 多候选假设生成；每条假设记录支持证据、竞争解释、已知反例、证伪实验和未覆盖风险。
- 不允许仅凭向量相似度或 LLM 主观评分宣称“创新性成立”。

### B. Research Director（产品核心自研）
- 事前对抗性审查：Novelty、Methodology、Evaluation、Reproducibility、Venue Fit 独立审查。
- Research Decision Gate：GO / REVISE / STOP / UNKNOWN（证据不足时必须 UNKNOWN）。
- 输出每项判断的引用、实验或可复现事实；冲突审查意见必须处理。
- 人类审批：新增付费资源、大规模训练、外部发布和最终投稿。

### C. Research Execution（阶段一接入 Sakana AI-Scientist-v3）
- 外部框架作为可更换执行器，不侵入其核心算法。
- 研究尝试、实验、基线、消融、独立最终评价、分析、稿件生成。
- 每次运行关联代码提交、依赖锁、配置、数据版本、随机种子、指标、预算和日志。

### D. Research Operations（借鉴 Locus，逐步自研）
- 长任务编排：排队、执行、暂停、恢复、取消、失败重试，及异步状态持久化。
- 成本控制：每项目资源软预算 + 提供商层真实花费上限/配额 + 人工授权闸门。记录 LLM token、GPU 小时、存储和运行时间，不能把估算费用当真实账单。
- 科研记忆：已验证结论、负结果、失效假设、模型/数据条件、重复研究去重。

### E. Evidence & Submission
- Claim–Evidence 图谱：论文主张必须关联到独立实验或可信引用；缺证据不能当作已证实。
- 复现审计、方法-代码一致性、引用检查、数据泄漏与评估污染风险检查。
- 模拟审稿只作为风险发现器，不等价于真实接收概率。
- 会议具体 AI 使用、作者责任、数据和伦理政策以投稿时官方规定为准。

## 3. 关键数据模型

`ResearchProject` → `ResearchQuestion` → `Hypothesis` → `ExperimentContract` → `ExperimentRun` → `Evidence` → `Claim` → `ReviewIssue` → `Decision` → `Manuscript`。

每个对象至少保存 `id`, `status`, `created_at`, `revision`, `source_refs`, `assumptions`, `confidence_notes`；ExperimentRun 保存 `git_sha`, `command`, `environment`, `seed`, `dataset_hash`, `metrics`, `logs`, `cost_events`。禁止从未执行的配置生成“已通过”的指标。

## 4. 科研投资关卡

| 关卡 | 通过条件 | 未满足时行为 |
| --- | --- | --- |
| G0 问题发现 | 研究问题与应用价值明确，已有工作的关键缺口可检索 | 继续文献探索或停止 |
| G1 创新性预审 | 核心差异有可核验对照，不是标题或表述创新 | REVISE / UNKNOWN |
| G2 实验合同 | 基线、任务、指标、消融、证伪标准、统计计划明确 | 不允许大规模训练 |
| G3 低成本验证 | 小规模实验符合先验成功判据，且有重复/独立证据 | 优化、转换路线或 STOP |
| G4 扩展研究 | 独立复现、多种子、强基线、消融支持主张 | 不允许标记为论文已验证 |
| G5 投稿前审计 | 引用、主张-证据、可复现性、会议规则、人类最终审核 | 不提交 |

## 5. 分阶段交付

| 阶段 | 交付 | 验收 |
| --- | --- | --- |
| P0 基座验证（现在） | Docker + Codex + Sakana v3 的 CPU 单轮冒烟测试 | 有真实 agent 尝试、评估器记录、成本/日志与结论 |
| P1 Research Preflight | 文献检索 + 新颖性矩阵 + 五类独立审查 + Go/No-Go | 历史盲测与专家审查一致性，而非自己给自己打分 |
| P2 研究实验系统 | 自定义 Agent 算法任务，实验合同 + Sakana 执行器 | 实际可复现改进与真实负结果，预算遵守 |
| P3 长程科研 | 状态恢复、记忆与资源管理、跨任务迁移 | 长时任务在中断、失败、预算变动下仍能可靠运作 |
| P4 投稿工程 | 论文证据审计、模拟审稿、会议模板与披露清单 | 生成可供作者独立审核的投稿候选材料 |

## 6. 核心衡量指标

- Preflight 致命问题召回率与误报率（独立历史回放，防止未来信息泄漏）
- 首次大规模训练前的风险发现率
- 每条经验证的科学主张所需人力与计算成本
- 独立复现实验成功率与证据链完整率
- 预算越界次数、取消/恢复成功率
- 新研究任务上的改进质量（而非生成 Idea 数量）
- 真实投稿结果用于长期验证，不以模拟审稿“录用率”代替。

## 7. 第一阶段边界

**只选择 Sakana v3。** 不接入 ScientistTwo / Locus，不开发 UI，不提交论文，不训练 GPU，不修改上游算法。先做基础环境、容器安全检查、官方 circpack CPU 冒烟测试，再评估是否值得进入 P1。

**上游仓库**：https://github.com/SakanaAI/AI-Scientist-v3（Apache-2.0，具体依赖和模型服务条款需另审）。

**重要安全说明**：该框架使用高权限的 Headless coding agents；首次只在可信的隔离 Docker 环境和独立测试仓库运行，不挂载私人文件或敏感研究目录，不提交 API keys，外部资料只用于非执行性检索。

**P0 完成定义**：必须提供 `git SHA`、环境诊断、实际执行命令、运行退出码、实验日志、生成代码/评估结果、成本台账或“未报告”说明、真实结论。如果只完成安装但未调用 Agent 和评估器，标记为 `ENV_READY`，不得宣称 `END_TO_END_PASS`。
