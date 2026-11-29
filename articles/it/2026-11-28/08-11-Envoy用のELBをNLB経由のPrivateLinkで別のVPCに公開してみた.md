---
title: "Envoy用のELBをNLB経由のPrivateLinkで別のVPCに公開してみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-28T08:11:43
url: https://dev.classmethod.jp/articles/elb-for-envoy-privatelink-nlb/
---

# Envoy用のELBをNLB経由のPrivateLinkで別のVPCに公開してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 08:11
- **URL**: [https://dev.classmethod.jp/articles/elb-for-envoy-privatelink-nlb/](https://dev.classmethod.jp/articles/elb-for-envoy-privatelink-nlb/)

## 概要

プロキシの IP を NLB の ip ターゲットに登録し、その NLB をエンドポイントサービスにすると、別 VPC の EC2 からのリクエストに PrivateLink 経由で固定応答が返りました。NLB はプロキシの IP の変更に自動では追従しないので、追従する仕組みが必要でした。

---

*この記事は自動収集システムによって保存されました。*
