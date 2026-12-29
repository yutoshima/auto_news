---
title: "JavaScriptのincludes()で「Eが2個以上」を判定できない理由と、Mapを使った英単語検索"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-29T03:24:09
url: https://qiita.com/sprunki/items/24001cb9069a8cbf82df
---

# JavaScriptのincludes()で「Eが2個以上」を判定できない理由と、Mapを使った英単語検索

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月29日 03:24
- **URL**: [https://qiita.com/sprunki/items/24001cb9069a8cbf82df](https://qiita.com/sprunki/items/24001cb9069a8cbf82df)

## 概要

「5文字で、1文字目がC、3文字目がA、5文字目がE。さらに、単語全体でEを2個以上使う」
この条件なら、CEASE は残して CRANE は除外したいところです。ところが、検索条件を1文字ずつ includes() に渡すと、どちらも残ってしまいます。
自分が開発している...

---

*この記事は自動収集システムによって保存されました。*
