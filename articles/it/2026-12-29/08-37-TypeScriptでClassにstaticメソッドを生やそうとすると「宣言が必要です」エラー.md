---
title: "TypeScriptでClassにstaticメソッドを生やそうとすると「宣言が必要です」エラー"
source: "Qiita トレンド"
category: "it"
published: 2026-12-29T08:37:10
url: https://qiita.com/J-T_ky2g/items/caecc75867aa2466d8d6?utm_campaign=popular_items&utm_medium=feed&utm_source=popular_items
---

# TypeScriptでClassにstaticメソッドを生やそうとすると「宣言が必要です」エラー

## メタデータ

- **情報源**: Qiita トレンド
- **カテゴリ**: it
- **公開日時**: 2026年12月29日 08:37
- **URL**: [https://qiita.com/J-T_ky2g/items/caecc75867aa2466d8d6?utm_campaign=popular_items&utm_medium=feed&utm_source=popular_items](https://qiita.com/J-T_ky2g/items/caecc75867aa2466d8d6?utm_campaign=popular_items&utm_medium=feed&utm_source=popular_items)

## 概要

はじめに

TypeScriptでClassを書いていた途中

問題

画像のようにエラーになりstaticメソッドが生やせない

解決

カンマを書くところでセミコロンを書いていたので修正

export class Skill {
  constructor(
...

---

*この記事は自動収集システムによって保存されました。*
