---
title: "CloudWatch LogsのIAMポリシーでARN末尾が `:*` だけの場合、2027/4/26以降に拒否される操作が出てくるそうなので情報を整理してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T07:20:12
url: https://dev.classmethod.jp/articles/cloudwatch-logs-iam-log-group-arn/
---

# CloudWatch LogsのIAMポリシーでARN末尾が `:*` だけの場合、2027/4/26以降に拒否される操作が出てくるそうなので情報を整理してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 07:20
- **URL**: [https://dev.classmethod.jp/articles/cloudwatch-logs-iam-log-group-arn/](https://dev.classmethod.jp/articles/cloudwatch-logs-iam-log-group-arn/)

## 概要

2027年4月に予定されているCloudWatch Logs のIAM権限判定の変更について、公式ドキュメントをベースにまとめました。ロググループとログストリームのARN指定が厳密化され、現在のポリシーが通らなくなる可能性があります。影響を受けるかの判定方法と修正案を紹介します。

---

*この記事は自動収集システムによって保存されました。*
