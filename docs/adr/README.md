# Architecture Decision Records (ADR)

このディレクトリには、本プロジェクトにおけるアーキテクチャ上の意思決定を記録した ADR（Architecture Decision Record）を格納しています。

## ADR とは

ADR は、ソフトウェアアーキテクチャに関する重要な意思決定とその背景・理由を記録するドキュメントです。
本プロジェクトでは [MADR (Markdown Any Decision Records)](https://adr.github.io/madr/) 形式を採用しています。

## ファイル命名規則

```
YYYY-MM-DD_タイトル.md
```

- 日付は作成日
- タイトルは英語の小文字、アンダースコア区切り

## ステータスの種類

| ステータス | 説明 |
|-----------|------|
| `proposed` | 提案段階 |
| `accepted` | 承認済み |
| `deprecated` | 廃止 |
| `superseded` | 他の ADR に置き換え |
