---
title: "AWS CDK で別のスタックが参照しているバケットの論理 ID を変えると \"Cannot delete export\" で失敗します。弱い参照に移す方法を教えてください"
source: "DevelopersIO"
category: "it"
published: 2026-12-02T06:48:21
url: https://dev.classmethod.jp/articles/tsnote-cdk-cross-stack-reference-weak-cannot-delete-export/
---

# AWS CDK で別のスタックが参照しているバケットの論理 ID を変えると "Cannot delete export" で失敗します。弱い参照に移す方法を教えてください

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 06:48
- **URL**: [https://dev.classmethod.jp/articles/tsnote-cdk-cross-stack-reference-weak-cannot-delete-export/](https://dev.classmethod.jp/articles/tsnote-cdk-cross-stack-reference-weak-cannot-delete-export/)

## 概要

AWS CDK のスタック間参照で、リソースの論理 ID を変えるとデプロイが失敗する問題に直面しました。強い参照から弱い参照への移行手順と、その仕組みについて紹介します。

---

*この記事は自動収集システムによって保存されました。*
