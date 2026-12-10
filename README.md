# NLP 课程报告 LoRA 权重

本仓库发布课程报告中使用的 19 个 LoRA 适配器权重。基础模型为 Qwen/Qwen3-1.7B。
配置、数据和代码位于课程报告复现包；本仓库不包含训练数据或原始评测日志。

[权重下载 Release](https://github.com/EveyRYR/nlp_class_project/releases/tag/course-report-weights-v1)

| 实验 | 文件 |
|---|---|
| 单轮正例微调 | [rq2-single-positive.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq2-single-positive.safetensors) |
| 混合数据微调 | [rq2-mixed.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq2-mixed.safetensors) |
| UCW，累计 800 条轨迹 | [rq3-ucw-800.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-ucw-800.safetensors) |
| UCW，累计 4000 条轨迹 | [rq3-ucw-4000.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-ucw-4000.safetensors) |
| FCW，累计 800 条轨迹 | [rq3-fcw-800.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-800.safetensors) |
| FCW，累计 4000 条轨迹 | [rq3-fcw-4000.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-4000.safetensors) |
| UCW，LR 1e-4，累计 704 条轨迹 | [rq3-hyper-ucw-1e-4-704.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-hyper-ucw-1e-4-704.safetensors) |
| UCW，LR 2e-5，累计 400 条轨迹 | [rq3-hyper-ucw-2e-5-400.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-hyper-ucw-2e-5-400.safetensors) |
| UCW，LR 5e-5，累计 704 条轨迹 | [rq3-hyper-ucw-5e-5-704.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-hyper-ucw-5e-5-704.safetensors) |
| FCW，LR 1e-4，累计 800 条轨迹 | [rq3-hyper-fcw-1e-4-800.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-hyper-fcw-1e-4-800.safetensors) |
| FCW，LR 2e-5，累计 800 条轨迹 | [rq3-hyper-fcw-2e-5-800.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-hyper-fcw-2e-5-800.safetensors) |
| FCW，LR 5e-5，累计 704 条轨迹 | [rq3-hyper-fcw-5e-5-704.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-hyper-fcw-5e-5-704.safetensors) |
| FCW + EA，新增 48 条 | [rq3-fcw-ea-48.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-48.safetensors) |
| FCW + EA + ST，新增 48 条 | [rq3-fcw-ea-st-48.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-st-48.safetensors) |
| FCW + EA + ST + MTR，新增 8 条 | [rq3-fcw-ea-st-mtr-8.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-st-mtr-8.safetensors) |
| FCW + EA + ST + MTR，新增 280 条 | [rq3-fcw-ea-st-mtr-280.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-st-mtr-280.safetensors) |
| FCW + EA + ST + MTR，新增 400 条 | [rq3-fcw-ea-st-mtr-400.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-st-mtr-400.safetensors) |
| FCW + EA + ST + MTR，新增 48 条 | [rq3-fcw-ea-st-mtr-48.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-st-mtr-48.safetensors) |
| FCW + EA + MTR，新增 48 条 | [rq3-fcw-ea-mtr-48.safetensors](https://github.com/EveyRYR/nlp_class_project/releases/download/course-report-weights-v1/rq3-fcw-ea-mtr-48.safetensors) |

每个权重的 SHA-256 和复现包内目标路径见 weights_manifest.json。
