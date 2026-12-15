# vLLM SM80

这是 [yimoxzy 维护的发行版](https://github.com/yimoxzy/vllm-sm80)，源自 [canoziia/vllm-sm80](https://github.com/canoziia/vllm-sm80)，在 vLLM 和 LMCache 两侧配套修复了取消请求与 KV 传输完成的竞态。

**语言：简体中文（当前） · [English](README.md) · [日本語](README.ja.md)**

[故障 Issue #12](https://github.com/canoziia/vllm-sm80/issues/12) · [v1.0.0 发布说明](https://github.com/yimoxzy/vllm-sm80/releases/tag/v1.0.0) · [Docker 构建状态](https://github.com/yimoxzy/vllm-sm80/actions/workflows/docker-publish.yml)

## 8×A100 80GB：TP8 与 PD 性能对比

在相同的 8×A100 测试环境下，对 DeepSeek V4.1 Flash 的 TP8 单实例与 PD（2 张 Prefill、6 张 Decode）部署进行了比较。**256 并发时，PD 输出吞吐量提高了 59%～60%。** 另一次 999,541 token 冷启动测试中，首字从 **543 秒降至 190 秒**。

[![256 并发下的输出吞吐量：散文 TP8 为 1,337、PD 为 2,134 token/s；代码 TP8 为 1,891、PD 为 3,007 token/s。](docs/BENCHMARKS-YIMOXZY-A100-2-throughput.svg)](docs/BENCHMARKS-YIMOXZY-A100-2.zh-CN.md)

**首字延迟并非全面下降：** 256 并发散文负载 P95 从 17.25 秒增至 18.97 秒；代码负载则从 17.20 秒降至 14.03 秒。

[查看完整 TP8 与 PD 性能对比及测试条件 →](docs/BENCHMARKS-TP8-vs-PD.zh-CN.md)

## 预构建镜像（GHCR）

以下镜像支持 DeepSeek 不同的并行拆分方式。生产部署建议使用正式版本标签，并配合 Release 中的摘要固定镜像。

- **vLLM SM80**：`ghcr.io/yimoxzy/vllm-sm80:v1.0.0`
- **共享 LMCache Server**：`ghcr.io/yimoxzy/vllm-sm80/lmcache-server:v1.0.0`
- **PD 分离 Router**：`ghcr.io/yimoxzy/vllm-sm80/vllm-router:v1.0.0`

## 模型与部署

本仓库同时提供 DeepSeek V4.1 Flash 的部署示例。上游报告的其他性能数字（单流 278～719 token/s、并发 32 时 2.0～4.3K token/s、最大 Prefill 12.9K token/s）来自 [canoziia 上游基准测试](https://github.com/canoziia/vllm-sm80)，与上方的 A100 实测是不同的测试记录。

- [DeepSeek V4.1 Flash 部署指南](models/deepseek-v4.1-flash/README.md)
- [性能报告与测量口径](docs/BENCHMARKS-YIMOXZY-A100-2.zh-CN.md)
- [仓库发行与维护指南](RELEASE.md)
- [GitHub Releases](https://github.com/yimoxzy/vllm-sm80/releases)

## 测试说明

这是一次基于单个测试环境的 TP8 与 PD 整体配置对比；每种配置各运行一次，不能据此分离某个优化项的独立影响，也不代表其他硬件或负载下的性能保证。PD 并发 96 的 TP8 对照值、逐请求原始轨迹和基准驱动程序未保留。
