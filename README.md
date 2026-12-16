<div align="center">

# ![Awesome VLA Harness](assets/banner.svg)

连接视觉语言动作模型、机器人环境与评测任务的工具和研究。

[![Validate](https://github.com/qhy991/awesome-vla-harness/actions/workflows/validate.yml/badge.svg)](https://github.com/qhy991/awesome-vla-harness/actions/workflows/validate.yml)
[![Links](https://github.com/qhy991/awesome-vla-harness/actions/workflows/links.yml/badge.svg)](https://github.com/qhy991/awesome-vla-harness/actions/workflows/links.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**[English](README_EN.md) · [运行示例](#quickstarts) · [前沿研究](#research-frontier) · [架构文档](#docs) · [参与贡献](#contributing)**

</div>

## Contents

| 任务 | 入口 |
| :--- | :--- |
| **评测机器人策略** | [VLA 评测](#core-vla-harnesses) · [仿真与基准](#benchmarks-and-simulators) |
| **准备数据和环境** | [机器人学习栈](#robotics-stacks) · [数据集示例](examples/lerobot-dataset/) |
| **评测语言模型和智能体** | [LLM 评测](#llm-evaluation-harnesses) · [Agent Harness](#agent-harnesses) |

<details>
<summary><b>收录范围、项目类型与维护状态</b></summary>

## Scope

本仓库中的 **Harness** 指模型权重之外，用于连接模型、数据、任务、
工具、机器人/仿真环境、调度、评估、监控和结果复现的基础设施。

主要覆盖：

- VLA Evaluation Harness
- LLM Evaluation Harness
- Agent / Runtime Harness
- Robotics Runtime & Data Stack
- Robot Benchmark / Simulator
- Observability / Deployment
- Harness Evolution & Research

不覆盖：单纯的模型权重发布、与执行/评测基础设施无关的论文列表、
没有可验证技术内容的产品营销页。

## Legend

- 🟢 Active：最近持续维护
- 🟡 Stable：成熟但更新频率较低
- 🟠 Maintenance：维护模式，仅建议作为参考
- 🧪 Emerging：新兴项目，API/协议可能快速变化

类型：

- `VLA-Eval`
- `LLM-Eval`
- `Agent-Harness`
- `Robot-Stack`
- `Benchmark`
- `Runtime`
- `Research`

> **动态数据说明**：Stars、fork、最近提交时间等易变字段不写进本文件，
> 由 `data/projects.yaml` 中的 `github_snapshot` 字段与 GitHub Actions 自动刷新，
> 并始终带有采样时间戳。参见 [Maturity Model](docs/maturity-model.md)。

</details>

## Core VLA Harnesses

- 🧪 [vla-evaluation-harness](https://github.com/allenai/vla-evaluation-harness)
  — `VLA-Eval` · Apache-2.0 · AllenAI
  — 跨 VLA 模型与机器人仿真 Benchmark 的统一评测 Harness；
  模型服务与 Benchmark 进程解耦，并支持环境隔离和并行 Episode 评测。
  [Paper](https://arxiv.org/abs/2603.13966)

详见 [entries/vla-evaluation.md](entries/vla-evaluation.md)。

## Robotics Stacks

- 🟢 [LeRobot](https://github.com/huggingface/lerobot)
  — `Robot-Stack` · Apache-2.0 · Hugging Face
  — 统一机器人数据集、Policy/VLA、训练、Evaluation、Simulation
  与真实硬件接口，并支持外部插件。
  [Docs](https://huggingface.co/docs/lerobot)

详见 [entries/robotics-stacks.md](entries/robotics-stacks.md)。

## LLM Evaluation Harnesses

- 🟢 [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
  — `LLM-Eval` · MIT · EleutherAI
  — 成熟的 LLM benchmark Harness，支持大量任务、模型后端、
  Metric/Filter/Aggregation 与插件扩展。

- 🟢 [OpenCompass](https://github.com/open-compass/opencompass)
  — `LLM-Eval` · Apache-2.0
  — 面向大规模 LLM/VLM 的综合评测平台，中文文档完善，
  支持本地模型、推理后端和 API 模型。
  [中文 README](https://github.com/open-compass/opencompass/blob/main/README_zh-CN.md)
  · [官网](https://opencompass.org.cn/)

- 🟢 [LightEval](https://github.com/huggingface/lighteval)
  — `LLM-Eval` · MIT · Hugging Face
  — 轻量、多后端的 LLM 评测工具，适合快速实验和 HF 工作流。
  [Docs](https://huggingface.co/docs/lighteval)

- 🟠 [HELM](https://github.com/stanford-crfm/helm)
  — `LLM-Eval` · Apache-2.0 · Stanford CRFM
  — Holistic / Transparent / Reproducible 模型评测的重要参考项目；
  当前处于 maintenance mode。
  [Site](https://crfm.stanford.edu/helm/)

详见 [entries/llm-evaluation.md](entries/llm-evaluation.md)。

## Agent Harnesses

- 🟢 [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai)
  — `Agent-Harness` · MIT · UK AI Security Institute / Meridian Labs
  — 支持 Task、Agent、Tool、Sandbox、Scorer、Tracing、
  Multi-Agent 和可扩展 Model Provider。
  [Docs](https://inspect.aisi.org.uk/)

详见 [entries/agent-runtime.md](entries/agent-runtime.md)。

## Benchmarks and Simulators

- 🟡 [SimplerEnv](https://github.com/simpler-env/SimplerEnv)
  — `Benchmark` · MIT
  — 面向真实机器人 Policy/VLA 的 real-to-sim evaluation framework。
  [Paper](https://arxiv.org/abs/2405.05941)

- 🟡 [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)
  — `Benchmark` · MIT（代码）
  — 经典 lifelong robot learning / manipulation benchmark，
  包含多套任务集合并广泛用于 VLA evaluation。
  [Paper](https://arxiv.org/abs/2306.03310)

详见 [entries/benchmarks-simulators.md](entries/benchmarks-simulators.md)。

[↑ 返回目录](#contents)

## Research Frontier

[设计与评测](#设计与评测) · [操作与适应](#操作与适应) · [导航与执行](#导航与执行) · [诊断与自我改进](#诊断与自我改进)

### 设计与评测

固定模型、任务划分和计算预算后，哪些组件改变了结果？

- [Rethinking the Evaluation of Harness Evolution for Agents](https://arxiv.org/abs/2607.12227)
  — Harness evolution 的预算公平性、过拟合与 held-out evaluation。

- [HarnessDev](https://arxiv.org/abs/2609.01437)
  — 将可运行 Harness 的创建和演化本身作为 Benchmark。

- [HarnessCompass](https://arxiv.org/abs/2608.01918)
  — 约束式、component-wise automatic harness evolution。

- [Life-Harness](https://arxiv.org/abs/2605.22166)
  — Runtime harness adaptation for frozen LLM agents.

### 操作与适应

区分工具调用、记忆和模型权重更新各自带来的变化。

- [Embo-Harness](https://arxiv.org/abs/2611.31201)
  — Frontier-model-as-policy 机器人 harness 的组件研究。
  First author: Xiao-Ming Wu · Corresponding: Chen Change Loy · Affiliation: NTU; ACE Robotics; SenseTime; Xiamen University; Lenovo Robotics Lab; University of Connecticut

- [CRAFT](https://arxiv.org/abs/2611.19952)
  — 带作用域感知适应的机器人 Agent Harness。
  First author: Peng Zhang · Corresponding: - · Affiliation: Australian National University

- [Embodied-Harness](https://arxiv.org/abs/2611.27689)
  — 不改模型参数，用执行证据递归改进机器人 harness。
  First author: Zhenxuan Fan · Corresponding: Wenqiao Zhang · Affiliation: Zhejiang University; Huazhong University of Science and Technology

- [RoboHarness-RL](https://arxiv.org/abs/2611.32016)
  — 通过多轮强化学习提升 VLM 机器人 harness 的工具调用能力。
  First author: Liyang Li · Corresponding: Chunhua Shen · Affiliation: Zhejiang University; State Key Lab of CAD & CG

### 导航与执行

哪个组件保存任务状态？谁决定何时重新规划？

- [ANCHOR](https://arxiv.org/abs/2612.02981)
  — 面向零样本导航与移动操作的 executive runtime harness。
  First author: Aathman Tharmasanthiran · Corresponding: - · Affiliation: Cisco Systems; Purdue University

- [LoopVLN](https://arxiv.org/abs/2612.08956)
  — 耦合 reasoning 与 VLA 执行闭环的双脑导航 harness。
  First author: Ning Yang · Corresponding: Yan Huang · Affiliation: Nanjing University; CASIA; UCAS; Beihang University; FiveAges

- [NavRSI](https://arxiv.org/abs/2611.27499)
  — 面向视觉语言导航的递归 harness 自我改进。
  First author: Guangzhao Dai · Corresponding: Bin Zhu · Affiliation: Singapore Management University; Renmin University of China; Fudan University; NJUST

- [Genie Master-Harness](https://arxiv.org/abs/2612.06958)
  — 用双向 EEP 接口与保留任务状态、反思记忆支撑多机器人长期工作的 embodied runtime harness。
  First author: JianHeng Song · Corresponding: - · Affiliation: -

### 诊断与自我改进

哪些执行证据触发更新？更新的是执行框架、策略，还是两者？

- [Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648)
  — 四阶段轨迹诊断流程，为 harness 级 RSI 提供结构化失败归因。
  First author: Sida He · Corresponding: Qi Tian · Affiliation: Huawei Inc., China

- [Robota-RSI](https://arxiv.org/abs/2612.13193)
  — 统一 harness 预训练、技能固化和后训练的递归自我改进框架。
  First author: Yunze Liu · Corresponding: Han Cai · Affiliation: NVIDIA

- [RoboEvo²](https://arxiv.org/abs/2611.34675)
  — 机器人 harness 与 VLA policy 的递归共同演化。
  First author: Chenzhi Liu · Corresponding: Xiaojuan Qi · Affiliation: CUHK-Shenzhen; CityU HK; HKU; Zhejiang University; SUSTech

- [Thinker-RSI](https://arxiv.org/abs/2612.18668)
  — 在 S2/S1/S0 三系统结构上做 Harness 与 Policy 双环递归自我改进的 humanoid harness。
  First author: Peng Gao · Corresponding: - · Affiliation: Thinker Team, UBTECH

详见 [entries/research-frontier.md](entries/research-frontier.md)。

[↑ 返回目录](#contents)

## Quickstarts

四个示例分别覆盖 Harness 的不同层级，而不是同一框架的教程集合：

| 示例 | 层级 | GPU | 说明 |
| --- | --- | --- | --- |
| [`examples/lm-eval-minimal/`](examples/lm-eval-minimal/) | LLM-Eval | 否 | CPU 上的最小 benchmark 链路 smoke test |
| [`examples/inspect-minimal/`](examples/inspect-minimal/) | Agent-Harness | 可选 | Task = Dataset + Solver + Scorer 的最小程序 |
| [`examples/lerobot-dataset/`](examples/lerobot-dataset/) | Robot-Stack | 否 | 不接机器人的数据层 smoke test |
| [`examples/vla-eval-smoke/`](examples/vla-eval-smoke/) | VLA-Eval | 是 | Model Server 与 Benchmark Runner 分离的 VLA 评测 |

容器示例见 [`docker/Dockerfile.lm-eval`](docker/Dockerfile.lm-eval)。

## Docs

- [分类体系 Taxonomy](docs/taxonomy.md)
- [典型 Harness 架构与设计原则](docs/harness-architecture.md)
- [成熟度模型](docs/maturity-model.md)
- [中文资料](docs/chinese-resources.md)

## Contributing

新增项目请同时：

1. 修改 `data/projects.yaml`
2. 修改对应 `entries/*.md`
3. 提供官方仓库、许可、官方文档或原始论文
4. 完成 `last_verified`
5. 通过 schema 和链接检查

详细规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。

本地检查：

```bash
python scripts/validate_entries.py && python scripts/check_links.py
```

## License

本仓库自身内容和示例代码采用 Apache-2.0（见 [LICENSE](LICENSE)）。

被索引项目、模型、数据集、Benchmark 和论文继续受各自许可证约束；
本仓库中的收录不改变任何上游许可条件，详见 [NOTICE](NOTICE)。
