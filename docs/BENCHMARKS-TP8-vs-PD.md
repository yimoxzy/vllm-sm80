# DeepSeek V4.1 Flash  ·  TP8 vs. PD on 8× A100 80 GB

**English** · [简体中文](BENCHMARKS-TP8-vs-PD.zh-CN.md) · [日本語](BENCHMARKS-TP8-vs-PD.ja.md) · [Project overview](../README.md)

Across eight concurrency levels, PD reached its highest measured throughput at **96 concurrent requests** for both prose (**2,418 tok/s**) and code (**3,388 tok/s**). At 256, PD delivered **59–60% more output tokens per second** than TP8.

![TP8 and PD throughput across eight concurrency levels for prose and code](BENCHMARKS-TP8-vs-PD-throughput.svg)

DeepSeek-V4.1-Flash-1017 on 8× A100-SXM4-80GB with NVLink. TP8 uses all eight GPUs for one tensor-parallel instance. PD uses two GPUs for prefill and six for decode with LMCache and a router.

Each row compares a single simultaneous batch per configuration, with **512 input and 192 output tokens per request** and separate cache salts. Throughput is total generated tokens divided by batch wall time. P95 TTFT is the nearest-rank 95th percentile in seconds. At concurrency 1, it is the single observation.

## Prose

| Concurrency | TP8 (tok/s) | PD (tok/s) | PD throughput vs TP8 | TP8 P95 TTFT (s) | PD P95 TTFT (s) |
|---:|---:|---:|---:|---:|---:|
| 1 | 155.06 | 146.48 | -5.5% | 0.336 | 0.331 |
| 8 | 349.85 | 627.60 | +79.4% | 0.824 | 0.769 |
| 24 | 542.56 | 1,198.16 | +120.8% | 1.635 | 1.357 |
| 48 | 688.00 | 1,849.19 | +168.8% | 3.025 | 1.765 |
| 96 | 1,016.65 | 2,418.33 | +137.9% | 6.154 | 3.246 |
| 144 | 1,174.83 | 1,960.82 | +66.9% | 9.122 | 9.845 |
| 192 | 1,226.63 | 2,247.31 | +83.2% | 12.154 | 11.650 |
| 256 | 1,336.88 | 2,134.23 | +59.6% | 17.250 | 18.967 |

## Code

| Concurrency | TP8 (tok/s) | PD (tok/s) | PD throughput vs TP8 | TP8 P95 TTFT (s) | PD P95 TTFT (s) |
|---:|---:|---:|---:|---:|---:|
| 1 | 150.22 | 288.94 | +92.3% | 0.200 | 0.191 |
| 8 | 688.51 | 1,079.03 | +56.7% | 0.730 | 0.561 |
| 24 | 936.85 | 1,973.19 | +110.6% | 1.783 | 1.139 |
| 48 | 1,163.70 | 2,863.80 | +146.1% | 3.189 | 1.638 |
| 96 | 1,569.90 | 3,388.36 | +115.8% | 6.101 | 3.015 |
| 144 | 1,755.67 | 3,029.62 | +72.6% | 9.075 | 7.345 |
| 192 | 1,812.92 | 3,224.72 | +77.9% | 12.184 | 8.834 |
| 256 | 1,890.56 | 3,006.92 | +59.0% | 17.199 | 14.025 |

At 256, PD reduced P95 time to first token for code (17.20 → 14.03 s) but increased it for prose (17.25 → 18.97 s).

## Long-context TTFT

These are separate single observations. The first case ran alongside three short requests. The second reused a cached prefix of about 1.025 million tokens. Compare TP8 and PD within each row.

| Input tokens | TP8 (s) | PD (s) | PD time saved |
|---:|---:|---:|---:|
| 999,541 | 543.24 | 189.89 | 65.0% |
| 1,047,611 | 25.69 | 17.15 | 33.3% |
