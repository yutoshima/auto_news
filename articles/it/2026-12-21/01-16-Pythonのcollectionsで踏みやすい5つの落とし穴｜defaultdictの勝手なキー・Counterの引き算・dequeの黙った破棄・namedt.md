---
title: "Pythonのcollectionsで踏みやすい5つの落とし穴｜defaultdictの勝手なキー・Counterの引き算・dequeの黙った破棄・namedtupleの等価・ChainMapの書き込み先"
source: "Qiita (Python)"
category: "it"
published: 2026-12-21T01:16:53
url: https://qiita.com/cauchye_asia/items/182ea85621b253cfb5d4
---

# Pythonのcollectionsで踏みやすい5つの落とし穴｜defaultdictの勝手なキー・Counterの引き算・dequeの黙った破棄・namedtupleの等価・ChainMapの書き込み先

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 01:16
- **URL**: [https://qiita.com/cauchye_asia/items/182ea85621b253cfb5d4](https://qiita.com/cauchye_asia/items/182ea85621b253cfb5d4)

## 概要

TL;DR

defaultdict は、d[key] で読んだだけでキーが増えます。get() と in では増えません。

Counter の - は 0 以下の結果を捨て、subtract() は負の数を残します。update() は置き換えではなく加算です。

...

---

*この記事は自動収集システムによって保存されました。*
