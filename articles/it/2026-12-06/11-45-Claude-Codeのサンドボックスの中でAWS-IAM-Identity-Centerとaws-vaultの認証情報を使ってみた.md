---
title: "Claude Codeのサンドボックスの中でAWS IAM Identity Centerとaws-vaultの認証情報を使ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-06T11:45:40
url: https://dev.classmethod.jp/articles/claude-code-sandbox-aws-sso-aws-vault/
---

# Claude Codeのサンドボックスの中でAWS IAM Identity Centerとaws-vaultの認証情報を使ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月06日 11:45
- **URL**: [https://dev.classmethod.jp/articles/claude-code-sandbox-aws-sso-aws-vault/](https://dev.classmethod.jp/articles/claude-code-sandbox-aws-sso-aws-vault/)

## 概要

アクセスキーを平文で置かない方法として、aws-vaultとAWS IAM Identity Center（SSO）がサンドボックスを必須にしたClaude Codeで使えるかを確かめました。aws-vaultはそのまま動き、SSOは管理設定を直してキャッシュに書き込めるようにすると使えました。

---

*この記事は自動収集システムによって保存されました。*
