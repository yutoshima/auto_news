---
title: "円の中にランダム配置すると中心に集まる — r = R * random() を20万点で測って、sqrtで直す"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-23T02:45:34
url: https://qiita.com/albertn/items/994d72b624efbeb44a39
---

# 円の中にランダム配置すると中心に集まる — r = R * random() を20万点で測って、sqrtで直す

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月23日 02:45
- **URL**: [https://qiita.com/albertn/items/994d72b624efbeb44a39](https://qiita.com/albertn/items/994d72b624efbeb44a39)

## 概要

円形のスポーン範囲に敵やアイテムを置くとき、角度と距離をどちらも一様ランダムに選ぶ書き方はよく見かけます。ところがこの書き方だと、点は中心付近に集まります。20万点で測ると、半径が半分の円（面積は全体の4分の1）の中に50.02%が入りました。均一配置なら25%のはずで、ち...

---

*この記事は自動収集システムによって保存されました。*
