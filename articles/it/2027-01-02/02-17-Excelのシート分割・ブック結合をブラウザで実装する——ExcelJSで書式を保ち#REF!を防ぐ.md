---
title: "Excelのシート分割・ブック結合をブラウザで実装する——ExcelJSで書式を保ち#REF!を防ぐ"
source: "Qiita (JavaScript)"
category: "it"
published: 2027-01-02T02:17:30
url: https://qiita.com/sakutto-panda/items/e0eb2d043404db37abb4
---

# Excelのシート分割・ブック結合をブラウザで実装する——ExcelJSで書式を保ち#REF!を防ぐ

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2027年01月02日 02:17
- **URL**: [https://qiita.com/sakutto-panda/items/e0eb2d043404db37abb4](https://qiita.com/sakutto-panda/items/e0eb2d043404db37abb4)

## 概要

3 行まとめ

書式を保ったまま分割するために、シートをコピーするのではなく「元のブックを読み込み直して、対象シート以外を削除する」方式にした。列幅・結合セル・ウィンドウ枠の固定がそのまま残る
分割・結合すると、他のシートを参照する数式は参照先が消えて #REF! になる...

---

*この記事は自動収集システムによって保存されました。*
