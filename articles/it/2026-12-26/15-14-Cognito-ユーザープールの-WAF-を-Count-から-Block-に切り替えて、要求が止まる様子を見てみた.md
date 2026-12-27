---
title: "Cognito ユーザープールの WAF を Count から Block に切り替えて、要求が止まる様子を見てみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-26T15:14:24
url: https://dev.classmethod.jp/articles/cognito-waf-block-mode/
---

# Cognito ユーザープールの WAF を Count から Block に切り替えて、要求が止まる様子を見てみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月26日 15:14
- **URL**: [https://dev.classmethod.jp/articles/cognito-waf-block-mode/](https://dev.classmethod.jp/articles/cognito-waf-block-mode/)

## 概要

Cognito ユーザープールに付けた AWS WAF のレートベースルールを、Count から Block に切り替えて、要求がどう止まるのかを試しました。変更セットでの差分の確認から、止められた要求の返り方と、メトリクスやログへの残り方までをまとめます。

---

*この記事は自動収集システムによって保存されました。*
