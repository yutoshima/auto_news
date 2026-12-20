---
title: "[新機能]Aurora PostgreSQL から Amazon S3 Tables へレプリケーションしたApache Iceberg テーブルを Snowflake から読めるか試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-19T10:21:19
url: https://dev.classmethod.jp/articles/aurora-postgresql-s3-tables-replication-snowflake/
---

# [新機能]Aurora PostgreSQL から Amazon S3 Tables へレプリケーションしたApache Iceberg テーブルを Snowflake から読めるか試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月19日 10:21
- **URL**: [https://dev.classmethod.jp/articles/aurora-postgresql-s3-tables-replication-snowflake/](https://dev.classmethod.jp/articles/aurora-postgresql-s3-tables-replication-snowflake/)

## 概要

Aurora PostgreSQL と S3 Tables、Snowflake を組み合わせた連携を実際に試してみました。equality delete の仕様により、Aurora から レプリケーションしたテーブルが Snowflake で どう見えるのか、その結果を紹介します。

---

*この記事は自動収集システムによって保存されました。*
