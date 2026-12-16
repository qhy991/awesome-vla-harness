<div align="center">

# ![Awesome VLA Harness](assets/banner.svg)

Tools and research for running vision-language-action models and evaluating them in robot environments.

[![Validate](https://github.com/qhy991/awesome-vla-harness/actions/workflows/validate.yml/badge.svg)](https://github.com/qhy991/awesome-vla-harness/actions/workflows/validate.yml)
[![Links](https://github.com/qhy991/awesome-vla-harness/actions/workflows/links.yml/badge.svg)](https://github.com/qhy991/awesome-vla-harness/actions/workflows/links.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**[中文](README.md) · [Examples](examples/) · [Research](#research-frontier) · [Architecture](docs/harness-architecture.md) · [Contribute](#contributing)**

</div>

## Contents

| Task | Start here |
| :--- | :--- |
| **Evaluate a robot policy** | [VLA harnesses](#core-vla-harnesses) · [Simulators and benchmarks](#benchmarks-and-simulators) |
| **Set up data and environments** | [Robotics stacks](#robotics-stacks) · [Dataset example](examples/lerobot-dataset/) |
| **Evaluate language models and agents** | [LLM evaluation](#llm-evaluation-harnesses) · [Agent harnesses](#agent-harnesses) |

<details>
<summary><b>Scope, project types and maintenance status</b></summary>

## Scope

A **harness**, as used here, is the infrastructure *outside the model weights*
that connects a model to tasks, environments, tools and data, and that controls
the execution lifecycle — scheduling, sandboxing, scoring, logging and
reproducibility.

Covered layers:

- VLA Evaluation Harness
- LLM Evaluation Harness
- Agent / Runtime Harness
- Robotics Runtime & Data Stack
- Robot Benchmark / Simulator
- Observability / Deployment
- Harness Evolution & Research

## Legend

- 🟢 Active · 🟡 Stable · 🟠 Maintenance · 🧪 Emerging

Types: `VLA-Eval`, `LLM-Eval`, `Agent-Harness`, `Robot-Stack`, `Benchmark`,
`Runtime`, `Research`.

Volatile metrics (stars, forks, last push) are **not** written into the
Markdown. They live in `data/projects.yaml` under `github_snapshot` and are
refreshed by GitHub Actions with an explicit `fetched_at` timestamp.

</details>

## Core VLA Harnesses

- 🧪 [vla-evaluation-harness](https://github.com/allenai/vla-evaluation-harness)
  — `VLA-Eval` · Apache-2.0 · AllenAI — unified evaluation across VLA models and
  robot simulation benchmarks; model server and benchmark processes are
  decoupled, benchmarks run in isolated containers, episodes run in parallel.

## Robotics Stacks

- 🟢 [LeRobot](https://github.com/huggingface/lerobot) — `Robot-Stack` ·
  Apache-2.0 · Hugging Face — datasets, policies/VLAs, training, evaluation,
  simulation and real hardware behind one set of interfaces, with out-of-tree
  plugins.

## LLM Evaluation Harnesses

- 🟢 [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — `LLM-Eval` · MIT · EleutherAI
- 🟢 [OpenCompass](https://github.com/open-compass/opencompass) — `LLM-Eval` · Apache-2.0
- 🟢 [LightEval](https://github.com/huggingface/lighteval) — `LLM-Eval` · MIT · Hugging Face
- 🟠 [HELM](https://github.com/stanford-crfm/helm) — `LLM-Eval` · Apache-2.0 · Stanford CRFM (maintenance mode)

## Agent Harnesses

- 🟢 [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) —
  `Agent-Harness` · MIT · UK AI Security Institute / Meridian Labs

## Benchmarks and Simulators

- 🟡 [SimplerEnv](https://github.com/simpler-env/SimplerEnv) — `Benchmark` · MIT
- 🟡 [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO) — `Benchmark` · MIT (code)

[↑ Back to index](#contents)

## Research Frontier

[Harness design and evaluation](#harness-design-and-evaluation) · [Robot manipulation and adaptation](#robot-manipulation-and-adaptation) · [Navigation and execution](#navigation-and-execution) · [Diagnosis and self-improvement](#diagnosis-and-self-improvement)

### Harness design and evaluation

What changes under a fixed model, task split and compute budget?

- [Rethinking the Evaluation of Harness Evolution for Agents](https://arxiv.org/abs/2607.12227)
- [HarnessDev](https://arxiv.org/abs/2609.01437)
- [HarnessCompass](https://arxiv.org/abs/2608.01918)
- [Life-Harness](https://arxiv.org/abs/2605.22166) — runtime harness adaptation for frozen LLM agents

### Robot manipulation and adaptation

Which gains come from tool use, memory or updated model weights?

- [Embo-Harness](https://arxiv.org/abs/2611.31201) — systematic study of frontier-model-as-policy robot harnesses. First author: Xiao-Ming Wu. Corresponding: Chen Change Loy. Affiliation: NTU; ACE Robotics; SenseTime; Xiamen University; Lenovo Robotics Lab; University of Connecticut.
- [CRAFT](https://arxiv.org/abs/2611.19952) — scope-aware adaptation for robot-agent harnesses. First author: Peng Zhang. Corresponding: -. Affiliation: Australian National University.
- [Embodied-Harness](https://arxiv.org/abs/2611.27689) — recursive harness improvement without updating model parameters. First author: Zhenxuan Fan. Corresponding: Wenqiao Zhang. Affiliation: Zhejiang University; Huazhong University of Science and Technology.
- [RoboHarness-RL](https://arxiv.org/abs/2611.32016) — reinforcement learning for tool-using VLM robot harnesses. First author: Liyang Li. Corresponding: Chunhua Shen. Affiliation: Zhejiang University; State Key Lab of CAD & CG.

### Navigation and execution

Which component owns task state and decides when to replan?

- [ANCHOR](https://arxiv.org/abs/2612.02981) — executive runtime harness for zero-shot navigation and mobile manipulation. First author: Aathman Tharmasanthiran. Corresponding: -. Affiliation: Cisco Systems; Purdue University.
- [LoopVLN](https://arxiv.org/abs/2612.08956) — dual-loop harness coupling reasoning and VLA execution for navigation. First author: Ning Yang. Corresponding: Yan Huang. Affiliation: Nanjing University; CASIA; UCAS; Beihang University; FiveAges.
- [NavRSI](https://arxiv.org/abs/2611.27499) — recursive harness self-improvement for vision-and-language navigation. First author: Guangzhao Dai. Corresponding: Bin Zhu. Affiliation: Singapore Management University; Renmin University of China; Fudan University; NJUST.
- [Genie Master-Harness](https://arxiv.org/abs/2612.06958) — embodied runtime harness with a bidirectional execution protocol and retained task state for persistent multi-robot work. First author: JianHeng Song. Corresponding: -. Affiliation: -.

### Diagnosis and self-improvement

What evidence triggers an update, and does the harness, the policy or both change?

- [Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648) — four-stage trajectory diagnosis supplying structured failure analysis for harness-level RSI. First author: Sida He. Corresponding: Qi Tian. Affiliation: Huawei Inc., China.
- [Robota-RSI](https://arxiv.org/abs/2612.13193) — unified harness pre-training, consolidation, and post-training for robot-use agents. First author: Yunze Liu. Corresponding: Han Cai. Affiliation: NVIDIA.
- [RoboEvo²](https://arxiv.org/abs/2611.34675) — recursive robot harness-policy co-evolution. First author: Chenzhi Liu. Corresponding: Xiaojuan Qi. Affiliation: CUHK-Shenzhen; CityU HK; HKU; Zhejiang University; SUSTech.
- [Thinker-RSI](https://arxiv.org/abs/2612.18668) — three-system humanoid harness with dual-loop harness and policy recursive self-improvement. First author: Peng Gao. Corresponding: -. Affiliation: Thinker Team, UBTECH.

[↑ Back to index](#contents)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Every change must update both
`data/projects.yaml` (the source of truth) and the matching `entries/*.md`
(the human-readable layer), and must pass:

```bash
python scripts/validate_entries.py && python scripts/check_links.py
```

## License

Apache-2.0 for this repository's own content. Indexed projects, models,
datasets, benchmarks and papers remain under their own licenses; see
[NOTICE](NOTICE).
