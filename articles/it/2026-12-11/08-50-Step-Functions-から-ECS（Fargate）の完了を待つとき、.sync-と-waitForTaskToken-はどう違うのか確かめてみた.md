---
title: "Step Functions から ECS（Fargate）の完了を待つとき、.sync と waitForTaskToken はどう違うのか確かめてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-11T08:50:06
url: https://dev.classmethod.jp/articles/202612-mitsuguchi-ecs-stepfunctions-kensho/
---

# Step Functions から ECS（Fargate）の完了を待つとき、.sync と waitForTaskToken はどう違うのか確かめてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月11日 08:50
- **URL**: [https://dev.classmethod.jp/articles/202612-mitsuguchi-ecs-stepfunctions-kensho/](https://dev.classmethod.jp/articles/202612-mitsuguchi-ecs-stepfunctions-kensho/)

## 概要

Step FunctionsからECSタスクを起動して完了を待つ2つの方式（.syncと.waitForTaskToken）を、同じ条件で比較検証してみました。失敗時の挙動やタイムアウト後のタスクの状態など、公式ドキュメントに書かれていない部分まで、実際に測定した結果をご紹介します。

---

*この記事は自動収集システムによって保存されました。*
