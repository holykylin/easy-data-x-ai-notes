# 第 09 次笔记：AI 代跑的 P5 实验附件

执行日期为 2026-12-11，执行者为 Codex AI。所有结果来自课程默认的规则型 Mock Knowledge Agent 和示例 ROI 参数，未调用真实 LLM 或外部数据库，不代表学习者独立完成实验或真实业务效果。

| 文件 | 内容 |
| --- | --- |
| [evaluation_report.md](evaluation_report.md) | 30 条离线样本的分层指标与逐题明细 |
| [evaluation_report.json](evaluation_report.json) | 完整逐题回答、结果标记和汇总指标 |
| [roi_report.md](roi_report.md) | 教学假设下的三情景 ROI 计算报告 |
| [roi_report.json](roi_report.json) | ROI 机器可读结果 |
| [scenario_comparison.csv](scenario_comparison.csv) | 保守、基准、乐观三情景对比 |
| [api_metrics.prom](api_metrics.prom) | 100 次演示请求后，本地 `/metrics` 的原始输出 |
| [run_metadata.json](run_metadata.json) | 运行范围、计数器、课程提交、Python 与依赖版本、输入文件 SHA-256 |

离线样本中的 `behavior_correct` 检查是否符合数据集预设行为；预设的幻觉分支也可能得到 `true`，因此行为一致率不能代替回答准确率或业务成功率。延迟、Token 和成本的 Agent 字段为 Mock 估算。API 请求延迟 Histogram 则由本地请求处理过程采集，也不代表真实模型服务延迟。

100 次请求由七类固定流量轮转构成，包含大量人为失败，不能与 30 条离线集的比例直接比较。ROI 使用 YAML 示例假设计算，未使用此次 API 流量拟合真实运营收益。

本次未启动 Prometheus / Grafana / LangSmith，未执行 I8 的 LoCoMo、LoCoMo Plus、SWE-bench Pro 或 Harbor E2E。

[返回第 09 次笔记](../../notes/09-2026-12-11-p5-d5-i8.md)
