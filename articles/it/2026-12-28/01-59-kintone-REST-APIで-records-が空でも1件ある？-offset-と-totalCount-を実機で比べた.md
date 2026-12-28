---
title: "kintone REST APIで records が空でも1件ある？ offset と totalCount を実機で比べた"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-28T01:59:06
url: https://qiita.com/YushiYamamoto/items/cd200cdebc546534207c
---

# kintone REST APIで records が空でも1件ある？ offset と totalCount を実機で比べた

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月28日 01:59
- **URL**: [https://qiita.com/YushiYamamoto/items/cd200cdebc546534207c](https://qiita.com/YushiYamamoto/items/cd200cdebc546534207c)

## 概要

「同じ受付番号があれば更新、なければ追加」という連携を考えます。検索結果が次の形だったら、新しいレコードを作っていいでしょうか。
{
  "records": [],
  "totalCount": "1"
}

これは個人のkintone開発環境で取れた組み合わせです。条...

---

*この記事は自動収集システムによって保存されました。*
