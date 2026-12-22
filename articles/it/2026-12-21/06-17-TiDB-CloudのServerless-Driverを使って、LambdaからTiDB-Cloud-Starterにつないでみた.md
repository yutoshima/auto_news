---
title: "TiDB CloudのServerless Driverを使って、LambdaからTiDB Cloud Starterにつないでみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-21T06:17:31
url: https://dev.classmethod.jp/articles/tidb-serverless-driver-lambda/
---

# TiDB CloudのServerless Driverを使って、LambdaからTiDB Cloud Starterにつないでみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 06:17
- **URL**: [https://dev.classmethod.jp/articles/tidb-serverless-driver-lambda/](https://dev.classmethod.jp/articles/tidb-serverless-driver-lambda/)

## 概要

LambdaからAuroraにつなぐときのコネクション管理を調べていて知った、TiDB CloudのServerless Driverを使ってみました。VPCの外に置いたLambdaからTiDB Cloud Starterにつなぎ、SELECT、INSERT、トランザクションが動くかを試してみました。

---

*この記事は自動収集システムによって保存されました。*
