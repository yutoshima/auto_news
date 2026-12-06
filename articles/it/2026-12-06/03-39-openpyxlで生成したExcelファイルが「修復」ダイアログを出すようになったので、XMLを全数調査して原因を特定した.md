---
title: "openpyxlで生成したExcelファイルが「修復」ダイアログを出すようになったので、XMLを全数調査して原因を特定した"
source: "Qiita (Python)"
category: "it"
published: 2026-12-06T03:39:09
url: https://qiita.com/algoent/items/cb39bfe52309769eea05
---

# openpyxlで生成したExcelファイルが「修復」ダイアログを出すようになったので、XMLを全数調査して原因を特定した

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月06日 03:39
- **URL**: [https://qiita.com/algoent/items/cb39bfe52309769eea05](https://qiita.com/algoent/items/cb39bfe52309769eea05)

## 概要

販売している Excel スプレッドシート（openpyxl で生成）を実機の Excel で開いたら、

「一部の内容に問題が見つかりました。可能な限り内容を回復しますか？」

という修復ダイアログが出ました。修復して開くと、今度はシートの右側（数式が入った列）が丸ごと空...

---

*この記事は自動収集システムによって保存されました。*
