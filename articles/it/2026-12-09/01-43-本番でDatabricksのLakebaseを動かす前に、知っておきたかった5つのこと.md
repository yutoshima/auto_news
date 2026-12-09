---
title: "本番でDatabricksのLakebaseを動かす前に、知っておきたかった5つのこと"
source: "Zenn"
category: "it"
published: 2026-12-09T01:43:28
url: https://zenn.dev/herobushi/articles/bf39dff1d07e9c
---

# 本番でDatabricksのLakebaseを動かす前に、知っておきたかった5つのこと

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月09日 01:43
- **URL**: [https://zenn.dev/herobushi/articles/bf39dff1d07e9c](https://zenn.dev/herobushi/articles/bf39dff1d07e9c)

## 概要

こんにちは。IVRyでデータエンジニア兼Engineering Managerをしている、ジョージと申します。 この記事は、Databricks Advent Calendar 2026 の9日目の記事です。 DatabricksのPostgresであるLakebaseを、Terraformで立てて本番で動かしています。アプリ側から見れば、読み取り専用のPostgresが1つあるだけ、という構成です。詳しい構成は下の章に図で載せています。 選ぶときは、正直けっこう迷いました。Aurora PostgreSQLとAurora DSQLも並べて比べていたので、決めるまでにそれなりに時間を使っ...

---

*この記事は自動収集システムによって保存されました。*
