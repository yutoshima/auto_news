---
title: "gzipで返るRSSを urllib で読む。先頭2バイトで判定する"
source: "Qiita (Python)"
category: "it"
published: 2026-12-13T08:38:19
url: https://qiita.com/aifan_jp/items/225890d22fda7ad97b00
---

# gzipで返るRSSを urllib で読む。先頭2バイトで判定する

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月13日 08:38
- **URL**: [https://qiita.com/aifan_jp/items/225890d22fda7ad97b00](https://qiita.com/aifan_jp/items/225890d22fda7ad97b00)

## 概要

XMLパーサーに渡す前にレスポンスを見る
AIファンの新着収集では、tools/collect.py と tools/feed_latest.py に、gzipの応答を展開する処理があります。urllib.request.urlopen() の read() で取った内容...

---

*この記事は自動収集システムによって保存されました。*
