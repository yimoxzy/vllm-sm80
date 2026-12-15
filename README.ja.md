# vLLM SM80

これは [yimoxzy が保守する配布版](https://github.com/yimoxzy/vllm-sm80)です。[canoziia/vllm-sm80](https://github.com/canoziia/vllm-sm80)を基盤とし、リクエストのキャンセルとKV転送完了の競合に対処するため、vLLM SchedulerとLMCacheに対応する修正を適用しています。

**言語： [简体中文](README.zh-CN.md) · [English](README.md) · 日本語（現在）**

[Issue #12](https://github.com/canoziia/vllm-sm80/issues/12) · [v1.0.0 リリース](https://github.com/yimoxzy/vllm-sm80/releases/tag/v1.0.0) · [Docker ビルド](https://github.com/yimoxzy/vllm-sm80/actions/workflows/docker-publish.yml)

## 8×A100 80GB：TP8とPDの性能比較

同じ8×A100のテスト構成で、DeepSeek V4.1 FlashのTP8単一インスタンスとPD（Prefill 2基、Decode 6基）を比較しました。**同時実行数256では、PDの生成スループットが59～60%向上しました。** 別途実施した999,541トークンのコールド入力では、最初のトークンまでの時間が**543秒から190秒**になりました。

[![同時実行数256の生成スループット。文章はTP8の1,337からPDの2,134 tokens/s、コードは1,891から3,007 tokens/s。](docs/BENCHMARKS-YIMOXZY-A100-2-throughput.svg)](docs/BENCHMARKS-TP8-vs-PD.ja.md)

**初回トークン遅延が一律に改善するわけではありません。** 同時実行数256の文章ワークロードではP95が17.25秒から18.97秒に増加し、コードでは17.20秒から14.03秒に短縮しました。

[TP8とPDの比較結果、テスト環境と条件 →](docs/BENCHMARKS-TP8-vs-PD.ja.md)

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

## 測定上の注意

ここで示すのは、A100-2の単一の運用記録です。TP8とPDを各1回実行しており、個別の最適化の効果を切り分けるものではありません。他のハードウェアやトラフィックでの性能保証でもありません。PDの同時実行数96におけるTP8比較値、リクエスト単位の生トレース、ベンチマークドライバーは保存されていません。実運用テレメトリーは別日のもので、制御されたベンチマークではありません。

これは単一のテスト環境におけるTP8とPD全体の構成比較で、各構成を1回ずつ測定しています。特定の最適化の寄与を分離するものでも、他のハードウェアやワークロードでの性能保証でもありません。PDの同時実行数96におけるTP8比較値、リクエストごとの生トレース、ベンチマークドライバーは保存されていません。
