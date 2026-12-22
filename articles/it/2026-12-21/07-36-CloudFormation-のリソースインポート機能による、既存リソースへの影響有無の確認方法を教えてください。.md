---
title: "CloudFormation のリソースインポート機能による、既存リソースへの影響有無の確認方法を教えてください。"
source: "DevelopersIO"
category: "it"
published: 2026-12-21T07:36:05
url: https://dev.classmethod.jp/articles/cloudformation-resource-import-check-impact-on-existing-resources/
---

# CloudFormation のリソースインポート機能による、既存リソースへの影響有無の確認方法を教えてください。

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 07:36
- **URL**: [https://dev.classmethod.jp/articles/cloudformation-resource-import-check-impact-on-existing-resources/](https://dev.classmethod.jp/articles/cloudformation-resource-import-check-impact-on-existing-resources/)

## 概要

CloudFormation のリソースインポート機能によって既存リソースの作成や削除・プロパティ構成の変更が行われることはありません。ただし作業時にはドリフト検出や DeletionPolicy: Retain の設定が推奨されるほか、影響有無の確認には AWS Config のリソースタイムラインが利用できます。

---

*この記事は自動収集システムによって保存されました。*
