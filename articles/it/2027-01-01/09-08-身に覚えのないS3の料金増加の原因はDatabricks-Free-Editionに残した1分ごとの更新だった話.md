---
title: "身に覚えのないS3の料金増加の原因はDatabricks Free Editionに残した1分ごとの更新だった話"
source: "DevelopersIO"
category: "it"
published: 2027-01-01T09:08:08
url: https://dev.classmethod.jp/articles/databricks-free-edition-s3-cost-increase/
---

# 身に覚えのないS3の料金増加の原因はDatabricks Free Editionに残した1分ごとの更新だった話

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2027年01月01日 09:08
- **URL**: [https://dev.classmethod.jp/articles/databricks-free-edition-s3-cost-increase/](https://dev.classmethod.jp/articles/databricks-free-edition-s3-cost-increase/)

## 概要

検証用AWSアカウントのS3料金が急増した原因を調査しました。放置していたDatabricksのストリーミングテーブルが1分ごとに更新され、リージョン間でのアクセスが増加していたことが判明。原因の調べ方と、なぜ12月だけ料金が跳ね上がったのかをまとめます。

---

*この記事は自動収集システムによって保存されました。*
