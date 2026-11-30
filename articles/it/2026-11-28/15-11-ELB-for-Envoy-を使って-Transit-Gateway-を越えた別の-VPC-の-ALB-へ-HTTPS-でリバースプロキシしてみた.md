---
title: "ELB for Envoy を使って Transit Gateway を越えた別の VPC の ALB へ HTTPS でリバースプロキシしてみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-28T15:11:23
url: https://dev.classmethod.jp/articles/elb-for-envoy-transit-gateway-1to1-nat/
---

# ELB for Envoy を使って Transit Gateway を越えた別の VPC の ALB へ HTTPS でリバースプロキシしてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 15:11
- **URL**: [https://dev.classmethod.jp/articles/elb-for-envoy-transit-gateway-1to1-nat/](https://dev.classmethod.jp/articles/elb-for-envoy-transit-gateway-1to1-nat/)

## 概要

ELB for Envoy から別 VPC の ALB へ、通常の Transit Gateway 経由でも、CIDR が重複する VPC をつなぐ 1:1 NAT 経由でも、ホスト名を照合した HTTPS で転送できました。1:1 NAT では ALB の DNS 名だと接続がタイムアウトし、プライベートホストゾーンに変換後のアドレスを書くと接続できました。

---

*この記事は自動収集システムによって保存されました。*
