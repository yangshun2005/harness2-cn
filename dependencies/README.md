# 第三方代码与数据

基准测试工具下载到此目录，并排除在版本控制之外。版本固定信息定义在 `harness2/config.py` 中；安装命令见[基准测试指南](../docs/BENCHMARKS.md)。

| 上游 | 许可证 | 发布版本集成 |
|---|---|---|
| [Job-Bench/job-bench-eval](https://github.com/Job-Bench/job-bench-eval) | Apache 2.0 | 衍生的 Codex shell 运行器、基线测试框架和评判补丁 |
| [harveyai/harvey-labs](https://github.com/harveyai/harvey-labs) | MIT | 衍生的 LAB 运行器和 Vertex 评判补丁 |
| [Tencent/workbuddy-bench](https://github.com/Tencent/workbuddy-bench) | 腾讯自定义许可证 | 衍生的 Harbor 智能体、测试框架配置和运行时补丁 |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | MIT | 运行时依赖和兼容性补丁 |

WorkBuddy 许可证包含一项关于在欧盟境内使用的地域限制。衍生的运行器、补丁以及涵盖它们的上游许可证声明均打包在 [`third_party/`](../third_party/README.md) 中。

数据集许可证与软件许可证相互独立。数据从其上游分发渠道下载，不在 Harness² 中再分发。生成的模型配置、云凭据、本地任务分区和运行产物均不属于发布版本资产。

参见[版本固定与补丁用途](PINNED.md)。