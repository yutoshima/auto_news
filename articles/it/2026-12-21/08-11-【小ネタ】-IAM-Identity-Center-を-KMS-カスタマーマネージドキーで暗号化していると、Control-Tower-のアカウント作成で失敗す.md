---
title: "【小ネタ】 IAM Identity Center を KMS カスタマーマネージドキーで暗号化していると、Control Tower のアカウント作成で失敗する事象について"
source: "DevelopersIO"
category: "it"
published: 2026-12-21T08:11:09
url: https://dev.classmethod.jp/articles/iic-cmk-control-tower-key-policy/
---

# 【小ネタ】 IAM Identity Center を KMS カスタマーマネージドキーで暗号化していると、Control Tower のアカウント作成で失敗する事象について

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 08:11
- **URL**: [https://dev.classmethod.jp/articles/iic-cmk-control-tower-key-policy/](https://dev.classmethod.jp/articles/iic-cmk-control-tower-key-policy/)

## 概要

IAM Identity CenterをKMSカスタマーマネージドキーで暗号化している環境でControl Towerの新規アカウント登録に失敗した際、キーポリシーのPrincipal記述方法を変更することで解決した内容を共有します。

---

*この記事は自動収集システムによって保存されました。*
