---
title: "Claude Codeのhookでデプロイを「許可・確認・停止」に分ける。hookが無いと素通りする失敗も試した"
source: "Qiita トレンド"
category: "it"
published: 2026-12-29T03:16:30
url: https://qiita.com/kanautech/items/5b367dc1972a4fc8cfbd?utm_campaign=popular_items&utm_medium=feed&utm_source=popular_items
---

# Claude Codeのhookでデプロイを「許可・確認・停止」に分ける。hookが無いと素通りする失敗も試した

## メタデータ

- **情報源**: Qiita トレンド
- **カテゴリ**: it
- **公開日時**: 2026年12月29日 03:16
- **URL**: [https://qiita.com/kanautech/items/5b367dc1972a4fc8cfbd?utm_campaign=popular_items&utm_medium=feed&utm_source=popular_items](https://qiita.com/kanautech/items/5b367dc1972a4fc8cfbd?utm_campaign=popular_items&utm_medium=feed&utm_source=popular_items)

## 概要

この記事で作るもの
Claude Codeが ./deploy.sh を実行しようとしたとき、環境ごとに扱いを変えるhookを作ります。

環境
扱い

dev
許可する

staging
人に確認する

production
止めて、依頼の方法を伝える

...

---

*この記事は自動収集システムによって保存されました。*
