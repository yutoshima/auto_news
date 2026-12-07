---
title: "Claude Codeのサンドボックスの中でaws-vaultのMFA付きスイッチロールを使ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-07T02:53:14
url: https://dev.classmethod.jp/articles/claude-code-sandbox-aws-vault-mfa/
---

# Claude Codeのサンドボックスの中でaws-vaultのMFA付きスイッチロールを使ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 02:53
- **URL**: [https://dev.classmethod.jp/articles/claude-code-sandbox-aws-vault-mfa/](https://dev.classmethod.jp/articles/claude-code-sandbox-aws-vault-mfa/)

## 概要

aws-vaultのMFA付きスイッチロールが、サンドボックスを必須にしたClaude Codeで使えるかを確かめました。credential_process から呼ぶ形は ~/.aws/cli/cache の allowWrite があれば使えます。MFAのコードは普段のターミナルか ! で入れます。

---

*この記事は自動収集システムによって保存されました。*
