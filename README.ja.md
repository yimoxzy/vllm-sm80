# vLLM SM80

これは [yimoxzy が保守する配布版](https://github.com/yimoxzy/vllm-sm80)です。[canoziia/vllm-sm80](https://github.com/canoziia/vllm-sm80)を基盤とし、リクエストのキャンセルとKV転送完了の競合に対処するため、vLLM SchedulerとLMCacheに対応する修正を適用しています。

**言語： [简体中文](README.zh-CN.md) · [English](README.md) · 日本語（現在）**

[Issue #12](https://github.com/canoziia/vllm-sm80/issues/12) · [v1.0.0 リリース](https://github.com/yimoxzy/vllm-sm80/releases/tag/v1.0.0) · [Docker ビルド](https://github.com/yimoxzy/vllm-sm80/actions/workflows/docker-publish.yml)

## 8基のA100 80GBでの実測

同一の8基のGPUを使い、DeepSeek V4.1 FlashをTP8単一インスタンスとPD（Prefill 2基、Decode 6基）で比較しました。**同時実行数256では、PDの生成スループットが59～60%向上しました。** 別途実施した999,541トークンのコールド入力では、最初のトークンまでの時間が**543秒から190秒**になりました。

[![同時実行数256の生成スループット。文章はTP8の1,337からPDの2,134 tokens/s、コードは1,891から3,007 tokens/s。](BENCHMARKS-YIMOXZY-A100-2-throughput.svg)](BENCHMARKS-YIMOXZY-A100-2.ja.md)

**初回トークン遅延が一律に改善するわけではありません。** 同時実行数256の文章ワークロードではP95が17.25秒から18.97秒に増加し、コードでは17.20秒から14.03秒に短縮しました。これらはv1.0.0公開前の測定値です。

[テスト環境、条件、詳細結果、実運用データ →](BENCHMARKS-YIMOXZY-A100-2.ja.md)

## GHCRの事前ビルド済みイメージ

正式リリースの同じバージョンを3つのコンポーネントに指定できます。再現可能な運用には、リリースページのダイジェストで固定してください。

- **vLLM SM80**: `ghcr.io/yimoxzy/vllm-sm80:v1.0.0`
- **共有LMCache Server**: `ghcr.io/yimoxzy/vllm-sm80/lmcache-server:v1.0.0`
- **PD分離Router**: `ghcr.io/yimoxzy/vllm-sm80/vllm-router:v1.0.0`

## モデルとデプロイ

DeepSeek V4.1 Flashのデプロイ例と構成も公開しています。上流が報告する別の性能値（単一ストリーム278～719 tokens/s、同時実行数32で2.0～4.3K tokens/s、Prefill最大12.9K tokens/s）は[canoziia上流のベンチマーク](https://github.com/canoziia/vllm-sm80)の値で、上記A100実測とは異なるテストです。

- [DeepSeek V4.1 Flash デプロイガイド](models/deepseek-v4.1-flash/README.md)
- [完全な性能測定レポート](docs/BENCHMARKS-YIMOXZY-A100-2.ja.md)
- [メンテナンスとリリース手順](RELEASE.md)
- [GitHub Releases](https://github.com/yimoxzy/vllm-sm80/releases)

## 測定上の注意

ここで示すのは、A100-2の単一の運用記録です。TP8とPDを各1回実行しており、個別の最適化の効果を切り分けるものではありません。他のハードウェアやトラフィックでの性能保証でもありません。PDの同時実行数96におけるTP8比較値、リクエスト単位の生トレース、ベンチマークドライバーは保存されていません。実運用テレメトリーは別日のもので、制御されたベンチマークではありません。

2026-12-13の実運用記録は14,533件のリクエストで、HTTP非200応答は0件でした。**これは修正前の履歴データです。** 12月14日と15日にPrefillのクラッシュが確認されています。キャンセル時のKV完了順序に関する修正は、上流の[Scheduler PR #13](https://github.com/canoziia/vllm-sm80/pull/13)と[LMCache PR #14](https://github.com/canoziia/vllm-sm80/pull/14)で追跡中です。
