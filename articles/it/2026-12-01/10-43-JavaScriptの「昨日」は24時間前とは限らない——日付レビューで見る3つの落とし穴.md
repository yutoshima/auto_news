---
title: "JavaScriptの「昨日」は24時間前とは限らない——日付レビューで見る3つの落とし穴"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-01T10:43:48
url: https://qiita.com/DaisukeNishi/items/bf10c3b79d3bcbd70542
---

# JavaScriptの「昨日」は24時間前とは限らない——日付レビューで見る3つの落とし穴

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月01日 10:43
- **URL**: [https://qiita.com/DaisukeNishi/items/bf10c3b79d3bcbd70542](https://qiita.com/DaisukeNishi/items/bf10c3b79d3bcbd70542)

## 概要

「日付を1日戻すだけ」の変更。差分は短く、テストもすぐ書けそうです。
ところが、日付のコードには「カレンダー」と「経過時間」という別々の物差しが入り込みます。普段使うタイムゾーンで動いたから、とレビューを終えると、この違いを見落とします。
今回はよくある落とし穴として、公開...

---

*この記事は自動収集システムによって保存されました。*
