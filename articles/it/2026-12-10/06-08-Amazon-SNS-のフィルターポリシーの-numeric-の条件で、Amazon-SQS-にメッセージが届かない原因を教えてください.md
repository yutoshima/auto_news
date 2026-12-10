---
title: "Amazon SNS のフィルターポリシーの numeric の条件で、Amazon SQS にメッセージが届かない原因を教えてください"
source: "DevelopersIO"
category: "it"
published: 2026-12-10T06:08:10
url: https://dev.classmethod.jp/articles/tsnote-sns-filter-policy-numeric-sqs-not-delivered/
---

# Amazon SNS のフィルターポリシーの numeric の条件で、Amazon SQS にメッセージが届かない原因を教えてください

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 06:08
- **URL**: [https://dev.classmethod.jp/articles/tsnote-sns-filter-policy-numeric-sqs-not-delivered/](https://dev.classmethod.jp/articles/tsnote-sns-filter-policy-numeric-sqs-not-delivered/)

## 概要

SNS から SQS へのメッセージフィルタリングで、`numeric` 条件に一致させるには、メッセージ属性のデータ型を `String` ではなく `Number` で指定する必要があります。その理由と具体的な対応方法を、実際の検証結果を交えて紹介します。

---

*この記事は自動収集システムによって保存されました。*
