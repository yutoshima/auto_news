---
title: "FastAPI 標準の OpenTelemetry サポートを使って CloudWatch にトレースを送ってみた"
source: "DevelopersIO"
category: "it"
published: 2027-01-01T12:57:39
url: https://dev.classmethod.jp/articles/fastapi-opentelemetry-cloudwatch/
---

# FastAPI 標準の OpenTelemetry サポートを使って CloudWatch にトレースを送ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2027年01月01日 12:57
- **URL**: [https://dev.classmethod.jp/articles/fastapi-opentelemetry-cloudwatch/](https://dev.classmethod.jp/articles/fastapi-opentelemetry-cloudwatch/)

## 概要

FastAPI 0.142.0 で標準サポートされた OpenTelemetry を使い、トレースを Amazon CloudWatch に送って確認してみました。`Depends` の処理時間など、API のボトルネックが可視化できます。

---

*この記事は自動収集システムによって保存されました。*
