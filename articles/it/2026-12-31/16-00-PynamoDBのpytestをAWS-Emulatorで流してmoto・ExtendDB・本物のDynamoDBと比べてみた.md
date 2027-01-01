---
title: "PynamoDBのpytestをAWS Emulatorで流してmoto・ExtendDB・本物のDynamoDBと比べてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-31T16:00:20
url: https://dev.classmethod.jp/articles/aws-emulator-pynamodb-pytest/
---

# PynamoDBのpytestをAWS Emulatorで流してmoto・ExtendDB・本物のDynamoDBと比べてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月31日 16:00
- **URL**: [https://dev.classmethod.jp/articles/aws-emulator-pynamodb-pytest/](https://dev.classmethod.jp/articles/aws-emulator-pynamodb-pytest/)

## 概要

AWS Emulatorを使ってDynamoDBのローカルテストを本物と比較しました。43件のpytestがすべて通り、さらに差が出そうな32の操作を4つのバックエンド（moto、ExtendDB、AWS Emulator、本物のDynamoDB）で流した結果を紹介します。

---

*この記事は自動収集システムによって保存されました。*
