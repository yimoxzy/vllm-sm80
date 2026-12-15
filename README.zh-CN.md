# vLLM SM80

这是 [yimoxzy 维护的发行版](https://github.com/yimoxzy/vllm-sm80)，源自 [canoziia/vllm-sm80](https://github.com/canoziia/vllm-sm80)，在 vLLM 和 LMCache 两侧配套修复了取消请求与 KV 传输完成的竞态。

**语言：简体中文（当前） · [English](README.md) · [日本語](README.ja.md)**

[故障 Issue #12](https://github.com/canoziia/vllm-sm80/issues/12) · [v1.0.0 发布说明](https://github.com/yimoxzy/vllm-sm80/releases/tag/v1.0.0) · [Docker 构建状态](https://github.com/yimoxzy/vllm-sm80/actions/workflows/docker-publish.yml)

## 8×A100 80GB 上的 TP8 与 PD 分离性能对比

在 8 个并发档位中，PD 分离的两项吞吐峰值都出现在 **96 并发**，散文 **2,418 tok/s**，代码 **3,388 tok/s**。到 256 并发时，PD 吞吐仍比 TP8 高 **59%～60%**。

[![散文和代码在 8 个并发档位的 TP8、PD 输出吞吐对比](docs/BENCHMARKS-TP8-vs-PD-throughput.svg)](docs/BENCHMARKS-TP8-vs-PD.zh-CN.md)

256 并发下，代码的 P95 首字延迟从 17.20 秒降到 14.03 秒，散文则从 17.25 秒升到 18.97 秒。 [逐档查看吞吐、P95 首字延迟和长上下文实测 →](docs/BENCHMARKS-TP8-vs-PD.zh-CN.md)

## 预构建镜像（GHCR）

以下镜像支持 DeepSeek 不同的并行拆分方式。生产部署建议使用正式版本标签，并配合 Release 中的摘要固定镜像。

- **vLLM SM80**：`ghcr.io/yimoxzy/vllm-sm80:v1.0.0`
- **共享 LMCache Server**：`ghcr.io/yimoxzy/vllm-sm80/lmcache-server:v1.0.0`
- **PD 分离 Router**：`ghcr.io/yimoxzy/vllm-sm80/vllm-router:v1.0.0`

## 模型与部署

本仓库同时提供 DeepSeek V4.1 Flash 的部署示例。上游报告的其他性能数字（单流 278～719 token/s、并发 32 时 2.0～4.3K token/s、最大 Prefill 12.9K token/s）来自 [canoziia 上游基准测试](https://github.com/canoziia/vllm-sm80)，与上方的 A100 实测是不同的测试记录。

- [DeepSeek V4.1 Flash 部署指南](models/deepseek-v4.1-flash/README.md)
- [TP8 与 PD 性能报告](docs/BENCHMARKS-TP8-vs-PD.zh-CN.md)
- [仓库发行与维护指南](RELEASE.md)
- [GitHub Releases](https://github.com/yimoxzy/vllm-sm80/releases)
