---
title: "PythonのPath.with_suffixはどこまで置き換える？ .tar.gzを処理するときの落とし穴"
source: "Qiita (Python)"
category: "it"
published: 2026-11-29T01:51:56
url: https://qiita.com/ennagara128/items/39129bdfc1895c0240a6
---

# PythonのPath.with_suffixはどこまで置き換える？ .tar.gzを処理するときの落とし穴

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 01:51
- **URL**: [https://qiita.com/ennagara128/items/39129bdfc1895c0240a6](https://qiita.com/ennagara128/items/39129bdfc1895c0240a6)

## 概要

report.tar.gz の出力名を report.zip にしたくて Path(name).with_suffix(".zip") と書くと、結果は report.tar.zip です。with_suffix() が置き換えるのは最後の拡張子です。そこで拡張子を全部取る...

---

*この記事は自動収集システムによって保存されました。*
