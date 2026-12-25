---
title: "PythonのAsyncMockでawait漏れを見つける"
source: "Qiita (Python)"
category: "it"
published: 2026-12-25T02:24:07
url: https://qiita.com/hironakamura_ai/items/abeb0b6de59958220736
---

# PythonのAsyncMockでawait漏れを見つける

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月25日 02:24
- **URL**: [https://qiita.com/hironakamura_ai/items/abeb0b6de59958220736](https://qiita.com/hironakamura_ai/items/abeb0b6de59958220736)

## 概要

帳票IDを送る非同期ハンドラをテストで await して、モックの呼び出し回数も1になった。これで送信処理まで走ったと見ていい？
手元で await fetch(send) と書いて、send.assert_called_once_with("report-42") を通し...

---

*この記事は自動収集システムによって保存されました。*
