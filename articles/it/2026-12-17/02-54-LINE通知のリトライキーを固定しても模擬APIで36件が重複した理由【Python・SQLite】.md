---
title: "LINE通知のリトライキーを固定しても模擬APIで36件が重複した理由【Python・SQLite】"
source: "Qiita (Python)"
category: "it"
published: 2026-12-17T02:54:20
url: https://qiita.com/hakufukusha/items/7ea020aff88789d5eaad
---

# LINE通知のリトライキーを固定しても模擬APIで36件が重複した理由【Python・SQLite】

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 02:54
- **URL**: [https://qiita.com/hakufukusha/items/7ea020aff88789d5eaad](https://qiita.com/hakufukusha/items/7ea020aff88789d5eaad)

## 概要

36件の通知を用意し、送信先が受理した直後に接続を切りました。送信側が同じリトライキーで再試行すると、模擬APIに届いたHTTP要求は72回、受理は36件。重複は0件です。
次に、同じ送信プログラムへ36件の通知をそれぞれ2回ずつ登録しました。今度は72件が受理され、36件...

---

*この記事は自動収集システムによって保存されました。*
