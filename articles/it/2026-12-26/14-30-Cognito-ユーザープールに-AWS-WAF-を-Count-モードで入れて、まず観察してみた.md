---
title: "Cognito ユーザープールに AWS WAF を Count モードで入れて、まず観察してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-26T14:30:32
url: https://dev.classmethod.jp/articles/cognito-waf-count-mode/
---

# Cognito ユーザープールに AWS WAF を Count モードで入れて、まず観察してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月26日 14:30
- **URL**: [https://dev.classmethod.jp/articles/cognito-waf-count-mode/](https://dev.classmethod.jp/articles/cognito-waf-count-mode/)

## 概要

Amazon Cognito のユーザープールに AWS WAF を付けるときに、Count モードで要求を観察してから Block に切り替える流れを CloudFormation で試してみました。正常な利用者を止めないための段階的な運用方法をまとめます。

---

*この記事は自動収集システムによって保存されました。*
