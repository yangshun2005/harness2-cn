# 安装指南

从[快速开始](../README.md#install)入手。本指南涵盖基准测试依赖、模型凭据和可选的 Codex 执行器。各基准测试的说明见[基准测试指南](BENCHMARKS.md)。

## 环境要求

基准测试运行需使用 Linux 和 Python 3.12；Python 包也支持 3.13。在 Debian/Ubuntu 上：

```bash
sudo apt-get update
sudo apt-get install -y git curl unzip ca-certificates pandoc poppler-utils
```

LAB 需要 Pandoc 和 Poppler。另需安装：

- [Node.js](https://nodejs.org/en/download) 20 或更高版本。
- [uv](https://docs.astral.sh/uv/getting-started/installation/)。
- [Google Cloud CLI](https://cloud.google.com/sdk/docs/install)。
- [Docker Engine](https://docs.docker.com/engine/install/)，用于 WorkBuddy-Bench，且需有权限运行 `docker info`。

基准测试安装会在 `dependencies/` 下安装其自带的固定版本 Bun 运行时。运行以下命令时，请保持主 Harness² 环境处于激活状态。

## 模型与凭据

如果尚未复制，请将 `.env.example` 复制为 `.env`。设置 Vertex AI 项目和模型 ID，然后进行身份验证：

```bash
gcloud auth application-default login
```

Shell 环境变量优先于 `.env`。`GOOGLE_CLOUD_PROJECT` 指定项目；`GOOGLE_CLOUD_LOCATION` 默认为 `global`。你的账号必须有权访问每个已配置的模型。

Harness² 启动的智能体和评判器不会继承 `SCRUB_ENV`（`harness2/config.py`）中列出的评判器、桥接、提供商、云和主机令牌。每个智能体只保留其自身模型调用所需的密钥，因此需要其他所列令牌（如 `GITHUB_TOKEN`）的 harness 工具不会收到该令牌。不在该列表中的变量原样传递。本地辅助程序（如渲染桥接）仍会收到完整环境。

| 设置 | 含义 |
|---|---|
| `HARNESS2_SOLVER_MODEL` | OpenCode `provider/model` 格式的执行器模型 |
| `HARNESS2_IMPROVER_MODEL` | 相同格式的改进器模型；默认为执行器 |
| `HARNESS2_JUDGE_MODEL` | 评判器模型 ID（不含前缀）；适配器会补上 Vertex 前缀 |
| `HARNESS2_RUNS_DIR` | 输出根目录；默认为 `runs/` |

提供的配置使用 Vertex Gemini 执行器和评判器，并支持 Vertex Claude 或 Gemini 作为改进器。LAB 在配置凭据后也支持上游评判器的直连提供商。对于 WorkBuddy，安装会根据这些设置生成 Gemini 求解器和评判器路由；更改任一模型后需重新运行安装。

### 其他身份验证方式

在已配置附加服务账号的机器上，应用默认凭据可使用该账号。其他选项包括：

- `gcloud auth application-default login --no-browser`，会打印一条命令，可在另一台有浏览器的机器上运行。
- `GOOGLE_APPLICATION_CREDENTIALS` 指向服务账号密钥文件。
- `gcloud auth application-default login --impersonate-service-account=<account>`。

这些 Vertex 配置（包括密钥文件方式）都需将 `gcloud` 保留在 `PATH` 中：安装检查会运行 `gcloud auth application-default print-access-token`。

## 基准测试安装

只安装你打算运行的基准测试：

```bash
harness2-setup lab
harness2-check --bench lab
```

JobBench 使用 `jb`，WorkBuddy-Bench 使用 `wb`。子集选择和许可信息见[基准测试指南](BENCHMARKS.md)。

运行器覆盖层和兼容性补丁位于 [`third_party/`](../third_party/README.md)。安装会在 `dependencies/` 下克隆受支持的上游修订版本、应用补丁、创建基准测试环境并下载任务数据。

每个基准测试环境位于其上游检出目录内：

- `dependencies/harvey-labs/.venv`
- `dependencies/job-bench-eval/.venv`
- `dependencies/workbuddy-bench/.venv`

Harness² 会自动选择这些解释器；运行主命令时不要激活它们。

### 安装检查

`harness2-setup <bench> --dry-run` 预览安装过程而不做任何更改。`harness2-check` 检查已安装的依赖、凭据和配置，不调用模型。改进运行在开始前会执行相同的检查，包括评判器配置。

这些检查不测试模型可用性。执行器、改进器或评判器模型的访问权限在首次调用该模型时测试。改进和评判在未完成时返回非零退出状态。

## Codex 执行器

Codex 执行器连接 Responses API 端点。对于 Vertex AI 上的 Gemini，自带的 `harness2-bridge` 通过本地 LiteLLM 服务器提供此接口，使用相同的应用默认凭据和 `GOOGLE_CLOUD_PROJECT`。

安装可选依赖，并在单独的会话中启动桥接：

```bash
uv pip install -e '.[render,bridge]'
harness2-bridge                 # for WorkBuddy: harness2-bridge --host 0.0.0.0
```

桥接会打印需添加到 `.env` 的 `HARNESS2_CODEX_*` 设置。其端口和生成的访问密钥存储在 `dependencies/codex/` 下，重启时复用。在安装、检查、改进、评判和报告时传入 `--substrate cx`：

```bash
harness2-setup lab --substrate cx
harness2-check --bench lab --substrate cx
harness2 --bench lab --substrate cx --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
```

WorkBuddy 在 Docker 容器内执行 Codex，因此桥接必须监听 `--host 0.0.0.0`；它还会打印 `HARNESS2_CODEX_CONTAINER_URL`。这会将桥接绑定到所有网络接口；请限制对预期客户端的访问。

要使用其他 Responses API 端点，直接设置 `HARNESS2_CODEX_BASE_URL`、`HARNESS2_CODEX_API_KEY` 和 `HARNESS2_CODEX_MODEL`。安装会将端点和模型记录在 `dependencies/codex/home/config.toml` 中；更改任一项后需重新运行安装。在此之前，`harness2-check` 会报告配置已过期。

Codex 运行时禁用沙箱。评估前请查看[执行器网络限制](EXPERIMENTS.md#web-access)。

## 安装期间的网络访问

安装从以下主机下载依赖：

| 主机 | 用途 |
|---|---|
| `github.com` | 固定版本的上游检出 |
| `registry.npmjs.org` | 固定版本的 Bun 运行时和 Codex CLI，以及 `bun install` 解析的依赖 |
| `huggingface.co` 及其 CDN | JobBench 数据和 WorkBuddy 子集归档 |
| Docker 镜像仓库 | WorkBuddy 容器镜像 |
| `astral.sh` | 主机没有系统 Python 3.12 时的 CPython 3.12 |

配置网络访问时，使用 `harness2-setup <bench> --dry-run` 查看安装命令。实验还会访问 `.env` 中配置的模型端点。安装下载与执行器 Web 访问的要求不同；参见[评估期间的 Web 访问](EXPERIMENTS.md#web-access)。

## Wheel 安装

Wheel 仅包含 `harness2` 包。任务划分器 `python scripts/split_tasks.py` 需要此源码树。使用 Wheel 安装时，请在专用目录中工作：`.env`、`dependencies/` 和 `runs/` 都在该目录下解析。