---
title: "PDFを中綴じ小冊子に面付けする計算をTypeScriptで実装する——左とじ・右とじと白紙の補い方"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-17T01:57:04
url: https://qiita.com/sakutto-panda/items/ae4bda8237702d4e1850
---

# PDFを中綴じ小冊子に面付けする計算をTypeScriptで実装する——左とじ・右とじと白紙の補い方

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 01:57
- **URL**: [https://qiita.com/sakutto-panda/items/ae4bda8237702d4e1850](https://qiita.com/sakutto-panda/items/ae4bda8237702d4e1850)

## 概要

3 行まとめ

中綴じ冊子は、用紙1枚の表裏に4ページが入る。総ページ数を4の倍数 N に切り上げると、外側から i 枚目（0始まり）の表は「N−2i ページと 2i+1 ページ」、裏は「2i+2 ページと N−2i−1 ページ」になる。右とじはこの左右を入れ替えるだけ
...

---

*この記事は自動収集システムによって保存されました。*
