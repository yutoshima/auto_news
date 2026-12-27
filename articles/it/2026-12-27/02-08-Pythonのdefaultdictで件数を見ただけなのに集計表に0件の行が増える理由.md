---
title: "Pythonのdefaultdictで件数を見ただけなのに集計表に0件の行が増える理由"
source: "Qiita (Python)"
category: "it"
published: 2026-12-27T02:08:42
url: https://qiita.com/ennagara128/items/58997d5efc38ba016d74
---

# Pythonのdefaultdictで件数を見ただけなのに集計表に0件の行が増える理由

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月27日 02:08
- **URL**: [https://qiita.com/ennagara128/items/58997d5efc38ba016d74](https://qiita.com/ennagara128/items/58997d5efc38ba016d74)

## 概要

東京の注文を2件、大阪の注文を1件だけ取り込みました。福岡の注文は0件です。ところが、福岡の件数を画面に表示したあとでCSV用の一覧を作ったら、福岡まで出力されました。
原因は、件数を表示するために書いた len(orders["福岡"]) です。Pythonの defau...

---

*この記事は自動収集システムによって保存されました。*
