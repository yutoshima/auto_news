---
title: "Amazon EBS がサポートした multi-AZ ボリュームを試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-01T07:25:34
url: https://dev.classmethod.jp/articles/amazon-ebs-multi-az-volumes/
---

# Amazon EBS がサポートした multi-AZ ボリュームを試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月01日 07:25
- **URL**: [https://dev.classmethod.jp/articles/amazon-ebs-multi-az-volumes/](https://dev.classmethod.jp/articles/amazon-ebs-multi-az-volumes/)

## 概要

スタンバイ AZ を指定して東京リージョンで gp3 ボリュームを作成すると、約2分で同期状態が in-sync / ready になりました。failover-volumes を1回実行するとアクティブ AZ とスタンバイ AZ が入れ替わり、書き込み済みのデータを新しいアクティブ AZ から読み出せました。

---

*この記事は自動収集システムによって保存されました。*
