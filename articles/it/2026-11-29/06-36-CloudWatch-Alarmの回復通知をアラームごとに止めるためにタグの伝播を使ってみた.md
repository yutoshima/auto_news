---
title: "CloudWatch Alarmの回復通知をアラームごとに止めるためにタグの伝播を使ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-29T06:36:06
url: https://dev.classmethod.jp/articles/cloudwatch-alarm-recovery-notification-tag-propagation/
---

# CloudWatch Alarmの回復通知をアラームごとに止めるためにタグの伝播を使ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 06:36
- **URL**: [https://dev.classmethod.jp/articles/cloudwatch-alarm-recovery-notification-tag-propagation/](https://dev.classmethod.jp/articles/cloudwatch-alarm-recovery-notification-tag-propagation/)

## 概要

CloudWatch Alarmのタグの伝播を有効にすると、EventBridgeのイベントにアラームのタグが入ります。回復（OK）通知を止めたいアラームにだけタグを付け、ルールで止める形にしてみました。あわせて、通知の重要度もタグから文面に出しています。

---

*この記事は自動収集システムによって保存されました。*
