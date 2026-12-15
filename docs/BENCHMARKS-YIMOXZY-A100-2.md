# DeepSeek V4.1 Flash on 8× A100 80GB: TP8 vs PD

**Language: [简体中文](BENCHMARKS-YIMOXZY-A100-2.zh-CN.md) · English (current) · [日本語](BENCHMARKS-YIMOXZY-A100-2.ja.md) · [Project overview](../README.md)**

At 256 concurrent requests, splitting prefill and decode increased aggregate output throughput by **59–60%**. The effect on P95 time to first token (TTFT) depended on the workload. Code improved by 3.17 s, while prose took 1.72 s longer.

> These results come from our deployment records dated December 14, 2026. They predate the v1.0.0 release and its cancellation fix. We did not benchmark the performance impact of the fix.

## Test system and configurations

| Component | Configuration |
|---|---|
| Hardware | 8× NVIDIA A100-SXM4-80GB with NVLink, 128 CPU cores, 1,007 GB RAM |
| System | Ubuntu 22.04.4, driver 580.105.08, CUDA 13.0 |
| Checkpoint | DeepSeek-V4.1-Flash-1017, 476 GB of weights, 1,048,576-token context limit |
| TP8 | One vLLM instance with tensor parallel size 8 |
| PD 2P+6D | Two prefill GPUs and six decode GPUs with the LMCache MP connector and router |

Both deployments used the same host, checkpoint and synthetic workloads. Each configuration ran once. The comparison covers the complete serving configurations, so the results cannot isolate the effect of any one optimization.

## Concurrent short-request throughput

Throughput is aggregate generated tokens per second across the server. The short prose and code workloads are separate from the long-context dialogue tests below. The configured context limit does not indicate the length of each short request.

| Concurrent requests | Workload | TP8 (tok/s) | PD 2P+6D (tok/s) | PD change vs. TP8 |
|---:|---|---:|---:|---:|
| 256 | Prose | 1,337 | 2,134 | +59.6% |
| 256 | Code | 1,891 | 3,007 | +59.0% |
| 96 | Prose | not recorded | 2,418 | TP8 comparison unavailable |
| 96 | Code | not recorded | 3,388 | TP8 comparison unavailable |

![Measured aggregate output throughput at concurrency 256](BENCHMARKS-YIMOXZY-A100-2-throughput.svg)

## Time to first token

The 95th percentile shows how long the slower requests waited for their first token.

| Concurrency | Workload | TP8 | PD 2P+6D | Interpretation |
|---:|---|---:|---:|---|
| 96 | Prose | not recorded | 3.25 s | PD result only |
| 96 | Code | not recorded | 3.01 s | PD result only |
| 256 | Prose | 17.25 s | 18.97 s | PD is 1.72 s (10.0%) slower in this cell |
| 256 | Code | 17.20 s | 14.03 s | PD is 3.17 s (18.4%) faster in this cell |

PD at concurrency 96 delivered higher throughput and lower P95 latency than PD at 256 for both workloads. We did not measure enough concurrency levels to identify the optimum.

## Long-context and dialogue checks

| Scenario | TP8 | PD 2P+6D | Recorded outcome |
|---|---:|---:|---|
| Cold first token for a 999,541-token input | 543 s | 190 s | PD first-token time was 65.0% lower (2.86× ratio) |
| Retrieval at the 1,047,611-token boundary | not recorded | passed | PD boundary retrieval succeeded |
| Eight-turn follow-up dialogue, first-token times | 4.95–10.37 s | 4.08–6.25 s | Only the observed ranges were available |
| Four branches sharing a prefix, whole batch completion | 10.89 s | 7.03 s | PD batch time was 35.4% lower |
| Thirteen-round tool dialogue | not recorded | passed, median follow-up 4.3 s | Functional check |

The deployment record also reports **0 errors across 1,561 synthetic requests**. It does not give a per-configuration error breakdown.

## Production telemetry — 2026-12-13

The following PD counters cover one day of live traffic. There was no simultaneous TP8 comparison. The traffic mix and concurrency differed from the synthetic runs.

| Metric | Recorded value |
|---|---:|
| Inference requests | 14,533 |
| Non-200 HTTP responses | 0 |
| 5xx / OOM / crash / restart | 0 / 0 / 0 / 0 |
| Mean output throughput | 219.8 tok/s |
| Peak output throughput | 649 tok/s |
| TTFT P50 / P95 / P99 | 2.15 s / 18.2 s / 127.6 s |
| Decode cache hit rate | 95.2% |
| Prefill cache hit rate | 88.7% |
| Long-history direct-to-Decode ratio | 56.7% |

The zero-error window ended before the Prefill crashes on December 14 and 15. See [incident #12](https://github.com/canoziia/vllm-sm80/issues/12), the [scheduler change](https://github.com/canoziia/vllm-sm80/pull/13) and the [LMCache change](https://github.com/canoziia/vllm-sm80/pull/14).

## Reproduce and interpret

See the [DeepSeek V4.1 Flash deployment guide](../models/deepseek-v4.1-flash/README.md) for example configurations. Exact reproduction would require the original benchmark driver and per-request traces, which are not included here.

For a comparable run, record the model and image digests, GPU interconnect, parallelism, cache configuration and warm-up state. Report input and output token distributions, concurrency, client timeout, test duration, request errors, aggregate output throughput and TTFT percentiles.

[Back to the project overview](../README.md)
