---
title: "[新サービス] DuckDB を複数マシンで分散実行する拡張機能 DuckDB Scales の技術解説 #AWSreInvent"
source: "DevelopersIO"
category: "it"
published: 2026-12-05T16:23:02
url: https://dev.classmethod.jp/articles/20261201-duckdb-scales/
---

# [新サービス] DuckDB を複数マシンで分散実行する拡張機能 DuckDB Scales の技術解説 #AWSreInvent

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月05日 16:23
- **URL**: [https://dev.classmethod.jp/articles/20261201-duckdb-scales/](https://dev.classmethod.jp/articles/20261201-duckdb-scales/)

## 概要

1 つのクエリを複数のマシンで分散実行する DuckDB の拡張機能 DuckDB Scales が、Amazon Athena のプレビューで使えるようになりました。DuckLabs の測定では 100 TB の TPC-H を 256 ワーカーで中央値 57.1 秒で実行しています。仕組みとベンチマークを図で解説します。

---

*この記事は自動収集システムによって保存されました。*
