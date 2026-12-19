---
title: "AWS WAF マネージドルールのバージョン 2.7 で追加された、PHP の脆弱性に対応するルールを試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-18T05:30:18
url: https://dev.classmethod.jp/articles/aws-waf-php-managed-rules-2-7/
---

# AWS WAF マネージドルールのバージョン 2.7 で追加された、PHP の脆弱性に対応するルールを試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月18日 05:30
- **URL**: [https://dev.classmethod.jp/articles/aws-waf-php-managed-rules-2-7/](https://dev.classmethod.jp/articles/aws-waf-php-managed-rules-2-7/)

## 概要

固定応答の ALB と Web ACL を作り、CVE の説明に沿った入力を curl で送ると、PHP application 2.7 の9ルールと SQL database 2.7 の4ルールが Count で一致しました。ルールのアクションを Block に上書きすると、同じリクエストが 403 になりました。

---

*この記事は自動収集システムによって保存されました。*
