---
title: "AWS IoT Core の HTTP ルールアクションを専用 IPv6 レンジだけ許可した API Gateway で受けてみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-28T09:31:55
url: https://dev.classmethod.jp/articles/aws-iot-core-http-action-ipv6-ranges/
---

# AWS IoT Core の HTTP ルールアクションを専用 IPv6 レンジだけ許可した API Gateway で受けてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 09:31
- **URL**: [https://dev.classmethod.jp/articles/aws-iot-core-http-action-ipv6-ranges/](https://dev.classmethod.jp/articles/aws-iot-core-http-action-ipv6-ranges/)

## 概要

AAAA レコードだけを公開した API Gateway へ IoT Core のルールから送信したところ、送信元は東京リージョンのレンジ 2406:da33:4000::/48 に収まりました。このレンジだけを許可するリソースポリシーを付けても配信は通り、手元から IPv6 で送った curl は 403 で拒否されました。

---

*この記事は自動収集システムによって保存されました。*
