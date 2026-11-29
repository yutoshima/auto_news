---
title: "自作バックテストの「最大DD」は最大ドローダウンではなかった——Pythonで勝率・PF・MDDの計算を監査する"
source: "Qiita (Python)"
category: "it"
published: 2026-11-29T02:42:28
url: https://qiita.com/sakutto-panda/items/f644202240ba185e7dbb
---

# 自作バックテストの「最大DD」は最大ドローダウンではなかった——Pythonで勝率・PF・MDDの計算を監査する

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 02:42
- **URL**: [https://qiita.com/sakutto-panda/items/f644202240ba185e7dbb](https://qiita.com/sakutto-panda/items/f644202240ba185e7dbb)

## 概要

3 行まとめ

自作の投資分析ツールのバックテストスクリプトを読み直したら、「最大DD」と表示している値の正体は 1取引あたりの最悪リターン だった。合成データで試すと、記録上の「最大DD」は −5% なのに、エクイティカーブから計算した最大ドローダウンは −18.55%...

---

*この記事は自動収集システムによって保存されました。*
