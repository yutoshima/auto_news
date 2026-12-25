---
title: "dbt v2 の static analysis で off / baseline / strict の検出範囲と継承を dbt platform で試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T07:01:46
url: https://dev.classmethod.jp/articles/dbt-v2-static-analysis-modes-inheritance/
---

# dbt v2 の static analysis で off / baseline / strict の検出範囲と継承を dbt platform で試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 07:01
- **URL**: [https://dev.classmethod.jp/articles/dbt-v2-static-analysis-modes-inheritance/](https://dev.classmethod.jp/articles/dbt-v2-static-analysis-modes-inheritance/)

## 概要

dbt v2のstatic analysisは、SQLを実行する前にエラーを検出する機能です。本記事では、dbt platform のStudio IDEで、`off`、`baseline`、`strict`の3つのモードがどの誤りを検出するか、また親子のmodelでモードがどう引き継がれるかを試してみました。

---

*この記事は自動収集システムによって保存されました。*
