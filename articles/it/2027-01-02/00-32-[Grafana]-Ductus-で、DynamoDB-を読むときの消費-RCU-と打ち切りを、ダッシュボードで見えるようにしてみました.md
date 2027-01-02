---
title: "[Grafana] Ductus で、DynamoDB を読むときの消費 RCU と打ち切りを、ダッシュボードで見えるようにしてみました"
source: "DevelopersIO"
category: "it"
published: 2027-01-02T00:32:30
url: https://dev.classmethod.jp/articles/grafana-ductus-dynamodb-consumed-rcu-truncation-dashboard/
---

# [Grafana] Ductus で、DynamoDB を読むときの消費 RCU と打ち切りを、ダッシュボードで見えるようにしてみました

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2027年01月02日 00:32
- **URL**: [https://dev.classmethod.jp/articles/grafana-ductus-dynamodb-consumed-rcu-truncation-dashboard/](https://dev.classmethod.jp/articles/grafana-ductus-dynamodb-consumed-rcu-truncation-dashboard/)

## 概要

DynamoDB に溜めた時系列データを Grafana で表示するとき、「このパネルは裏でどれだけ DynamoDB を読んでいるのか」を可視化する方法を紹介します。Ductus の API が返すメタ情報と Lambda のログを活用して、消費 RCU と打ち切りの状況を同じ画面で監視できるダッシュボードを作ってみました。

---

*この記事は自動収集システムによって保存されました。*
