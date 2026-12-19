---
title: "ECS Fargate の踏み台に移行した話"
source: "Zenn"
category: "it"
published: 2026-12-18T03:00:06
url: https://zenn.dev/levtech/articles/99358abbdbb87f
---

# ECS Fargate の踏み台に移行した話

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月18日 03:00
- **URL**: [https://zenn.dev/levtech/articles/99358abbdbb87f](https://zenn.dev/levtech/articles/99358abbdbb87f)

## 概要

この記事は レバテック開発部 Advent Calendar 2026 24日目の記事です。 SREチーム業務委託の丹羽です。 「AL2 のサポートが終わるけど、踏み台どうしよう...」 弊社では、アプリケーションの実行基盤として ECS をメインに使っています。ただ、踏み台のようにサービスの外側で開発や運用を支えるサーバーには、EC2 のまま残っているものがいくつかありました。 そこで今回は、Amazon Linux 2（AL2）のサポート終了をきっかけに、環境ごとに分かれていた EC2 の踏み台を整理し、主な踏み台を ECS Fargate のコンテナに移行しました。あわせて、Ans...

---

*この記事は自動収集システムによって保存されました。*
