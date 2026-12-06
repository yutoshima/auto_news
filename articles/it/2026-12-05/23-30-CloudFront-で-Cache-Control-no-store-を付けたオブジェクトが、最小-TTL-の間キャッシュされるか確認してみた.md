---
title: "CloudFront で Cache-Control: no-store を付けたオブジェクトが、最小 TTL の間キャッシュされるか確認してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-05T23:30:12
url: https://dev.classmethod.jp/articles/cloudfront-no-store-cached-for-minimum-ttl/
---

# CloudFront で Cache-Control: no-store を付けたオブジェクトが、最小 TTL の間キャッシュされるか確認してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月05日 23:30
- **URL**: [https://dev.classmethod.jp/articles/cloudfront-no-store-cached-for-minimum-ttl/](https://dev.classmethod.jp/articles/cloudfront-no-store-cached-for-minimum-ttl/)

## 概要

CloudFront のキャッシュポリシーにおける最小 TTL が、S3 オブジェクトの `Cache-Control: no-store` や `no-cache` に与える影響を実際に検証してみました。最小 TTL の設定値によって、キャッシュの動作がどう変わるのか、そして古い内容が返される期間をどう制御するのかについて、詳しく解説します。

---

*この記事は自動収集システムによって保存されました。*
