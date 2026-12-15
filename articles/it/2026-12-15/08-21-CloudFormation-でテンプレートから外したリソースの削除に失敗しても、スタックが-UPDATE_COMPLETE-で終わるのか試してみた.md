---
title: "CloudFormation でテンプレートから外したリソースの削除に失敗しても、スタックが UPDATE_COMPLETE で終わるのか試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-15T08:21:35
url: https://dev.classmethod.jp/articles/cloudformation-delete-failed-update-complete/
---

# CloudFormation でテンプレートから外したリソースの削除に失敗しても、スタックが UPDATE_COMPLETE で終わるのか試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月15日 08:21
- **URL**: [https://dev.classmethod.jp/articles/cloudformation-delete-failed-update-complete/](https://dev.classmethod.jp/articles/cloudformation-delete-failed-update-complete/)

## 概要

CloudFormation でテンプレートから外したリソースの削除に失敗すると、スタックはロールバックせず UPDATE_COMPLETE で終わります。S3 バケットで試して、DELETE_FAILED が 3 回出る流れと、残ったリソースの扱い、StackStatusReason での気づき方を確認しました。

---

*この記事は自動収集システムによって保存されました。*
