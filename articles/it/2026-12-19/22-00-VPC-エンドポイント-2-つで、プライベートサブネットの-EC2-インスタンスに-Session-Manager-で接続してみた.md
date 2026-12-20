---
title: "VPC エンドポイント 2 つで、プライベートサブネットの EC2 インスタンスに Session Manager で接続してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-19T22:00:11
url: https://dev.classmethod.jp/articles/ssm-connect-ec2-without-internet/
---

# VPC エンドポイント 2 つで、プライベートサブネットの EC2 インスタンスに Session Manager で接続してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月19日 22:00
- **URL**: [https://dev.classmethod.jp/articles/ssm-connect-ec2-without-internet/](https://dev.classmethod.jp/articles/ssm-connect-ec2-without-internet/)

## 概要

インターネットゲートウェイもパブリック IPv4 アドレスもない EC2 インスタンスに、VPC エンドポイントを使って Systems Manager Session Manager で接続できるか試してみました。その過程で、`ec2messages` の VPC エンドポイントの必要性についても検証しています。

---

*この記事は自動収集システムによって保存されました。*
