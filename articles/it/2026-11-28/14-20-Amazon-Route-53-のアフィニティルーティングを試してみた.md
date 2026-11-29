---
title: "Amazon Route 53 のアフィニティルーティングを試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-28T14:20:29
url: https://dev.classmethod.jp/articles/amazon-route53-az-affinity-routing/
---

# Amazon Route 53 のアフィニティルーティングを試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 14:20
- **URL**: [https://dev.classmethod.jp/articles/amazon-route53-az-affinity-routing/](https://dev.classmethod.jp/articles/amazon-route53-az-affinity-routing/)

## 概要

Amazon Route 53 のアフィニティルーティング（affinity routing）を試しました。クライアントと同じ AZ のレコードが返ること、なければ Zone Group、Region、Global の順に切り替わること、パブリックホストゾーンでは VPC の外からのクエリに Global が返ることを確かめました。

---

*この記事は自動収集システムによって保存されました。*
