---
title: "CloudFront SaaS Manager の OnDomainTakeover で マルチテナントディストリビューションにドメインを移してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-03T14:20:20
url: https://dev.classmethod.jp/articles/cloudfront-domain-takeover-distribution-tenants/
---

# CloudFront SaaS Manager の OnDomainTakeover で マルチテナントディストリビューションにドメインを移してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月03日 14:20
- **URL**: [https://dev.classmethod.jp/articles/cloudfront-domain-takeover-distribution-tenants/](https://dev.classmethod.jp/articles/cloudfront-domain-takeover-distribution-tenants/)

## 概要

スタンダードからマルチテナントディストリビューションに、利用中のドメインを無停止で移動できました。約1秒間隔で送ったリクエスト47件は全件 200 で、応答元の切り替わりは1回だけでした。所有権の確認には TXT レコードを使いました。1回の更新で複数のドメインも移動できました。

---

*この記事は自動収集システムによって保存されました。*
