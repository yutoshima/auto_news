---
title: "GuardDuty Tester で発生させた IAM の検出結果を、Amazon Detective で調査してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T14:35:23
url: https://dev.classmethod.jp/articles/myan-aws-detective-iam-guardduty-tester-20261224/
---

# GuardDuty Tester で発生させた IAM の検出結果を、Amazon Detective で調査してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 14:35
- **URL**: [https://dev.classmethod.jp/articles/myan-aws-detective-iam-guardduty-tester-20261224/](https://dev.classmethod.jp/articles/myan-aws-detective-iam-guardduty-tester-20261224/)

## 概要

今回は、GuardDuty Tester で擬似的に発生させた IAM の検出結果を、Amazon Detective を使ってトリアージからスコープの特定まで調査してみたので、その過程を紹介します。真陽性の判定から攻撃元の特定、関連アクティビティの確認まで、Detective の調査機能を実際に活用してみました。

---

*この記事は自動収集システムによって保存されました。*
