# 基准测试指南

请先完成[安装与凭据](SETUP.md)配置。每个基准测试需单独安装；只安装你打算运行的。以下所有命令都可加 `--substrate cx`，改用 [Codex 执行器](SETUP.md#codex-executor) 而非 OpenCode。用 `--mode parallel` 或 `--mode sequential` 选择递归模式，用 `--k` 设置任务级递归预算。运行、评判和报告命令中的这两项必须保持一致。

## LAB

上游：[harveyai/harvey-labs](https://github.com/harveyai/harvey-labs)。
带源文档和基于评分标准打分的法律工作任务。适配器按业务领域对任务分组，并从传给改进器的材料中移除评分标准。需要 Pandoc 和 Poppler。

```bash
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

顺序递归运行相同命令，改用 `--mode sequential`。

任务随固定检出位于 `dependencies/harvey-labs/tasks/<practice-area>/<task>/task.json`，适配器会自动发现所有已安装任务，无需单独的任务列表。安装步骤会安装 LAB 依赖环境、运行器覆盖层和内置的 Vertex 评判补丁。

评判器只在选择之后读取输出。报告使用 Partial（通过标准的比例）和 All-pass（全部标准通过）。评判失败的任务保持未评分，输出写入运行目录下的 `judge.log`；若其中出现 Vertex `429 RESOURCE_EXHAUSTED`，说明配额不足，稍后重跑 `harness2-judge`。更换评判模型会改变测量结果。输出位于 `runs/lab/`。

## JobBench

上游：[Job-Bench/job-bench-eval](https://github.com/Job-Bench/job-bench-eval)。
数据：[JobBench/job-bench](https://huggingface.co/datasets/JobBench/job-bench)。
专业任务，库按数据集的职业目录分组。

```bash
harness2-setup jb
harness2-check --bench jb
harness2 --bench jb --k 1 --mode parallel
harness2-judge --bench jb --k 1 --mode parallel
harness2-report --bench jb --k 1 --mode parallel
```

顺序递归运行相同命令，改用 `--mode sequential`。

安装步骤只从 Hugging Face 下载主数据集——公开且无需授权，因此不需要账号、令牌或接受条款——记录其修订版本，并将任务放在 `dependencies/job-bench-eval/dataset/main/`。它还会安装文档提取依赖和一个处理推理强度与空补全的评判补丁。评分标准不进入改进器的证据。

使用 Gemini 的 `HARNESS2_JUDGE_MODEL` 时，评判器使用项目的 Vertex OpenAI 兼容端点和应用默认凭据。若使用单独的评判提供方，请设置 `HARNESS2_JUDGE_BASE_URL`、`HARNESS2_JUDGE_API_KEY` 以及该端点接受的模型 ID。报告分数使用上游评分标准权重；未评分任务单独报告。结果位于 `runs/jb/`。

注意：JobBench 数据（包括 `RUBRICS.json`）在 Hugging Face 上公开，因此有网络访问权限的执行器可能获取它。运行期间请按[网络访问](EXPERIMENTS.md#web-access)所述屏蔽这些主机。

## WorkBuddy-Bench

上游：[Tencent/workbuddy-bench](https://github.com/Tencent/workbuddy-bench)。
数据：[tencent/workbuddy-bench](https://huggingface.co/datasets/tencent/workbuddy-bench)。
包含办公、Web 和代码子集。需要 Docker。

上游自定义的腾讯许可证含地域限制；下载或使用该基准测试前请阅读[许可证](https://github.com/Tencent/workbuddy-bench/blob/main/LICENSE)。派生的运行器文件和补丁保留该许可证。

```bash
docker info
harness2-setup wb --subset office
harness2-check --bench wb --subset office
harness2 --bench wb --subset office --k 1 --mode parallel
harness2-judge --bench wb --subset office --k 1 --mode parallel
harness2-report --bench wb --subset office --k 1 --mode parallel
```

顺序递归运行相同命令，改用 `--mode sequential`。

不带 `--subset` 的 `harness2-setup wb` 会一次安装全部三个子集；传入 `--subset` 则只安装你打算运行的那个。其他命令每次只接受一个子集。

安装步骤会安装固定版本的基于 Harbor 的运行时，应用内置的适配器、挂载和凭据/传输补丁，复制 harness 运行器，根据 `.env` 创建求解器和评判器路由，用上游获取脚本下载指定子集，并构建 OpenCode harness 镜像。公开的 Vertex 配置使用 `google-vertex/gemini...` 执行器和裸 `gemini...` 评判 ID；无需从其他检出复制模型 YAML 或账号专属代理配置。除非 `HARNESS2_SOLVER_MODEL` 是 `google-vertex/gemini...` ID、`HARNESS2_JUDGE_MODEL` 是裸 `gemini...` ID 且已设置 `GOOGLE_CLOUD_PROJECT`，否则安装会拒绝运行；`--dry-run` 会报告该要求，并仍打印计划的其余部分。该基准测试的任务本地代理会刷新 ADC 令牌，并保留 Gemini 工具调用的思考签名。

安装步骤会修补上游获取脚本，使其依次用 `curl`、`wget`、`hf` 下载，并要求数据集仓库的 `SHA256SUMS`：无法校验的归档不会被解压。校验通过的下载会打印 `wb-bench-<subset>-v1.0.tar.gz: OK`。

任务从 `dependencies/workbuddy-bench/datasets/wb-bench-<subset>-v1.0/tasks/` 下的 `task.toml` 和 `instruction.md` 发现。库在代码上使用 `metadata.role`，在办公和 Web 上使用 `metadata.category`。每次 rollout 使用全新的基准测试容器。适配器读取验证器的 `score.json`；改进器从不接收验证器输出。缺失的验证结果保持未评分。运行位于 `runs/wb/<subset>/`。

使用 Codex 时，用 `harness2-bridge --host 0.0.0.0` 启动桥接，以便容器能够访问它。