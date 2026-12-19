# 更新日志

Cloud Bench —— 云服务器性能评测脚本、方法论文档与开放数据集。
格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### 变更

- README 的档位耗时明确标注来自无业务负载的腾讯云 4C4G 实例实测，并补充 `stage-status.tsv` 可用于对照当前机器的实际阶段耗时。

### 新增

- 采用 [Apache License 2.0](LICENSE)，替换此前"无许可证（保留所有权利）"的状态。

## [初始记录] - 2026-11-09

本文件自此版本开始建立；此前的变更记录见 `HANDOFF.md` 的日期分段与 git 历史。

### 新增

- 统一评测脚本 `scripts/cloud-benchmark.sh`：CPU / 磁盘 / 内存 / 网络 / PTS 组合测试。
- 可重复批次：`--repeat N`、`--at`、`--batch` 与 `collection` 状态机。
- 结果解析与汇总：`bench_metrics.py`、`to-result.py`、`cloud-benchmark-summarize.py`。
- 方法论文档 `docs/methodology.md` 与踩坑记录 `docs/pitfalls.md`。
- 测试：`tests/` 下覆盖 shell 批次、采集与指标解析的 pytest 用例；CI 执行
  shellcheck / `py_compile` / unittest。
