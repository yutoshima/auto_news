---
title: "Claude Sonnet 5.5から5.6に切り替えると構造化出力の挙動がどう変わるのか、Amazon Bedrockで確認してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-26T05:12:43
url: https://dev.classmethod.jp/articles/claude-sonnet-5-6-vs-5-5-structured-outputs-bedrock/
---

# Claude Sonnet 5.5から5.6に切り替えると構造化出力の挙動がどう変わるのか、Amazon Bedrockで確認してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月26日 05:12
- **URL**: [https://dev.classmethod.jp/articles/claude-sonnet-5-6-vs-5-5-structured-outputs-bedrock/](https://dev.classmethod.jp/articles/claude-sonnet-5-6-vs-5-5-structured-outputs-bedrock/)

## 概要

Amazon BedrockでClaude Sonnet 5.5と5.6に同じスキーマを送り、構造化出力の応答を比べました。5.6ではnullableが400エラーになり、入力にない必須項目を埋める値も変わります。nullを許可するスキーマへの直し方と、400エラーの原因をメッセージで見分けるコードを紹介します。

---

*この記事は自動収集システムによって保存されました。*
