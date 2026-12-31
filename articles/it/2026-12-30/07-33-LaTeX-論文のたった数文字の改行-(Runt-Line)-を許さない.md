---
title: "LaTeX 論文のたった数文字の改行 (Runt Line) を許さない"
source: "Zenn"
category: "it"
published: 2026-12-30T07:33:42
url: https://zenn.dev/shunk031/articles/latex-runt-line
---

# LaTeX 論文のたった数文字の改行 (Runt Line) を許さない

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 07:33
- **URL**: [https://zenn.dev/shunk031/articles/latex-runt-line](https://zenn.dev/shunk031/articles/latex-runt-line)

## 概要

こんにちは @shunk031 です。LaTeX で論文を書いていると、段落の最終行に 2〜3 文字だけ残ってしまうことがあります。ページ数に制限のある論文だと、たった数文字のために 1 行分の紙面を使ってしまうのはもったいないですよね。 組版では、短い単語やその一部だけが段落の最終行に残った行を runt (runt line) と呼びます。行のはみ出しを知らせる Overfull \hbox とは異なり、通常のコンパイルでは警告されません。PDF を目視で探すのも地味に面倒なので、Python で runt line の候補を検出し、赤枠を付けてみました。 LuaLaTeX であれば...

---

*この記事は自動収集システムによって保存されました。*
