---
title: "Pythonのshlexで踏みやすい5つの落とし穴｜splitはシェルではない・バックスラッシュ・quoteと先頭のハイフン・#のコメント・空と壊れた入力"
source: "Qiita (Python)"
category: "it"
published: 2026-12-18T01:15:57
url: https://qiita.com/cauchye_asia/items/15176a5b7fd1621a31c1
---

# Pythonのshlexで踏みやすい5つの落とし穴｜splitはシェルではない・バックスラッシュ・quoteと先頭のハイフン・#のコメント・空と壊れた入力

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月18日 01:15
- **URL**: [https://qiita.com/cauchye_asia/items/15176a5b7fd1621a31c1](https://qiita.com/cauchye_asia/items/15176a5b7fd1621a31c1)

## 概要

TL;DR

shlex.split() は語に切るだけで、シェルの処理はしません。"echo a &amp;&amp; echo b" の &amp;&amp; は引数の1つになり、$APP_DIR・~・*.txt も展開されません。
引用符なしの \ は消えます。C:\Users\ops\new ...

---

*この記事は自動収集システムによって保存されました。*
