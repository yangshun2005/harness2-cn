# 上游固定版本与补丁

`harness2/config.py` 是权威的固定版本表。安装脚本直接从公共远程仓库获取这些提交，并拒绝覆盖处于其他修订版本的检出。

| 仓库 | 提交 |
|---|---|
| job-bench-eval | `fa03a17f9ff662f136798a274e10011c3aa00fd0` |
| workbuddy-bench | `b516950be5b56eb3be406c2f76ee1c5111dcb57f` |
| harvey-labs | `b58a28ae9fde5ee4b810e53b4fd0a1915325a35d` |
| opencode | `23fb5e0516c99ac04a1aa46c193efda2e1b9bb24` |

## 包含的补丁

- `opencode-compat.diff`：将浮动的 Git 依赖固定到上游锁文件中已有的提交，并为固定的提供商适配器添加 Opus 4.8 自适应思考支持。
- `job-bench-eval-judge.diff`：传递推理强度，提高评判器输出上限，并拒绝空补全。
- `harvey-labs-judge-vertex-anthropic.diff`：使用 ADC 添加 Claude 和 Gemini Vertex 评判器，并改进对格式错误/歧义响应的处理。
- `workbuddy-bench-runtime.diff`：注册该发布版本的执行器适配器，保留声明的 harness 挂载，刷新短期凭证，并在工具调用间保留 Gemini 思考签名。它还修复了上游 Anthropic 路由支持中一个未定义的常量。

补丁在应用前会先检查，若已应用则跳过。派生的运行器文件应放在 `harness2/third_party/{jb,lab,wb}_runner/`，本副本不包含这些文件；安装脚本会将 LAB 和 WorkBuddy 的覆盖层复制到上游检出中。

Python 安装使用上游依赖锁。OpenCode 使用 Bun 1.3.11 和打过补丁的锁文件。Codex 使用 `config.CODEX_VERSION` 中的版本。JobBench 的 Hugging Face 修订版本在每次下载时解析一次，并记录在 `dataset/main/.harness2-download.json` 中。WorkBuddy 的数据集获取器（经安装脚本打补丁）会依据数据集仓库的 `SHA256SUMS` 校验每个归档文件，并拒绝无法校验的归档；参见
[WorkBuddy 指南](../docs/BENCHMARKS.md#workbuddy-bench)。LAB 任务文件是其固定 Git 检出的一部分。

这些输入支撑公共执行工作流。历史论文运行可能使用了不同的任务、模型部署和额外的本地工具；参见[实验说明](../README.md#experiments)。