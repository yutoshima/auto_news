---
title: "AIに直接バイナリを編集させたら、コンパイラの-O3よりも早くなり、その正しさもLean 4で証明できた話"
source: "Zenn"
category: "it"
published: 2026-12-01T22:42:35
url: https://zenn.dev/koukyosyumei/articles/c12422d128b9c6
---

# AIに直接バイナリを編集させたら、コンパイラの-O3よりも早くなり、その正しさもLean 4で証明できた話

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月01日 22:42
- **URL**: [https://zenn.dev/koukyosyumei/articles/c12422d128b9c6](https://zenn.dev/koukyosyumei/articles/c12422d128b9c6)

## 概要

こんにちは。コロンビア大学でシステムセキュリティ・ソフトウェア検証などを研究している Koukyosyumei です。 前回の記事では、Rustのような型システムをアセンブリそのものに導入することで、機械語レベルでメモリ安全性を検査し、さらにその型検査器の健全性をLean 4で証明するNoCompilerというツールを紹介しました。 さて、今回はNoCompilerに、2つの機械語プログラムの機能等価性（Functional Equivalence）を形式検証する機能を追加し、AIエージェントにコンパイラが生成した機械語を直接最適化させてみた、という話です。 LLVMやGCCといったコン...

---

*この記事は自動収集システムによって保存されました。*
