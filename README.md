**English** | [中文](#chinese)

<a id="top"></a>

# Cloud Bench

A repeatable benchmarking toolkit for small cloud servers. It focuses on things quick benchmark scripts often miss: disk tail latency, CPU steal under load, and the difference between physical cores and hyperthreads.

This repository contains only the measurement scripts and methodology. Results stay on your machine unless you explicitly submit them to a server.

## What it measures

- fio random and sequential disk tests, including p99 and p99.9 latency
- CPU steal time while the machine is fully loaded with stress-ng
- physical cores, hyperthreads, virtualization type, and AVX/AVX-512 support
- sysbench CPU and memory throughput
- Speedtest and optional cross-machine iperf3 network tests
- optional YABS and Phoronix Test Suite runs for cross-checking

Raw output is kept with every run, so reported numbers can be checked and recalculated.

## Quick start

First configure passwordless SSH access to the target machine and give it an alias in `~/.ssh/config`. Then:

```bash
git clone https://github.com/holtwood-projects/cloud-bench.git
cd cloud-bench

cp results/hosts.tsv.example results/hosts.tsv
# edit results/hosts.tsv; columns are documented in the template

./scripts/cloud-benchmark.sh run --name mycloud-2c2g-01
```

The default `quick` profile is designed to take about 16 minutes; treat that as an estimate, not a guarantee. Long tasks run on the remote machine in tmux, or through `setsid`/`nohup` if tmux is unavailable, so an SSH disconnect does not stop the benchmark.

Check progress and collect the artifacts:

```bash
./scripts/cloud-benchmark.sh status  --name mycloud-2c2g-01
./scripts/cloud-benchmark.sh collect --name mycloud-2c2g-01
./scripts/cloud-benchmark.sh report  --name mycloud-2c2g-01
```

Results are stored under `results/<name>/<run_id>/`. `status` and `collect` use the latest run by default; use `--run <id>` for an older run.

For a less noisy sample, run several independent passes sequentially:

```bash
./scripts/cloud-benchmark.sh run --name mycloud-2c2g-01 --repeat 3
./scripts/cloud-benchmark.sh status  --name mycloud-2c2g-01 --batch <batch_id>
./scripts/cloud-benchmark.sh collect --name mycloud-2c2g-01 --batch <batch_id>
./scripts/cloud-benchmark.sh report  --name mycloud-2c2g-01 --batch <batch_id>
```

Batch reports keep medians in `metrics` and distribution details in `samples` (`median`, `p95`, `min`, `max`, `n`). Runs are sequential rather than concurrent so the measurements do not interfere with each other.

## Profiles

| Profile | Content | Typical time |
| --- | --- | --- |
| `quick` (default) | environment, dependencies, fio, sysbench, 5-minute stress test, network | about 16 minutes |
| `standard` | quick plus YABS and PTS 7-Zip/Redis | about 40 minutes |
| `full` | all stages, including the Linux-kernel build test | about 2.5 hours |

These durations come from measurements on an otherwise idle Tencent Cloud 4C4G instance. Treat them as planning numbers, not guarantees: CPU performance, disk speed, package mirrors, and PTS download time can all change the total. Each run also writes per-stage start and finish times to `stage-status.tsv`, so you can compare the estimate with the machine you actually measured.

Useful overrides:

```bash
./scripts/cloud-benchmark.sh run --name HOST --profile standard
./scripts/cloud-benchmark.sh run --name HOST --stages env,deps,fio
./scripts/cloud-benchmark.sh run --name HOST --stress-mins 20
./scripts/cloud-benchmark.sh run --name HOST --at 23:30    # schedule on the remote host
```

Additional commands:

```bash
./scripts/cloud-benchmark.sh iperf --a host-a --b host-b   # cross-machine network test
./scripts/cloud-benchmark.sh summarize                     # write results/summary/compare.{csv,md}
```

The full methodology, exact parameters, and caveats for comparing machines are in [docs/methodology.md](docs/methodology.md). Practical failure modes are recorded in [docs/pitfalls.md](docs/pitfalls.md).

## Data and submission

Nothing is uploaded automatically. `results/` is ignored by git because it can contain IP addresses, hostnames, prices, and workload notes. Use `CB_RESULTS_DIR` if you want the results outside this repository.

A result can be submitted explicitly to a compatible Cloud Bench server:

```bash
export BENCH_API_KEY=xxx
./scripts/cloud-benchmark.sh submit --name mycloud-2c2g-01 --api https://bench.example.com --dry-run
./scripts/cloud-benchmark.sh submit --name mycloud-2c2g-01 --api https://bench.example.com
```

Always use `--dry-run` first to inspect the JSON. Prefer the environment variable over `--key`, because command-line secrets remain in shell history. No public submission endpoint is included in this repository.

## Development

```bash
bash -n scripts/cloud-benchmark.sh
shellcheck -S warning scripts/cloud-benchmark.sh
python3 -m py_compile scripts/*.py
python3 -m unittest discover -s tests -v
git diff --check
```

The tests are offline mock tests. They cover metric parsing, run state handling, batch aggregation, and report generation; they do not replace validation on real hosts. Handover notes and design decisions are in [HANDOFF.md](HANDOFF.md).

## License

[Apache License 2.0](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# Cloud Bench

一套可复现的云服务器评测工具，主要面向轻量云主机。它关注的不是单纯“跑分高不高”，而是一些快速跑分脚本常漏掉的体验指标：磁盘长尾延迟、满载时的 CPU 被抢占程度，以及物理核和超线程的区别。

本仓库只包含评测脚本和方法论。除非你显式提交结果，否则数据一直留在自己的机器上。

## 测什么

- fio 随机 / 顺序磁盘测试，包含 p99 和 p99.9 延迟
- stress-ng 满载期间的 CPU steal time
- 物理核、超线程、虚拟化类型、AVX / AVX-512 指令集
- sysbench CPU 和内存吞吐
- Speedtest，以及可选的跨机 iperf3 网络测试
- 可选 YABS 和 Phoronix Test Suite，用来交叉验证

每次运行都会保留原始产物，因此报告里的数字可以复核、重算。

## 快速开始

先为目标机器配置 SSH 免密登录，并在 `~/.ssh/config` 里设置别名。然后：

```bash
git clone https://github.com/holtwood-projects/cloud-bench.git
cd cloud-bench

cp results/hosts.tsv.example results/hosts.tsv
# 编辑 results/hosts.tsv；列含义写在模板注释里

./scripts/cloud-benchmark.sh run --name mycloud-2c2g-01
```

默认 `quick` 档的设计目标是约 16 分钟，请把它当作估算而不是保证。长任务会在远端机器的 tmux 中执行；没有 tmux 时回退到 `setsid` / `nohup`，所以 SSH 断开不会中断测试。

查看进度并回收产物：

```bash
./scripts/cloud-benchmark.sh status  --name mycloud-2c2g-01
./scripts/cloud-benchmark.sh collect --name mycloud-2c2g-01
./scripts/cloud-benchmark.sh report  --name mycloud-2c2g-01
```

结果保存在 `results/<name>/<run_id>/`。`status` 和 `collect` 默认处理最近一次运行；查看旧运行时加 `--run <id>`。

想降低单次波动，可以顺序跑多次独立采样：

```bash
./scripts/cloud-benchmark.sh run --name mycloud-2c2g-01 --repeat 3
./scripts/cloud-benchmark.sh status  --name mycloud-2c2g-01 --batch <batch_id>
./scripts/cloud-benchmark.sh collect --name mycloud-2c2g-01 --batch <batch_id>
./scripts/cloud-benchmark.sh report  --name mycloud-2c2g-01 --batch <batch_id>
```

批次报告把中位数放在 `metrics`，分布信息放在 `samples`（`median`、`p95`、`min`、`max`、`n`）。多次运行是顺序执行的，避免几份压测互相污染。

## 档位

| 档位 | 内容 | 参考耗时 |
| --- | --- | --- |
| `quick`（默认） | 环境、依赖、fio、sysbench、5 分钟压测、网络 | 约 16 分钟 |
| `standard` | quick 加 YABS 和 PTS 7-Zip / Redis | 约 40 分钟 |
| `full` | 全部阶段，包括 Linux 内核编译测试 | 约 2.5 小时 |

这些数字来自一台无业务负载的腾讯云 4C4G 实例实测，只能作为计划参考，不是保证：CPU 性能、磁盘速度、软件源和 PTS 下载时间都会影响总耗时。每次运行还会把各阶段开始和结束时间写入 `stage-status.tsv`，可以拿当前机器的实测结果和参考值对照。

常用覆盖参数：

```bash
./scripts/cloud-benchmark.sh run --name HOST --profile standard
./scripts/cloud-benchmark.sh run --name HOST --stages env,deps,fio
./scripts/cloud-benchmark.sh run --name HOST --stress-mins 20
./scripts/cloud-benchmark.sh run --name HOST --at 23:30    # 在远端定时开始
```

其他命令：

```bash
./scripts/cloud-benchmark.sh iperf --a host-a --b host-b   # 跨机网络互测
./scripts/cloud-benchmark.sh summarize                     # 生成 results/summary/compare.{csv,md}
```

完整方法、准确参数和跨机对比注意事项见 [docs/methodology.md](docs/methodology.md)。实际踩过的坑记录在 [docs/pitfalls.md](docs/pitfalls.md)。

## 数据与提交

脚本不会自动上传任何内容。`results/` 已被 git 忽略，因为其中可能包含 IP、主机名、价格和业务备注。想把结果放在仓库外，可以设置 `CB_RESULTS_DIR`。

也可以显式提交到兼容的 Cloud Bench 服务端：

```bash
export BENCH_API_KEY=xxx
./scripts/cloud-benchmark.sh submit --name mycloud-2c2g-01 --api https://bench.example.com --dry-run
./scripts/cloud-benchmark.sh submit --name mycloud-2c2g-01 --api https://bench.example.com
```

请先用 `--dry-run` 检查将要提交的 JSON。优先使用环境变量而不是 `--key`，因为命令行里的密钥会留在 shell 历史中。本仓库不提供公共提交地址。

## 开发

```bash
bash -n scripts/cloud-benchmark.sh
shellcheck -S warning scripts/cloud-benchmark.sh
python3 -m py_compile scripts/*.py
python3 -m unittest discover -s tests -v
git diff --check
```

这些测试都是离线 mock，覆盖指标解析、运行状态、批次聚合和报告生成，但不能替代真机验收。交接说明和关键设计取舍在 [HANDOFF.md](HANDOFF.md)。

## 许可证

[Apache License 2.0](LICENSE)
