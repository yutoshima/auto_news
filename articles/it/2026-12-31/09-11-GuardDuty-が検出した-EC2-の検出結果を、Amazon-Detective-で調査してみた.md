---
title: "GuardDuty が検出した EC2 の検出結果を、Amazon Detective で調査してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-31T09:11:07
url: https://dev.classmethod.jp/articles/myan-aws-detective-ec2-20261231/
---

# GuardDuty が検出した EC2 の検出結果を、Amazon Detective で調査してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月31日 09:11
- **URL**: [https://dev.classmethod.jp/articles/myan-aws-detective-ec2-20261231/](https://dev.classmethod.jp/articles/myan-aws-detective-ec2-20261231/)

## 概要

今回は、GuardDuty Tester で擬似的に発生させた EC2 の検出結果を、Amazon Detective を使ってトリアージからスコープの特定まで調査してみたので、その過程を紹介します。真陽性の判定から攻撃元の特定、関連アクティビティの確認まで、Detective の調査機能を実際に活用してみました。

---

*この記事は自動収集システムによって保存されました。*
