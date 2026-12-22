---
title: "Python 3.12 の PurePath.match で inbox 直下の CSV だけを選ぶには"
source: "Qiita (Python)"
category: "it"
published: 2026-12-22T03:29:49
url: https://qiita.com/szaxstom/items/c96f40f3aa09de162378
---

# Python 3.12 の PurePath.match で inbox 直下の CSV だけを選ぶには

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月22日 03:29
- **URL**: [https://qiita.com/szaxstom/items/c96f40f3aa09de162378](https://qiita.com/szaxstom/items/c96f40f3aa09de162378)

## 概要

取り込み候補の一覧から、相対パスの inbox 直下にある CSV だけを選びたいとします。p.match("inbox/*.csv") を使うと、archive/inbox/B.csv も対象になります。親ディレクトリを限定したい場合は、p.parent を先に比較すると...

---

*この記事は自動収集システムによって保存されました。*
