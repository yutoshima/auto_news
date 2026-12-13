---
title: "ルート EBS を手動で拡張した後、CloudFormation の VolumeSize を実際の容量に合わせて更新してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-12T22:00:10
url: https://dev.classmethod.jp/articles/cloudformation-root-ebs-size-update-after-manual-expansion/
---

# ルート EBS を手動で拡張した後、CloudFormation の VolumeSize を実際の容量に合わせて更新してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月12日 22:00
- **URL**: [https://dev.classmethod.jp/articles/cloudformation-root-ebs-size-update-after-manual-expansion/](https://dev.classmethod.jp/articles/cloudformation-root-ebs-size-update-after-manual-expansion/)

## 概要

CloudFormation で管理している EC2 のルート EBS を手動拡張した後、テンプレートの VolumeSize を実際の容量に合わせれば、既存 EC2 をそのまま使い続けられるのでしょうか。変更セットの作成とスタック更新を行い、どのような挙動になるかを確認してみました。

---

*この記事は自動収集システムによって保存されました。*
