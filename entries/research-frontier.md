# Harness Research Frontier

2026 年，Harness 不再只是 evaluation runner，而本身成为**被优化和被评测的对象**。
本页收录 runtime harness、automatic harness evolution、held-out harness evaluation
以及 harness 安全与完整性相关工作。

收录标准比工程项目宽松（`maturity: emerging` 可接受），
但必须给出原始论文链接。

---

## runtime-harness

### Life-Harness

- Paper: <https://arxiv.org/abs/2605.22166>

Runtime harness adaptation for frozen LLM agents。
不改模型，而改「模型与环境之间的 interface/harness」本身：
从训练轨迹中总结 environment contract、procedural skill、
action realization 与 trajectory regulation 相关干预，
并在 held-out evaluation 时**冻结** Harness。

**价值**：论证了 prompts、tools、memory、control flow、action realization 等
模型外部系统可以作为独立的优化对象。

---

## harness-evaluation

### Rethinking the Evaluation of Harness Evolution for Agents

- Paper: <https://arxiv.org/abs/2607.12227>

对 harness evolution 的预算公平性与同 benchmark 过拟合问题提出系统质疑。

**核心警告**：如果 Harness 使用 public test cases 反复演化，
再在同一 test set 报最终成绩，那么提升可能来自额外搜索预算或直接过拟合。
在匹配 feedback / inference budget 并加入 held-out task 后，
自动 harness evolution 并不总能超过简单的 test-time scaling，
而且 generalization 可能有限。

**由此产生的评测规范**：held-out task、固定计算预算、完整运行轨迹。

---

## harness-generation

### HarnessDev

- Paper: <https://arxiv.org/abs/2609.01437>

把「创建、演化可执行 Harness」本身作为 benchmark，
将评测单位从最终答案提升到**可运行基础设施**。

---

## harness-evolution

### HarnessCompass

- Paper: <https://arxiv.org/abs/2608.01918>

探索约束式、component-wise 的 automatic harness evolution，
并强调向 held-out task / 不同模型的 transfer。

---

## robot-harness

### RoboEvo²

- Paper: <https://arxiv.org/abs/2611.34675>
- First author: Chenzhi Liu
- Corresponding author: Xiaojuan Qi
- Affiliation: The Chinese University of Hong Kong, Shenzhen; City University of Hong Kong; The University of Hong Kong; Zhejiang University; Southern University of Science and Technology

通过 harness 与 VLA policy 的共同演化，把开放式推理中发现的技能沉淀为高效控制策略，
并在固定计算预算下递归改进机器人执行能力。

### RoboHarness-RL

- Paper: <https://arxiv.org/abs/2611.32016>
- First author: Liyang Li
- Corresponding author: Chunhua Shen
- Affiliation: Zhejiang University; State Key Lab of CAD & CG

用监督微调和多轮强化学习提升紧凑开源 VLM 的工具调用能力，
让其在机器人 harness 中完成 perception、planning 与 control。

### Embo-Harness

- Paper: <https://arxiv.org/abs/2611.31201>
- First author: Xiao-Ming Wu
- Corresponding author: Chen Change Loy
- Affiliation: Nanyang Technological University; ACE Robotics; SenseTime Research; Xiamen University; Lenovo Robotics Lab; University of Connecticut

系统分析 frontier multimodal model 直接作为 policy 时的机器人 harness 组件、
感知、记忆、工具与闭环控制设计。

### Embodied-Harness

- Paper: <https://arxiv.org/abs/2611.27689>
- First author: Zhenxuan Fan
- Corresponding author: Wenqiao Zhang
- Affiliation: Zhejiang University; Huazhong University of Science and Technology

通过 Actor 与 Reflector 双 Agent 在不更新模型参数的情况下改进执行 harness，
将失败归因和执行证据转化为可复用操作流程。

### CRAFT

- Paper: <https://arxiv.org/abs/2611.19952>
- First author: Peng Zhang
- Corresponding author: -
- Affiliation: Australian National University

研究人类纠正的作用范围，区分单次情境约束与长期泛化规则，
并在不重训机器人技能的情况下进行 scope-aware adaptation。

---

## navigation-harness

### NavRSI

- Paper: <https://arxiv.org/abs/2611.27499>
- First author: Guangzhao Dai
- Corresponding author: Bin Zhu
- Affiliation: Singapore Management University; Renmin University of China; Fudan University; Nanjing University of Science and Technology

围绕冻结 LLM 的视觉语言导航 harness 进行递归自我改进，
从闭环经验中优化工具、记忆、Agent 角色和交互策略。

---

## runtime-harness

### ANCHOR

- Paper: <https://arxiv.org/abs/2612.02981>
- First author: Aathman Tharmasanthiran
- Corresponding author: -
- Affiliation: Cisco Systems, Inc.; Purdue University

将任务状态、视觉 grounding 和不可逆动作控制拆出基础模型上下文，
作为零样本导航与移动操作的 executive runtime harness。

### LoopVLN

- Paper: <https://arxiv.org/abs/2612.08956>
- First author: Ning Yang
- Corresponding author: Yan Huang
- Affiliation: Nanjing University; Institute of Automation, Chinese Academy of Sciences; University of the Chinese Academy of Sciences; Beihang University; FiveAges

用高层 reasoning 与本地 VLA 执行两个闭环组成双脑 harness，
减少局部动作对昂贵基础模型的频繁调用。

### Genie Master-Harness

- Paper: <https://arxiv.org/abs/2612.06958>
- First author: JianHeng Song
- Corresponding author: -
- Affiliation: -

提出可扩展、双向的 Embodied Execution Protocol（EEP），把能力调用、策略引导、物理反馈
与任务连续性收在同一接口层；并用保留的任务状态与异步反思、记忆支撑多机器人长期任务的
协调、评估与恢复。

---

## harness-evolution

### Robota-RSI

- Paper: <https://arxiv.org/abs/2612.13193>
- First author: Yunze Liu
- Corresponding author: Han Cai
- Affiliation: NVIDIA

在权重冻结的条件下，通过执行反馈让 coding agents 修订 harness 指令和工具，
并统一 harness 的预训练、技能固化和后训练。

### Thinker-RSI

- Paper: <https://arxiv.org/abs/2612.18668>
- First author: Peng Gao
- Corresponding author: -
- Affiliation: Thinker Team, UBTECH

在 reasoning agent（S2）、异构技能库（S1）与实时控制系统（S0）三系统结构之上，
用 Harness RSI 与 Policy RSI 构成双环递归自我改进，让执行经验分别回流到
任务策略与技能编排，以及底层的 VLA / world-action 模型。

### Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement

- Paper: <https://arxiv.org/abs/2612.05648>
- First author: Sida He
- Corresponding author: Qi Tian
- Affiliation: Huawei Inc., China

把「一次执行为什么失败」拆成描述、组织、归因、核验四个阶段：先按时序保留可见物理事件，
再将其与任务进度及 planner 决策对齐，最后对照原始证据修正报告中的错误与遗漏；
产出的结构化诊断作为 harness 级 RSI 的反馈入口。

---

## Harness Evolution 评测 checklist

提交此类工作时，请在 PR 中回答：

- [ ] 是否使用 held-out evaluation？
- [ ] 搜索集和测试集是否分离？
- [ ] 是否报告 Harness evolution token budget？
- [ ] 是否与相同 inference budget 的 test-time scaling 比较？
- [ ] 是否在不同模型上测试 transfer？
- [ ] 是否记录 Harness modification history？

---

## 待跟踪方向：Harness Integrity / Tampering

随着 agent 可以编辑自己的 prompts、tools、policy 和 evaluator，
必须区分**真正的能力提升**与：

```
修改评分器
修改权限约束
泄漏测试信息
隐藏失败轨迹
扩大未经报告的 compute budget
```

这一问题已被称为 *harness tampering*，很可能成为 Harness 工程
与安全评测的新子领域。相关工作欢迎提交到本页。
