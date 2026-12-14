---
title: "PDFのパスワード設定・解除をブラウザで実装する——@cantoo/pdf-libでAES-256暗号化と制限解除"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-14T09:43:01
url: https://qiita.com/sakutto-panda/items/204aab472918e1f06569
---

# PDFのパスワード設定・解除をブラウザで実装する——@cantoo/pdf-libでAES-256暗号化と制限解除

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月14日 09:43
- **URL**: [https://qiita.com/sakutto-panda/items/204aab472918e1f06569](https://qiita.com/sakutto-panda/items/204aab472918e1f06569)

## 概要

3 行まとめ

本家の pdf-lib は暗号化に対応していない。フォークの @cantoo/pdf-lib を使うと、doc.encrypt() で AES-256 の暗号化ができ、PDFDocument.load(buf, { password }) で復号して読み込...

---

*この記事は自動収集システムによって保存されました。*
