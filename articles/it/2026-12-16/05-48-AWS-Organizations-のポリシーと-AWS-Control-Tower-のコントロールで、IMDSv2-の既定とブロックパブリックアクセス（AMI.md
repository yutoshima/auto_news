---
title: "AWS Organizations のポリシーと AWS Control Tower のコントロールで、IMDSv2 の既定とブロックパブリックアクセス（AMI/スナップショット/S3）を OU に設定してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-16T05:48:21
url: https://dev.classmethod.jp/articles/myan-aws-org-imdsv2-block-public-access-20261216/
---

# AWS Organizations のポリシーと AWS Control Tower のコントロールで、IMDSv2 の既定とブロックパブリックアクセス（AMI/スナップショット/S3）を OU に設定してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 05:48
- **URL**: [https://dev.classmethod.jp/articles/myan-aws-org-imdsv2-block-public-access-20261216/](https://dev.classmethod.jp/articles/myan-aws-org-imdsv2-block-public-access-20261216/)

## 概要

AWS Control Tower で作ったマルチアカウント環境で、EC2 の IMDSv2 の既定、AMI・EBS スナップショットのブロックパブリックアクセス、S3 のブロックパブリックアクセスを、AWS Organizations のポリシーと AWS Control Tower のコントロールで OU に設定してみました。

---

*この記事は自動収集システムによって保存されました。*
