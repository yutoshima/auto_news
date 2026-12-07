---
title: "Amazon EBS の multi-AZ ボリュームのフェイルオーバーを Step Functions と Lambda で組んでみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-06T15:07:05
url: https://dev.classmethod.jp/articles/ebs-multi-az-root-volume-failover/
---

# Amazon EBS の multi-AZ ボリュームのフェイルオーバーを Step Functions と Lambda で組んでみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月06日 15:07
- **URL**: [https://dev.classmethod.jp/articles/ebs-multi-az-root-volume-failover/](https://dev.classmethod.jp/articles/ebs-multi-az-root-volume-failover/)

## 概要

CloudFormation（CDK）が未対応の、multi-AZ のルートボリュームを持つ EC2 は、CLI で作成しました。Step Functions の SDK 統合が未対応の FailoverVolumes は、Lambda で実装しました。Step Functions から切り替えられることを確認しました。

---

*この記事は自動収集システムによって保存されました。*
