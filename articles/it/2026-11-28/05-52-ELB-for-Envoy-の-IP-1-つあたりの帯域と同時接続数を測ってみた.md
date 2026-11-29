---
title: "ELB for Envoy の IP 1 つあたりの帯域と同時接続数を測ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-28T05:52:27
url: https://dev.classmethod.jp/articles/elb-for-envoy-per-ip-throughput/
---

# ELB for Envoy の IP 1 つあたりの帯域と同時接続数を測ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 05:52
- **URL**: [https://dev.classmethod.jp/articles/elb-for-envoy-per-ip-throughput/](https://dev.classmethod.jp/articles/elb-for-envoy-per-ip-throughput/)

## 概要

Elastic Load Balancing (ELB) for Envoy 経由で Nginx の HTTP 配信性能を m9g.2xlarge で測ると、IP 1 つあたり約 12 Gbps、20,000 の同時接続も可能でした。負荷をかけ始めて約 1 分 15 秒後に IP が追加されました。

---

*この記事は自動収集システムによって保存されました。*
