---
title: "集約したCloudWatch Alarmの通知にNameタグを出すならAWS Configから取ろう"
source: "DevelopersIO"
category: "it"
published: 2026-11-29T02:39:43
url: https://dev.classmethod.jp/articles/centralized-cloudwatch-alarm-notification-name-tag/
---

# 集約したCloudWatch Alarmの通知にNameタグを出すならAWS Configから取ろう

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 02:39
- **URL**: [https://dev.classmethod.jp/articles/centralized-cloudwatch-alarm-notification-name-tag/](https://dev.classmethod.jp/articles/centralized-cloudwatch-alarm-notification-name-tag/)

## 概要

CloudWatch AlarmのMetrics Insightsのクエリで、GROUP BYにNameタグを足すと通知にNameタグを出せます。ただ、タグが1つもないリソースは発火しませんでした。クエリではタグを使わず、Step FunctionsからAWS ConfigにNameタグを問い合わせる形にしました。

---

*この記事は自動収集システムによって保存されました。*
