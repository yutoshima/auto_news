---
title: "CloudFront の Anycast 静的 IP を関連付けると、cloudfront.net のドメイン名は固定 IP を返すのか確かめてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-02T08:38:33
url: https://dev.classmethod.jp/articles/20261202-cloudfront-anycast-static-ip-domain-name/
---

# CloudFront の Anycast 静的 IP を関連付けると、cloudfront.net のドメイン名は固定 IP を返すのか確かめてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 08:38
- **URL**: [https://dev.classmethod.jp/articles/20261202-cloudfront-anycast-static-ip-domain-name/](https://dev.classmethod.jp/articles/20261202-cloudfront-anycast-static-ip-domain-name/)

## 概要

CloudFront の Anycast 静的 IP をディストリビューションに関連付けると、`xxxx.cloudfront.net` の名前解決時に動的 IP ではなく固定 IP が返されるのか検証しました。その結果を紹介します。

---

*この記事は自動収集システムによって保存されました。*
