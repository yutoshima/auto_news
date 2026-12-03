---
title: "IAM account access manager の AWS 管理ポリシーと CloudFormation 対応を試してみた\n\n日本語訳: IAM アカウントアクセスマネージャーの AWS 管理ポリシーと CloudFormation 対応を試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-03T12:39:38
url: https://dev.classmethod.jp/articles/iam-account-access-manager-managed-policies/
---

# IAM account access manager の AWS 管理ポリシーと CloudFormation 対応を試してみた

日本語訳: IAM アカウントアクセスマネージャーの AWS 管理ポリシーと CloudFormation 対応を試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月03日 12:39
- **URL**: [https://dev.classmethod.jp/articles/iam-account-access-manager-managed-policies/](https://dev.classmethod.jp/articles/iam-account-access-manager-managed-policies/)

## 概要

AWSAccountAccessManagerAdministrator だけを付けたロールを使い、組織の管理アカウントでの有効化から IAM ロールの割り当ての作成まで実行できました。3 つの管理ポリシーの権限の違いと、CloudFormation で割り当てを作成する手順を紹介します。

---

*この記事は自動収集システムによって保存されました。*
