---
title: "CloudFormation で SecurityGroupEgress: [] と書いても、アウトバウンドの全許可ルールは消えません"
source: "DevelopersIO"
category: "it"
published: 2026-12-16T09:07:17
url: https://dev.classmethod.jp/articles/cloudformation-security-group-egress-empty-list/
---

# CloudFormation で SecurityGroupEgress: [] と書いても、アウトバウンドの全許可ルールは消えません

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 09:07
- **URL**: [https://dev.classmethod.jp/articles/cloudformation-security-group-egress-empty-list/](https://dev.classmethod.jp/articles/cloudformation-security-group-egress-empty-list/)

## 概要

CloudFormation で SecurityGroupEgress: [] と書いてセキュリティグループを新規作成すると、既定のアウトバウンド全許可ルールが残り、ドリフト検出でも IN_SYNC になってしまいます。その理由と対処方法を、検証結果と合わせて紹介します。

---

*この記事は自動収集システムによって保存されました。*
