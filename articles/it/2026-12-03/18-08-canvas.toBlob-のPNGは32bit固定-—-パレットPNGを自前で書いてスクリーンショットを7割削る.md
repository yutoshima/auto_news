---
title: "canvas.toBlob のPNGは32bit固定 — パレットPNGを自前で書いてスクリーンショットを7割削る"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-03T18:08:22
url: https://qiita.com/pixnelo/items/d4184eb8ffad10aca167
---

# canvas.toBlob のPNGは32bit固定 — パレットPNGを自前で書いてスクリーンショットを7割削る

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月03日 18:08
- **URL**: [https://qiita.com/pixnelo/items/d4184eb8ffad10aca167](https://qiita.com/pixnelo/items/d4184eb8ffad10aca167)

## 概要

スクリーンショットや図版は、写真に比べて色数が少ない。それなのに canvas.toBlob('image/png') を通すと、透明な部分が1ピクセルもない画像でも1ピクセル4バイトのRGBAとして書き出される。パレットPNG（カラータイプ3、Indexed Color）...

---

*この記事は自動収集システムによって保存されました。*
