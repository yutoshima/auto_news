---
title: "Amazon OpenSearch Service Optimized エンジンでインデックスを S3 Tables に公開してみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-28T10:02:56
url: https://dev.classmethod.jp/articles/opensearch-publish-indices-s3-tables/
---

# Amazon OpenSearch Service Optimized エンジンでインデックスを S3 Tables に公開してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 10:02
- **URL**: [https://dev.classmethod.jp/articles/opensearch-publish-indices-s3-tables/](https://dev.classmethod.jp/articles/opensearch-publish-indices-s3-tables/)

## 概要

index を公開してできたテーブルを、DuckDB から S3 Tables の table bucket を指定して、集計クエリで照会できました。catalog publishing を有効にした domain の作成から、公開、DuckDB での照会までのコマンドと設定を紹介します。

---

*この記事は自動収集システムによって保存されました。*
