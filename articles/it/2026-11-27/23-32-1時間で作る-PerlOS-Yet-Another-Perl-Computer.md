---
title: "1時間で作る PerlOS: Yet Another Perl Computer"
source: "Zenn"
category: "it"
published: 2026-11-27T23:32:57
url: https://zenn.dev/takesako/articles/8623cbed6c1bb6
---

# 1時間で作る PerlOS: Yet Another Perl Computer

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月27日 23:32
- **URL**: [https://zenn.dev/takesako/articles/8623cbed6c1bb6](https://zenn.dev/takesako/articles/8623cbed6c1bb6)

## 概要

普段書いているC言語のプログラムで疑問に思ったことはないでしょうか？ #include で使われる標準ライブラリの実体は、どこにある？ main関数が呼ばれるまで、誰がどんなことをしている？ printf関数は、どうやって文字を画面に出している？ この記事では、組み込み用のPerl言語処理系「microperl」を自作OSに組み込み、起動するとPerlのシェルが使える「PerlOS」を作る手順を解説します。 最初はC言語で自作OSの数十行のコードを書いて、仮想環境QEMUを用いてシリアルコンソール経由で文字を表示できるところから始めます。printfが存在しないベアメタ...

---

*この記事は自動収集システムによって保存されました。*
