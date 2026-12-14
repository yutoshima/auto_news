---
title: "Workersのキャッシュを消しても応答が変わらない。ブラウザ側の保存と分けて確認する"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-14T09:28:20
url: https://qiita.com/hiro123/items/04e2678cbd7e2fc6c588
---

# Workersのキャッシュを消しても応答が変わらない。ブラウザ側の保存と分けて確認する

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月14日 09:28
- **URL**: [https://qiita.com/hiro123/items/04e2678cbd7e2fc6c588](https://qiita.com/hiro123/items/04e2678cbd7e2fc6c588)

## 概要

WorkersのCache APIから応答を削除しても、ブラウザのHTTPキャッシュまでは消えません。応答内容だけを見ると削除に失敗したように見えるので、Workerへ届いた回数と、元データを取得した回数を分けて確認します。
ローカルのworkerdと実ブラウザを使い、保存...

---

*この記事は自動収集システムによって保存されました。*
