---
title: "AWS Credential Daemon で aws login のトークン保護を試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-02T13:00:10
url: https://dev.classmethod.jp/articles/aws-credential-daemon-preview/
---

# AWS Credential Daemon で aws login のトークン保護を試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 13:00
- **URL**: [https://dev.classmethod.jp/articles/aws-credential-daemon-preview/](https://dev.classmethod.jp/articles/aws-credential-daemon-preview/)

## 概要

EC2 の NitroTPM を使う tpm バックエンドに aws login のトークンを保管し、AWS CLI が credential_process 経由で短期の認証情報を受け取れることを確認しました。~/.aws に認証情報の文字列は見つからず、ローカルの監査ログも確認できました。

---

*この記事は自動収集システムによって保存されました。*
