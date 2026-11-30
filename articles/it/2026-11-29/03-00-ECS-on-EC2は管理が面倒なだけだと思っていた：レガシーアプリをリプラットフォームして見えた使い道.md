---
title: "ECS on EC2は管理が面倒なだけだと思っていた：レガシーアプリをリプラットフォームして見えた使い道"
source: "Zenn"
category: "it"
published: 2026-11-29T03:00:05
url: https://zenn.dev/yoss_k3/articles/138243d2bea924
---

# ECS on EC2は管理が面倒なだけだと思っていた：レガシーアプリをリプラットフォームして見えた使い道

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 03:00
- **URL**: [https://zenn.dev/yoss_k3/articles/138243d2bea924](https://zenn.dev/yoss_k3/articles/138243d2bea924)

## 概要

本記事の執筆は2026年11月に行っています。 執筆時点と最新とで情報に変化がある可能性があります。 「Fargate（サーバーレス）があるのになぜECS on EC2を選ぶのか」がピンと来ていない 古いアプリをコンテナ・ECSに載せたら、Fargateでは解決できない問題に当たった Fargate / ECS on EC2 / EC2+Docker のどれにするか迷っている 移行元：オンプレミスのサーバー 検証：ECS on Fargate（Apache＋Tomcat の2コンテナ構成） 移行先：ECS on EC2（bridge モード、ECS 最適化 AMI / Amazon Li...

---

*この記事は自動収集システムによって保存されました。*
