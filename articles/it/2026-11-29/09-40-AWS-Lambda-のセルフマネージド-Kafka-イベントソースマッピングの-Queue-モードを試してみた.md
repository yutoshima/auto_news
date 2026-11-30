---
title: "AWS Lambda のセルフマネージド Kafka イベントソースマッピングの Queue モードを試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-29T09:40:22
url: https://dev.classmethod.jp/articles/aws-lambda-kafka-esm-queue-mode/
---

# AWS Lambda のセルフマネージド Kafka イベントソースマッピングの Queue モードを試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 09:40
- **URL**: [https://dev.classmethod.jp/articles/aws-lambda-kafka-esm-queue-mode/](https://dev.classmethod.jp/articles/aws-lambda-kafka-esm-queue-mode/)

## 概要

Queue モードのイベントソースマッピング（ESM）を、EC2 上の Kafka 4.2 と 1 パーティションのトピックで試しました。処理に 5 秒かかるレコード 60 件が、最大 10 件の同時呼び出しにより 31.6 秒で処理されました。Kafka、関数、ESM の作成手順も載せています。

---

*この記事は自動収集システムによって保存されました。*
