---
title: "Glue（Python Shell）で動かしていた Snowflake ロードジョブを ECS Fargate に移してみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-30T00:30:05
url: https://dev.classmethod.jp/articles/fargate-snowlake-load-dms-parquet/
---

# Glue（Python Shell）で動かしていた Snowflake ロードジョブを ECS Fargate に移してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月30日 00:30
- **URL**: [https://dev.classmethod.jp/articles/fargate-snowlake-load-dms-parquet/](https://dev.classmethod.jp/articles/fargate-snowlake-load-dms-parquet/)

## 概要

AWS Glue の Python Shell で動かしていた Snowflake ロードジョブを、ECS Fargate に移行してみました。Python バージョンの制限を解放し、シンプルな処理は小さいタスクで実行できるよう、疎結合でシンプルな設計を含めて紹介します。

---

*この記事は自動収集システムによって保存されました。*
