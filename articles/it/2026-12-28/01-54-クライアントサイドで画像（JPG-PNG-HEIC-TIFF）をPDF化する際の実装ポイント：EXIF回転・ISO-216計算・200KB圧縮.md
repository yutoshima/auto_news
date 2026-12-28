---
title: "クライアントサイドで画像（JPG/PNG/HEIC/TIFF）をPDF化する際の実装ポイント：EXIF回転・ISO 216計算・200KB圧縮"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-28T01:54:18
url: https://qiita.com/browserplaydev/items/ac66daae411cb695b60e
---

# クライアントサイドで画像（JPG/PNG/HEIC/TIFF）をPDF化する際の実装ポイント：EXIF回転・ISO 216計算・200KB圧縮

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月28日 01:54
- **URL**: [https://qiita.com/browserplaydev/items/ac66daae411cb695b60e](https://qiita.com/browserplaydev/items/ac66daae411cb695b60e)

## 概要

請求書やレシート、スマホで撮影したノート、縦長のWebスクリーンショットを1つのPDFファイルへまとめる処理は、従来サーバー側で ImageMagick や Ghostscript を動かして実装されることが多くありました。しかし、機密性の高い書類や身分証を外部サーバーへ送...

---

*この記事は自動収集システムによって保存されました。*
