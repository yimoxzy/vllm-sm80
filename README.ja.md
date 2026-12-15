# vLLM SM80

これは [yimoxzy が保守する配布版](https://github.com/yimoxzy/vllm-sm80)です。[canoziia/vllm-sm80](https://github.com/canoziia/vllm-sm80)を基盤とし、リクエストのキャンセルとKV転送完了の競合に対処するため、vLLM SchedulerとLMCacheに対応する修正を適用しています。

**言語： [简体中文](README.zh-CN.md) · [English](README.md) · 日本語（現在）**

[Issue #12](https://github.com/canoziia/vllm-sm80/issues/12) · [v1.0.0 リリース](https://github.com/yimoxzy/vllm-sm80/releases/tag/v1.0.0) · [Docker ビルド](https://github.com/yimoxzy/vllm-sm80/actions/workflows/docker-publish.yml)

## A100 80GB 8基でのTP8とPD分離の性能比較

同時リクエスト数を8段階で比較しました。PDのスループットはどちらの負荷でも **96並列** で最も高く、文章で **2,418 tok/s**、コードで **3,388 tok/s** でした。256並列でもPDはTP8を **59～60%** 上回りました。

[![文章とコードの8段階の同時実行数別スループット比較](docs/BENCHMARKS-TP8-vs-PD-throughput.svg)](docs/BENCHMARKS-TP8-vs-PD.ja.md)

256並列では、最初のトークンまでの時間（P95）はコードで17.20秒から14.03秒に短縮し、文章では17.25秒から18.97秒に延びました。 [並列数別のスループット、P95と長文テストの結果 →](docs/BENCHMARKS-TP8-vs-PD.ja.md)

## GHCRの事前ビルド済みイメージ

正式リリースの同じバージョンを3つのコンポーネントに指定できます。再現可能な運用には、リリースページのダイジェストで固定してください。

- **vLLM SM80**: `ghcr.io/yimoxzy/vllm-sm80:v1.0.0`
- **共有LMCache Server**: `ghcr.io/yimoxzy/vllm-sm80/lmcache-server:v1.0.0`
- **PD分離Router**: `ghcr.io/yimoxzy/vllm-sm80/vllm-router:v1.0.0`

## モデルとデプロイ

DeepSeek V4.1 Flashのデプロイ例と構成も公開しています。上流が報告する別の性能値（単一ストリーム278～719 tokens/s、同時実行数32で2.0～4.3K tokens/s、Prefill最大12.9K tokens/s）は[canoziia上流のベンチマーク](https://github.com/canoziia/vllm-sm80)の値で、上記A100実測とは異なるテストです。

- [DeepSeek V4.1 Flash デプロイガイド](models/deepseek-v4.1-flash/README.md)
- [TP8とPDの性能比較レポート](docs/BENCHMARKS-TP8-vs-PD.ja.md)
- [メンテナンスとリリース手順](RELEASE.md)
- [GitHub Releases](https://github.com/yimoxzy/vllm-sm80/releases)
