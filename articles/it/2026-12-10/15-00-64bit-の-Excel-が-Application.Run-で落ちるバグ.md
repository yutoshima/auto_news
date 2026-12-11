---
title: "64bit の Excel が Application.Run で落ちるバグ"
source: "Zenn"
category: "it"
published: 2026-12-10T15:00:07
url: https://zenn.dev/prizmprograms/articles/excel-run-crash-64bit
---

# 64bit の Excel が Application.Run で落ちるバグ

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 15:00
- **URL**: [https://zenn.dev/prizmprograms/articles/excel-run-crash-64bit](https://zenn.dev/prizmprograms/articles/excel-run-crash-64bit)

## 概要

この記事は Excel-Fun.xls* Advent Calendar 2026 の 11 日目の記事です。 次の条件がそろっているとき、Run で呼んだ関数を途中で終了すると、呼ばれた Excel が落ちます。 64bit 版の Excel 別のプログラム (VBA や PowerShell など) から、As Excel.Application のように型を決めて動かしている 呼んだ関数が文字列・オブジェクト・配列を返す Microsoft 365 の Excel (ビルド 16.0.20729.20008) 64bit 版で確認しています。 同じフォルダに 2 つのブックを用意し...

---

*この記事は自動収集システムによって保存されました。*
