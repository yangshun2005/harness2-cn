

> **[中文化] harness2**
>
> 此项目是 [google-research/harness2](https://github.com/google-research/harness2) 的中文翻译版本。
> - 原项目 Stars: 30599
> - 主语言: Python
> - 许可证: Apache-2.0
> - 翻译日期: 2026-12-20
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

Harness² 是 Google Research 开源的一个框架，用于「递归式 agent harnessing」：把模型周围那套让它能当 agent 干活的系统（提示词、工具、记忆、技能、编排等）当作可优化的对象，在模型权重固定的前提下自动改进它。它针对的痛点是：agent 在开放世界里会遇到设计 harness 时没见过的新任务，而 Harness² 通过任务级递归（Propose–Probe–Compose，无需 ground-truth 反馈）和 harnessing 级递归（把每次任务的经验沉淀进一个持久的 improvement harness）两层循环来应对。README 称其支持 parallel 与 sequential 两种递归模式、OpenCode 与 Codex 两种 executor，以及 JobBench、LAB、WorkBuddy-Bench 三个基准。

### 快速上手（最短路径）

1. 准备环境（Linux + Python 3.12 + uv），在仓库根目录创建虚拟环境并安装：
   ```bash
   uv venv --python 3.12 .venv
   source .venv/bin/activate
   uv pip install -e '.[render]'
   ```
2. 先跑本地 demo 验证安装（README 说明它不需要任何模型凭证）：
   ```bash
   harness2-demo --output runs/demo --k 2
   ```
3. 若要跑需要模型的基准，先安装 Node.js 20+、Google Cloud CLI 及基准依赖（见 `docs/SETUP.md#requirements`），然后配置模型：
   ```bash
   cp .env.example .env
   # 编辑 .env，填入 Vertex AI project 和 model IDs
   gcloud auth application-default login
   ```
4. 安装并检查某个基准（以 LAB 为例）：
   ```bash
   harness2-setup lab
   harness2-check --bench lab
   ```
5. 运行一次任务级递归（示例只跑 1 个任务）：
   ```bash
   harness2 --bench lab --k 1 --mode parallel \
     --only-domains antitrust-competition --max-tasks 1
   ```
6. 评测并生成报告：
   ```bash
   harness2-judge --bench lab --k 1 --mode parallel
   harness2-report --bench lab --k 1 --mode parallel
   ```

### 环境要求

- **操作系统**：README 明确要求 Linux；`pyproject.toml` 的 classifier 为 `Operating System :: POSIX`。
- **Python 版本**：README 要求 Python 3.12；`pyproject.toml` 声明 `requires-python = ">=3.12,<3.14"`（即 3.12 或 3.13）。
- **包管理工具**：需要 [uv](https://docs.astral.sh/uv/getting-started/installation/)。
- **模型基准的额外依赖**：Node.js 20+、Google Cloud CLI，以及 `docs/SETUP.md#requirements` 中的基准依赖；LAB 需要 Pandoc 和 Poppler，WorkBuddy-Bench 需要 Docker。
- **硬件要求**：原文未说明。
- **国内网络提示**：原文未提及镜像源或加速下载方案；如需更换 PyPI 镜像源，请自行配置（原文未说明）。

### 常见坑与注意事项

- **模型基准会产生 API 费用**：README 明确提示 model-backed 运行 incur API costs，建议先用小任务选择（如 `--max-tasks 1`）试跑；可用 `--dry-run` 预览任务选择而不调用模型。
- **judge/report 参数必须与 refinement 运行一致**：README 要求 `harness2-judge` 和 `harness2-report` 使用与 refinement 运行相同的 benchmark、executor、subset、`--k`、`--mode` 和 seed。
- **每次命令只能选一个基准**：README 说明「Choose one benchmark per command」；WorkBuddy 还需在 setup 之后的每条命令上加 `--subset office` / `--subset web` / `--subset code`。
- **平台与依赖限制**：仅支持 Linux/POSIX；LAB 需要 Pandoc 和 Poppler，WorkBuddy-Bench 需要 Docker，模型基准需要 Node.js 20+ 和 Google Cloud CLI 认证（`gcloud auth application-default login`）。

---



---

<h3 align="center">
  <img src="assets/Harness2-wordmark.png" alt="Harness²" width="360"><br>
  面向开放世界的递归智能体驾驭
</h3>

<p align="center">
  <a href="https://arxiv.org/pdf/2610.14224"><img src="https://img.shields.io/badge/Paper-arXiv-EA4335?logo=arxiv&logoColor=white" alt="论文"></a>
  <a href="https://harness2.github.io"><img src="https://img.shields.io/badge/Website-harness2.github.io-4285F4?logo=googlechrome&logoColor=white" alt="网站"></a>
  <a href="docs/BENCHMARKS.md"><img src="https://img.shields.io/badge/Docs-Benchmark%20guides-FBBC04" alt="基准测试指南"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-34A853" alt="许可证"></a>
</p>

<p align="center">
  <a href="docs/BENCHMARKS.md#jobbench">
    <img src="assets/harness2-setup.gif" alt="安装、配置并运行 JobBench：uv pip install -e '.[render]'、harness2-setup jb，然后 harness2 --bench jb --k 1 --mode parallel。点击查看前置条件和命令。" width="640">
  </a>
</p>

**驾驭框架（harness）** 是模型外围使其能作为智能体行动的系统：提示词、工具、记忆、技能、编排等。**驾驭（harnessing）** 是优化该系统的过程。

Harness² 是一个即插即用的框架，用于开放世界中的**递归智能体驾驭**，智能体在其中会遇到驾驭框架设计阶段未见过的任务。它在保持模型权重不变的前提下连接两个层级的递归：

* **任务级递归**通过对比式的**提议–探测–组合**步骤改进当前任务的执行驾驭框架：提出编辑、探测其效果、根据执行间的行为对比组合出改进后的驾驭框架，无需真值反馈。
* **驾驭级递归**用已采纳的驾驭框架和每个任务中经证据支持的教训更新一个持久的*改进驾驭框架*，以指导未来的改进。

<p align="center">
  <a href="assets/harness2_pipeline.png">
    <img src="assets/harness2_pipeline.png" alt="Harness² 流水线。任务级递归：智能体执行器运行初始驾驭框架，驾驭框架编辑器提出不变编辑和领域编辑，候选探测执行这些编辑，驾驭框架组合器将其组合为最终驾驭框架。驾驭级递归：经验反思器反思该步骤并更新用于下一个任务的改进驾驭框架。" width="100%">
  </a>
</p>

在三个专业基准测试和四种模型–驾驭框架配置上，单次 Harness² 步骤即可让 GLM-5 和 Gemini 3.5 Flash 超越其基础驾驭框架，在 WorkBuddy-Bench 上最高提升 11.5 分，在 JobBench 上提升 4.5 分，在 LAB 的部分通过率上提升 11.8 个百分点。增加任务级递归预算可带来进一步提升。

本次发布支持**并行与串行递归**、**OpenCode 和 Codex 执行器**，以及 **JobBench、LAB 和 WorkBuddy-Bench**。

## 视频概览

https://github.com/user-attachments/assets/76b10548-b14b-4c8f-9aa5-a93662df4d56

## 目录

- [视频概览](#视频概览)
- [驾驭框架组件](#驾驭框架组件)
- [安装](#安装)
- [运行基准测试](#运行基准测试)
- [实验](#实验)
- [网络访问](#网络访问)
- [结果与恢复](#结果与恢复)
- [引用](#引用)
- [贡献](#贡献)
- [许可证](#许可证)
- [免责声明](#免责声明)

## 驾驭框架组件

Harness² 在模型周围暴露八个可编辑组件：**系统提示词、护栏、记忆、工具指引、子智能体、技能、脚本和插件**。它们控制上下文构建、工具接口、任务委派以及工具循环内的行为。

<p align="center">
  <a href="assets/components.png">
    <img src="assets/components.png" alt="按运行时角色分组的八个驾驭框架组件：系统提示词、护栏、记忆和技能构建上下文；工具指引和脚本定义工具接口；子智能体编排委派的工作；插件控制中间件。" width="100%">
  </a>
</p>

## 安装

使用 **Linux、Python 3.12 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)**。在仓库根目录执行：

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

本地演示使用确定性编辑器和真实 Python 执行运行两种递归模式，无需模型凭据。

对于依赖模型的基准测试，请安装 **Node.js 20+、Google Cloud CLI** 以及[基准测试依赖](docs/SETUP.md#requirements)。LAB 需要 Pandoc 和 Poppler；WorkBuddy-Bench 需要 Docker。然后配置模型：

```bash
cp .env.example .env
# Edit .env with your Vertex AI project and model IDs.
gcloud auth application-default login
```

模型设置、认证替代方案以及 [Codex 执行器](docs/SETUP.md#codex-executor)请参见[配置指南](docs/SETUP.md)。

## 运行基准测试

以下示例安装 LAB 并运行一个任务，然后评估并报告其结果。依赖模型的运行会产生 API 费用；请从小规模任务选择开始。

```bash
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

串行递归使用 `--mode sequential` 运行相同命令。`--k` 是任务级递归预算；参见[实验](#实验)。评判和报告必须使用与改进运行相同的基准测试、执行器、子集、`--k`、`--mode` 和种子。在 `harness2` 上添加 `--dry-run` 可在不调用模型的情况下预览任务选择。

| 基准测试 | 任务 | 安装 | 指南 |
|---|---|---|---|
| JobBench | 专业工作 | `harness2-setup jb` | [JobBench](docs/BENCHMARKS.md#jobbench) |
| LAB | 法律工作 | `harness2-setup lab` | [LAB](docs/BENCHMARKS.md#lab) |
| WorkBuddy-Bench | 办公、网页与代码 | `harness2-setup wb` | [WorkBuddy](docs/BENCHMARKS.md#workbuddy-bench) |

每条命令只能选择一个基准测试。WorkBuddy 在配置后的每条命令上还可接受 `--subset office`、`--subset web` 或 `--subset code`。[基准测试指南](docs/BENCHMARKS.md)介绍了各自的数据、领域和评分方式。

## 实验

有两种方式扩展任务级递归：**并行递归**探索多个候选驾驭框架，并根据其执行证据组合改进；**串行递归**通过连续的提议–探测–组合步骤传递改进后的驾驭框架和累积证据。

<p align="center">
  <a href="assets/harness2_recursion_modes.png">
    <img src="assets/harness2_recursion_modes.png" alt="扩展任务级递归的两种方式。并行：探测 k 个通用候选和 k 个领域特定候选驾驭框架，然后基于共享证据生成 k 个组合。串行：通过 k 个提议–探测–组合步骤传递改进后的驾驭框架和累积证据。" width="100%">
  </a>
</p>
<p align="center"><em>并行递归探索更广；串行递归改进更深。</em></p>

| 选项 | 行为 |
|---|---|
| `--k 1` | 一个提议–探测–组合步骤 |
| `--k K --mode parallel` | 探测 `K` 个通用候选和 `K` 个领域特定候选，然后生成 `K` 个组合 |
| `--k K --mode sequential` | 通过 `K` 个连续步骤改进驾驭框架 |
| `--substrate cx` | 使用 Codex 而非默认的 OpenCode 执行器 |

每个任务之后，驾驭级递归保留已采纳的驾驭框架和经证据支持的教训，以指导未来的改进。任务选择、并发、可复现性和基线对比请参见[实验指南](docs/EXPERIMENTS.md)。

## 网络访问

执行器的网络访问不受限制，Codex 在禁用沙箱的情况下运行。公开基准测试的评分标准可能可在线访问。评估前请配置[网络限制](docs/EXPERIMENTS.md#web-access)，防止访问基准测试答案和评分标准。

## 结果与恢复

结果保存在 `runs/` 下，按基准测试及适用时的子集组织。其中包括任务摘要、交付物、已采纳的驾驭框架、反思笔记和评估结果。

重复相同命令即可恢复。更换模型或任务选择时请使用新的 `HARNESS2_RUNS_DIR`。详情参见[结果与恢复](docs/EXPERIMENTS.md#results-and-resume)；每条命令也支持 `--help`。

## 引用

```bibtex
@article{xu2026harness2,
  title   = {Harness$^2$: Recursive Agent Harnessing for an Open World},
  author  = {Xu, Ruiyao and Chen, Yanfei and CuiZhu, Zhongying and Dalvi Mishra, Bhavana and Ming, Yifei and Yu, Han and Han, Rujun and Lee, Chen-Yu and Pfister, Tomas},
  journal = {arXiv preprint arXiv:2610.14224},
  year    = {2026},
  url     = {https://arxiv.org/abs/2610.14224}
}
```

## 贡献

参见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

Harness² 采用 [Apache 2.0](LICENSE) 许可证。[`third_party/`](third_party/README.md) 下的第三方代码、基准测试和数据集保留其上游许可证；参见[第三方声明](dependencies/README.md)。

## 免责声明

本项目不是 Google 官方支持的产品。本项目不符合 [Google 开源软件漏洞奖励计划](https://bughunters.google.com/open-source-security)的资格。