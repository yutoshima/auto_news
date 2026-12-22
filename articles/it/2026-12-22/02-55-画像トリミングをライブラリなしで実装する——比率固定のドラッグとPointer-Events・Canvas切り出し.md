---
title: "画像トリミングをライブラリなしで実装する——比率固定のドラッグとPointer Events・Canvas切り出し"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-22T02:55:20
url: https://qiita.com/sakutto-panda/items/47957f676e2c0cff0be0
---

# 画像トリミングをライブラリなしで実装する——比率固定のドラッグとPointer Events・Canvas切り出し

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月22日 02:55
- **URL**: [https://qiita.com/sakutto-panda/items/47957f676e2c0cff0be0](https://qiita.com/sakutto-panda/items/47957f676e2c0cff0be0)

## 概要

3 行まとめ

切り抜き範囲は常に元画像のピクセル座標で持ち、表示は % 指定で重ねるだけにした。画面上の座標は getBoundingClientRect() の比で元画像に換算するので、画像が縮小表示されていても計算がずれない
範囲の計算（初期位置・比率変更・移動・角...

---

*この記事は自動収集システムによって保存されました。*
