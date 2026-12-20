# 实验指南

先完成[环境配置](SETUP.md)并选择一个[基准测试](BENCHMARKS.md)。本指南涵盖递归预算、任务选择、可复现性和评估。

## 递归模式

两种模式都先对同一基础 harness 执行 `k` 次参考运行。

- **并行递归**：提出并探测 `k` 个通用（不变）候选和 `k` 个领域特定候选。`k` 个独立组合各自使用完整候选池和执行证据，生成改进后的 harness。
- **顺序递归**：运行 `k` 个 Propose–Probe–Compose 步骤，将改进后的 harness 和累积的执行证据带入下一步。

采纳后，反思会将采纳的 harness 和有证据支持的教训存入按领域划分的库。同一领域内的任务按顺序运行，只读取更早的条目；不同领域可并发运行。库按基准测试、执行器、模式、预算和种子隔离。

| 选项 | 行为 |
|---|---|
| `--k 1` | 一个 Propose–Probe–Compose 步骤，采纳后进行反思 |
| `--k K --mode parallel` | 每个范围探索 `K` 个候选，生成 `K` 个组合 |
| `--k K --mode sequential` | 通过 `K` 个连续步骤改进 harness |
| `--workers N` | 并发运行 `N` 个领域；每个领域内的任务保持有序 |
| `--substrate cx` | 使用 Codex 而非默认的 OpenCode 执行器 |
| `--seed N` | 可复现地打乱任务流；不控制模型采样 |

改进、评判和报告须使用相同的基准测试、执行器、子集、`k`、模式和种子。例如：

```bash
export HARNESS2_RUNS_DIR=runs/lab-sequential-k3
harness2 --bench lab --k 3 --mode sequential \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 3 --mode sequential
harness2-report --bench lab --k 3 --mode sequential
```

更改预算或模式时使用单独的输出根目录，便于区分实验。

## 任务选择与成本

依赖模型的运行会为执行器 rollout 和改进阶段产生 API 费用。完整的 LAB 任务流包含 1,143 个任务。先从小范围选择开始，并在启动完整运行前查看模型定价。

- `--only-domains` 将运行限制在指定领域。
- `--max-tasks` 限制**每个领域**的任务数，而非整个运行。
- `--dry-run` 预览选中的任务和可用领域，不调用模型。

每个基准测试还有一个脚本，依次运行检查、改进、评判和报告。设置 `SUBSTRATE`、`K`、`MODE`，WorkBuddy 还需设置 `SUBSET`；其余参数传给改进命令：

```bash
bash scripts/run_lab.sh --only-domains antitrust-competition --max-tasks 1
SUBSTRATE=cx K=3 MODE=sequential bash scripts/run_jobbench.sh --max-tasks 1
SUBSET=web bash scripts/run_workbuddy.sh --max-tasks 1
```

## 可复现性

比较预算或模式时，保持任务选择、执行器、改进器、评判器和网络访问不变。更改模型或任务选择时使用不同的 `HARNESS2_RUNS_DIR`；保存的配置会阻止不兼容的续跑。

JobBench 的数据集在下载时解析，而非固定到某个提交。配置过程会将下载的 Hugging Face 修订记录在 `dependencies/job-bench-eval/dataset/main/.harness2-download.json`。报告 JobBench 结果时须一并报告该修订。

### 任务划分

要创建已安装任务的可复现、按领域分层的划分：

```bash
python scripts/split_tasks.py --bench lab --seed 42 --output splits/lab.json
harness2 --bench lab --split-file splits/lab.json --split test --mode parallel
```

默认训练集比例为 0.5。生成的划分是本地文件，不是发布资产，且脚本拒绝覆盖已有文件。

## 基线评估

`harness2-judge --bases` 对运行命名空间的参考执行打分，在 `judged.json` 旁写入 `base_judged.json`，用于基础 harness 对比。`harness2-report` 仅涵盖改进后的 harness。

## 网络访问

三个基准测试均为公开，JobBench 在 Hugging Face 上发布每个任务的 `RUBRICS.json`。因此，有网络访问权限的执行器可以获取评分标准。在本版本的验证运行中，JobBench 上的一个 Codex rollout 在未被指示的情况下下载了其任务的评分标准。

本版本不限制网络访问。配置完成后，为执行器屏蔽以下主机，以减少对基准数据和评分标准的访问：

- `huggingface.co`、`hf.co` 和 `*.hf.co`
- `github.com` 和 `raw.githubusercontent.com`，用于基准测试仓库

配置过程本身需要这些主机来下载依赖和数据。Codex 运行时沙箱已禁用，因此应在网络层面施加限制，例如在执行器主机上使用出口防火墙或 DNS 策略，而非依赖工具设置。报告结果时须一并报告所用的限制。

## 结果与续跑

默认输出根目录为 `runs/lab/`、`runs/jb/` 和 `runs/wb/<subset>/`。其中包含任务摘要、执行产物、采纳的 harness、反思笔记和评分结果。

重复同一命令即可续跑。失败的评估保持未评分，而非计为零分。更改模型或任务选择时使用新的 `HARNESS2_RUNS_DIR`。

改进、评判和报告分别使用 `harness2`、`harness2-judge` 和 `harness2-report`；每个都支持 `--help`。