---
title: "RSSの pubDate をPythonで日本時間にそろえる（-0000 の落とし穴つき）"
source: "Qiita (Python)"
category: "it"
published: 2026-12-10T08:33:43
url: https://qiita.com/aifan_jp/items/0a3766c2967c7accaf7e
---

# RSSの pubDate をPythonで日本時間にそろえる（-0000 の落とし穴つき）

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 08:33
- **URL**: [https://qiita.com/aifan_jp/items/0a3766c2967c7accaf7e](https://qiita.com/aifan_jp/items/0a3766c2967c7accaf7e)

## 概要

RSSの日付を文字列のまま並べると、日付がずれる
複数サイトのRSS・Atomを1つの一覧にまとめると、pubDate に GMT の日時と +0900 の日時が混ざります。たとえば Wed, 09 Dec 2026 16:30:00 GMT は、日本時間では 12月10...

---

*この記事は自動収集システムによって保存されました。*
