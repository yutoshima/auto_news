---
title: "Lambda 関数から RDS for PostgreSQL への接続が切れたときだけ、回数に上限を付けて再接続してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-04T23:00:12
url: https://dev.classmethod.jp/articles/lambda-rds-postgresql-reconnect-on-connection-error-limited/
---

# Lambda 関数から RDS for PostgreSQL への接続が切れたときだけ、回数に上限を付けて再接続してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月04日 23:00
- **URL**: [https://dev.classmethod.jp/articles/lambda-rds-postgresql-reconnect-on-connection-error-limited/](https://dev.classmethod.jp/articles/lambda-rds-postgresql-reconnect-on-connection-error-limited/)

## 概要

Lambda から RDS for PostgreSQL への接続が切れたときの見分け方と、上限ありで再接続する実装方法を紹介します。DB の再起動や接続の打ち切り後にエラーが続くのを防ぐため、SQLSTATE とネットワークエラーのコードを使った対応を試してみました。

---

*この記事は自動収集システムによって保存されました。*
