---
title: "Zscaler 経由の Session Manager 接続が成功したり失敗したりする原因を CloudTrail から切り分けてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-21T01:26:34
url: https://dev.classmethod.jp/articles/zscaler-session-manager-cloudtrail-troubleshooting/
---

# Zscaler 経由の Session Manager 接続が成功したり失敗したりする原因を CloudTrail から切り分けてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 01:26
- **URL**: [https://dev.classmethod.jp/articles/zscaler-session-manager-cloudtrail-troubleshooting/](https://dev.classmethod.jp/articles/zscaler-session-manager-cloudtrail-troubleshooting/)

## 概要

Session Manager の接続が成功・失敗する原因をCloudTrailで追跡したところ、ZIA と ZPA で異なる接続経路が使われており、SCP の条件が不十分だったことが判明しました。今回は、その切り分け方法と、パブリック経路とVPCエンドポイント経由の両方に対応した SCP の修正方法を紹介します。

---

*この記事は自動収集システムによって保存されました。*
