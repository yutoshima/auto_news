---
title: "llama.cpp のプロンプトが二重になる前に：messages と整形済み prompt の境界をテストする"
source: "Qiita (Python)"
category: "it"
published: 2026-12-22T03:41:04
url: https://qiita.com/anastasiameledo/items/72f0aac314de2ea9a3b6
---

# llama.cpp のプロンプトが二重になる前に：messages と整形済み prompt の境界をテストする

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月22日 03:41
- **URL**: [https://qiita.com/anastasiameledo/items/72f0aac314de2ea9a3b6](https://qiita.com/anastasiameledo/items/72f0aac314de2ea9a3b6)

## 概要

会話履歴を移植するとき、前のクライアントが保存した「テンプレート適用後の文字列」を、新しいクライアントがそのまま messages[0].content に入れてしまうことがあります。見た目はどちらも文字列ですが、前者はすでに会話全体を並べたもの、後者は会話の一発言の本文で...

---

*この記事は自動収集システムによって保存されました。*
