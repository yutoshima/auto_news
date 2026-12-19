---
title: "SCP で、Audit アカウント以外から Amazon GuardDuty を停止・無効化できないようにしてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-18T07:41:31
url: https://dev.classmethod.jp/articles/myan-aws-scm-guardduty-deny-disable-20261218/
---

# SCP で、Audit アカウント以外から Amazon GuardDuty を停止・無効化できないようにしてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月18日 07:41
- **URL**: [https://dev.classmethod.jp/articles/myan-aws-scm-guardduty-deny-disable-20261218/](https://dev.classmethod.jp/articles/myan-aws-scm-guardduty-deny-disable-20261218/)

## 概要

前回、Organizations のポリシーでメンバーアカウントの GuardDuty を有効にしました。今回は、SCP を使ってメンバーアカウントから GuardDuty を止められないようにする方法を紹介します。Audit アカウント以外からは操作を拒否する設定を試してみました。

---

*この記事は自動収集システムによって保存されました。*
