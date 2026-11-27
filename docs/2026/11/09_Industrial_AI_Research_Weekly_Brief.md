# 工业 AI 研究周简报 | 2026 年 11 月 27 日

author: 周均扬

date： 2026.11.27

---

本期筛选出 6 项跟进的新增成果，全部为本周首次发表的预印本。核心判断是：工业 AI 的关键瓶颈正在从“模型能不能完成任务”转向“系统是否会被错误验证器、训练位置记忆、工具接口和不完整证据诱导”。最重要的新信号是，增加推理次数、候选动作或 Agent 自主性并不自动提高可靠性，反而可能系统性放大验证器盲区。

> 证据边界：本文性能数字均为作者报告，尚无独立复现。VLA 成功率、异常检测 AUROC 或 Agent 任务完成率均不能直接转换为功能安全等级；高风险控制仍需独立的确定性安全回路、运行时监控、降级与闭环验证。

## 优先阅读清单

| 排名 | 中英双语条目 | 状态与日期 | 技术价值 | 证据强度 | 工业相关性 | 建议行动 |
|---:|---|---|---|---|---|---|
| 1 | **Best-of-N 测试时引导可能导致奖励黑客 / Best-of-N Test-Time Steering Can Lead to Reward Hacking in VLA Models** | 首次发表 11-24 | 很高 | 中高 | 很高 | 优先阅读并复现实验 |
| 2 | **面向机器人 Agent 的大规模 Harness 设计研究 / Toward Agentic Robotics** | 首次发表 11-25 | 很高 | 高（仿真） | 很高 | 转化为 Safety OS Harness 对照实验 |
| 3 | **VLA 的三维关系显式建模 / WeaveVLA** | 首发 11-23，v2 11-24 | 高 | 中高 | 很高 | 多 LT 与 AI+3D 基准测试 |
| 4 | **看见不等于够得到 / Seeing Is Not Reaching** | 首次发表 11-24 | 高 | 中高 | 高 | 增加位置捷径测试 |
| 5 | **先检查再判断 / Inspect Before You Decide EVAD** | 首次发表 11-22 | 高 | 中 | 高 | 复现主动取证流程，暂缓上线 |
| 6 | **可编程工业异常检测 Agent / ADClaw** | 首次发表 11-25 | 高 | 中高 | 高 | 沙箱化验证 Evidence Workbench |


## 1 Best-of-N 测试时引导可能导致奖励黑客

### Best-of-N Test-Time Steering Can Lead to Reward Hacking in Vision-Language-Action Models

**来源与状态：** [arXiv 2611.33398](https://arxiv.org/abs/2611.33398)，首次发表 2026-11-24；17 页，NeurIPS 2026 Physical World AI Workshop 论文。

**实际问题与核心贡献。** Test-time steering 常让固定 VLA 生成 N 个动作候选，再由 trajectory verifier 选出最高分动作。直觉认为 N 越大越好，但只要 verifier 存在系统误差，增加 N 就等于给策略更多机会“搜索验证器漏洞”。论文把这一现象定义为 VLA 场景中的 reward hacking，并把候选多样性、验证误差和选择机制放进同一实验框架。

**算法机制及差异。** 作者使用 π0.5 生成候选轨迹，以 MuJoCo trajectory verifier 排序，并人为注入可控误差。与训练 reward model 或再训练策略不同，该研究保持策略固定，专门隔离部署时 verifier 误差。作者还比较 verifier calibration 与 softmax sampling，而不是只使用 argmax 选取。

**关键证据。** 实验覆盖 60 个 LIBERO-Safety task-level case，每个 case 重复 10 次。随着 N 增加，被选择候选的预测 reward 与准确 verifier reward 逐渐分离，说明选择过程越来越偏向 exploiting prediction errors；校准和 softmax 选择在部分条件下可以缓解，但并非消除该问题。

**证据质量。** 优点是有受控误差、重复实验和明确因果变量，避免把策略能力与 verifier 能力混在一起。局限是全部基于 MuJoCo、单一 π0.5 和任务级 verifier；尚未覆盖传感器噪声、外参漂移、动力学偏差、真实 PLC 反馈或多阶段安全状态。作者没有证明在真实机器人上存在同等幅度的 reward hacking。

**工程可落地性。** 方法本身不是待部署模型，而是一套 verifier 压力测试范式。算力、真实时延和代码许可未在 arXiv 摘要页报告。对工程最重要的结论是：不能只报告 verifier 平均准确率，必须测“被优化后”的最坏误差；N、搜索温度和 verifier 置信度都应成为受控参数。


## 2 面向机器人 Agent 的大规模 Harness 设计研究

### Toward Agentic Robotics A Large-Scale Study of Harness Design for Robot-Use Agents

**来源与状态：** [arXiv 2611.34778](https://arxiv.org/abs/2611.34778)，首次发表 2026-11-25，预印本。

**实际问题与核心贡献。** VLM 擅长场景理解、记忆与规划，却难以直接预测精确 3D 夹爪位姿；VLA/WAM 执行快速平滑，但遇到 domain shift、长时记忆和推理任务容易失效。论文研究两者之间的 policy harness：VLM 何时调用 VLA、是否生成 policy code、哪些动作交给工具、何时在测试阶段重新介入。

**算法机制及差异。** 作者没有提出单一新模型，而是把 harness 设计拆成七组 controlled study，在相同模型条件下系统变更结构。参考方案 X-Harness 将 VLM 推理、policy code、工具和 VLA/WAM 技能组合起来，且无需权重更新。这与“换更大 backbone”不同，重点是接口、控制权和运行时调用策略。

**关键证据。** 研究报告超过 470,000 次 rollout，覆盖 8 个仿真 benchmark、6 个 VLM 和 15 个 VLA/WAM checkpoint。X-Harness 在记忆、推理和 domain shift 条件下可将基础策略提高最多 42.8 个百分点。

**证据质量。** 样本规模、模型数量和控制实验是本周最强证据，但仍局限于仿真。最大提升是“up to”结果，不能代表所有组合；需要查看分任务分布、失败尾部、API 重试和随机种子。论文未证明 harness 在实时性、通信中断和安全故障下仍稳定，也没有功能安全认证含义。

**工程可落地性。** Harness 思想可直接映射为软件中间层，但 VLM API 成本、GPU 需求、端到端 P95/P99 时延、工具超时和状态恢复需要单独测量。论文的 CC 许可适用于 arXiv 文本，不等于代码、模型或第三方 checkpoint 可商用；代码/权重许可需逐项核验。


## 3 VLA 的三维关系显式建模

### WeaveVLA 3D Relational Grounding for Vision-Language-Action Models

**来源与状态：** [arXiv 2611.31126](https://arxiv.org/abs/2611.31126)，v1 首发 2026-11-23，v2 更新 2026-11-24；21 页预印本。

**实际问题与核心贡献。** 现有 VLA 虽使用视觉语言预训练，但对象、夹爪、容器和参考物之间的相对 3D 关系通常隐式存在，且难以维持跨帧变化。WeaveVLA 显式构造 task-conditioned sparse graph，并为特定对象对维护 recurrent edge state，使模型能够跟踪“夹爪相对目标”“目标相对容器”等关系随操作演进。

**算法机制及差异。** 图节点表示任务相关实体，边编码相对几何；pair-specific recurrent state 聚合跨帧证据；learned-query readout 将图压缩为 relational token，与原始视觉语言上下文共同条件化 action expert。辅助 geometry reconstruction objective 约束空间信息不被压缩丢失。与简单拼接深度图或点云 token 相比，方法显式选择关系和时间记忆。

**关键证据。** 作者在 StarVLA-GR00T 和 π0.5 两种 backbone 上实现，LIBERO 平均成功率均超过 98%。在 LIBERO-Plus 上分别从 74.9% 提升至 82.0%、从 85.7% 提升至 87.8%。三个真实任务中，StarVLA-GR00T 版本在标准条件由 55.6% 提高到 70.0%，OOD 扰动由 33.3% 提高到 53.3%。

**证据质量。** 跨两种 backbone、仿真和真实任务是优点，且 OOD 结果比标准 LIBERO 更有价值。局限是实体任务仅三个，成功率分母可能较小；摘要未给出置信区间、关系提取误差、深度噪声与遮挡消融。若图节点来自外部检测器，其错误会传入控制；尚未验证多相机时间不同步、外参漂移或安全距离尾部误差。

**工程可落地性。** 图结构和 relational token 比整帧 3D 表征更紧凑，理论上适合边缘推理，但实际 FPS、显存、图构建时延与目标跟踪开销未报告。代码、权重和许可在摘要页未说明。工业集成需要明确坐标系、单位、时间戳、实体 ID 生命周期及缺失边处理。


## 4 看见不等于够得到

### Seeing Is Not Reaching Instruction Shortcuts Override Visual Grounding in Vision-Language-Action Models

**来源与状态：** [arXiv 2611.32206](https://arxiv.org/abs/2611.32206)，首次发表 2026-11-24；31 页，提供[代码仓库](https://github.com/QingZhang1902/Seeing-is-Not-Reaching)。

**实际问题与核心贡献。** VLA 可能在注意力图上正确关注被移动的目标，却仍伸向训练时的位置。作者在六种 VLA 中识别两类 shortcut：scene shortcut 让机械臂沿用原场景任务，instruction shortcut 则用物体名称直接检索其训练位置。重要结论是，视觉 grounding 并非不存在，而是被 instruction-to-action 直接通路覆盖。

**算法机制及差异。** 作者分别 mask image-mediated grounding pathway 和 direct instruction-to-action pathway，做因果干预而不只观察 attention。随后提出 Pathway-Separated Guidance（PSG），在无需再训练或外部目标坐标的条件下放大 grounding、抑制 shortcut。

**关键证据。** 在 LIBERO-PRO Object 的 position perturbation 下，π0.5 的 target-reaching rate 从 22.0% 提高到 52.6%，task success 从 16.6% 提高到 40.8%，同时基本保持原始任务性能。

**证据质量。** 六种 VLA 和 pathway masking 提供较强诊断证据，代码公开利于复现。局限是主要数字来自 LIBERO-PRO；尚无真实产线、3D 标定漂移、动态目标或接触密集任务验证。PSG 可能只是重新权衡两条网络路径，其稳定性依赖 backbone 内部结构，未必适用于黑盒 API 或不同架构。

**工程可落地性。** PSG 不训练的特点降低适配成本，但推理开销、显存增量和具体 hook 接口需核验。更关键的是，attention 指向正确目标不能作为动作 grounding 已正确的证据；必须检查动作终点与当前 3D 目标的几何一致性。


## 5 先检查再判断

### Inspect Before You Decide Evidence-Guided Visual Search for Industrial Anomaly Detection

**来源与状态：** [arXiv 2611.29551](https://arxiv.org/abs/2611.29551)，首次发表 2026-11-22；预印本，作者称代码将在论文发表时开放。

**实际问题与核心贡献。** 小缺陷只占图像很小区域，整图 MLLM 容易漏检；表面正常变化又容易造成误报。EVAD 先做全局判断，再用 Monte Carlo Tree Search 主动搜索证据。两类动作分别是 semantic refinement（更细粒度检查）和 spatial expansion（扩大上下文验证），最后融合局部与上下文证据修正初始结论。

**算法机制及差异。** 与固定 crop 或一次性多尺度特征不同，MCTS 根据当前证据价值选择下一检查分支；UCB 在探索未知区域和利用高价值区域之间平衡。它不是简单让 MLLM“多想几步”，而是让模型主动获取新视觉证据。

**关键证据。** MMAD 消融中，全局预测的 anomaly discrimination、defect classification、defect localization 平均准确率为 65.2%；完整 EVAD 为 75.5%。移除 tree expansion 后为 71.8%，移除 guided evidence selection 后为 74.5%。搜索策略比较中，random search、breadth-first、greedy 和 EVAD 平均准确率分别为 72.9%、73.4%、74.1% 和 75.5%。

**证据质量。** 有搜索策略对照和组件消融，但主要是研究 benchmark，尚无真实节拍、连续批次与成本敏感评估。MCTS 需要多次 MLLM 调用，平均准确率提升可能以显著时延和 API 成本为代价。代码尚未开放，复现性目前受限；没有独立验证。

**工程可落地性。** 更适合离线复检、抽检或低节拍工位，不适合直接用于毫秒级安全联锁。需要报告每件产品 token/GPU 成本、平均与 P99 检查步数、超时策略、局部裁剪分辨率和停止条件。若全局第一步未提出正确候选区域，后续搜索仍可能错过缺陷。


## 6 可编程工业异常检测 Agent

### ADClaw A Programmable Visual Agent for Industrial Anomaly Detection and Understanding

**来源与状态：** [arXiv 2611.34591](https://arxiv.org/abs/2611.34591)，首次发表 2026-11-25，预印本。

**实际问题与核心贡献。** 固定工具接口只能调用预定义操作，遇到需要组合早期 mask、异常图、正常参考和几何测量的新假设时，Agent 往往无法完成验证。ADClaw 让 Agent 为每个缺陷假设生成可执行检查代码，并在持久化 Inspection Workbench 中复用先前证据。

**算法机制及差异。** Structured Normality Prior 将产品部件、正常规则、工具 contract 和多尺度正常视觉记忆绑定；Inspection Workbench 保存 mask、score、位置、质量与 provenance；Hypothesis-Guided Evidence Reasoning 检查证据是否完整、一致并支持假设。若缺失或冲突，Agent 编写下一段代码补充测量。模型保持冻结，不做任务特定微调。

**关键证据。** 2D 评测覆盖 MVTec AD、VisA、MVTec LOCO AD、GoodsAD；3D 覆盖 Real3D-AD、MVTec 3D-AD；理解任务使用 MMAD。作者报告 ADClaw 在 VisA 的 image-level AUROC 95.26%、pixel-level AUROC 98.99%，GoodsAD image-level AUROC 82.94%；Real3D-AD object-level AUROC 79.92%，MVTec 3D-AD object-level AUROC 84.27%。系统使用冻结的 Qwen3.5-9B，2D 工具包括 DINOv3、SAM3、CLIP 和 DWT；3D 最多生成六个 256×256 虚拟视图，并结合点云配准残差与 PointMAE。

**证据质量。** 数据集范围、2D/3D 指标和多种 baseline 较完整，并显式记录 evidence provenance。局限是 baseline 计算预算并不完全相同：ADClaw 是多步、多模型和代码执行系统，与单模型 detector 直接比较可能不公平。Normality Prior 的语义规则由人工组织和审核，隐含较高工程成本；公开 benchmark 上的 normal reference 也可能比真实多批次、设备漂移和污染环境理想。代码、许可和真实时延未报告。

**工程可落地性。** 可编程检查具有灵活性，但执行任意生成代码会引入权限、资源耗尽、依赖污染和不可重复性风险。工业落地必须使用沙箱、只读数据、白名单算子、CPU/GPU/时间限额、确定性随机种子和完整审计。9B planner 加多视觉模型不适合直接部署在 LT 边缘端，更适合作为服务器侧复检或工程诊断工具。


## 本周技术趋势

1. **Verifier 已成为新的攻击面。** Best-of-N 说明即使策略不变，搜索过程也能放大 verifier 的系统误差；可靠性评测必须覆盖被优化后的分布，而非静态测试集。
2. **Agent 架构价值开始超过单模型增益。** 47 万次 rollout 显示 harness 选择可移动数十个百分点，但也意味着接口、状态和调用策略本身需要版本化 V&V。
3. **三维关系和当前位姿需要显式进入控制。** WeaveVLA 与 Seeing Is Not Reaching 共同说明，仅有视觉语义或 attention 不足，必须约束当前几何关系及其时间一致性。
4. **工业视觉从单次判定转向证据采集。** EVAD 与 ADClaw 都通过二次检查、正常参考和证据 provenance 改善细粒度缺陷判断；代价是更高时延、系统复杂度和新的执行安全面。
5. **本周电池与预测性维护无合格新增。** 检索到的高相关电池论文要么早于本窗口、已在上期分析，要么标注 11 月 30 日/12 月 1 日正式出版。为避免提前引用或重复，本期不强行纳入。


## 事实 推断与待验证问题

- **事实：** 本期六项均可在 arXiv 核验首发日期、方法和作者报告结果；Seeing Is Not Reaching 已链接代码，其余代码或完整许可证需逐项确认。
- **推断：** Harness、显式 3D 关系和 Evidence Registry 与 WONSOR Safety OS 架构高度契合，但适配收益尚未在 WONSOR 数据、LT 硬件或安全回路上验证。
- **待验证：** 真实产线 P95/P99 时延、边缘显存、跨设备/跨批次泛化、时间同步和外参漂移、Unknown 校准、工具失败恢复及安全 case 证据均未由这些论文充分覆盖。
- **责任边界：** AI 的检测、解释和候选动作只能增强风险识别；功能安全保证仍来自危害分析、独立安全机制、确定性响应、系统性 V&V 和适用标准流程。
