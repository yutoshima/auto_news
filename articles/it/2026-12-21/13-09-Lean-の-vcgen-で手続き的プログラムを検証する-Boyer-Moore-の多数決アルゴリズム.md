---
title: "Lean の vcgen で手続き的プログラムを検証する -- Boyer-Moore の多数決アルゴリズム --"
source: "Zenn"
category: "it"
published: 2026-12-21T13:09:44
url: https://zenn.dev/rikitoro/articles/2b9c75102b4ca9
---

# Lean の vcgen で手続き的プログラムを検証する -- Boyer-Moore の多数決アルゴリズム --

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 13:09
- **URL**: [https://zenn.dev/rikitoro/articles/2b9c75102b4ca9](https://zenn.dev/rikitoro/articles/2b9c75102b4ca9)

## 概要

こちらは、Lean 定理証明支援系言語 Advent Calendar 2026 の 21 日目の記事です。 最近の Lean 界隈(?)では、数学の証明だけでなく、プログラムの形式検証も大変バズっております。 私も一度、プログラムの正しさを証明してみたいと思っていました。 今回は for ループを含む手続き的なプログラムを Lean の vcgen タクティクで検証してみます。 今回の題材は、票を先頭から順に 1 回読むだけで過半数候補を 1 人選ぶ Boyer–Moore majority vote algorithm です。 過半数を得た人がいれば、必ずその人を返します。 このアル...

---

*この記事は自動収集システムによって保存されました。*
