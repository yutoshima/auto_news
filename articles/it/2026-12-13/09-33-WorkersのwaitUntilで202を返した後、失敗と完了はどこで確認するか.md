---
title: "WorkersのwaitUntilで202を返した後、失敗と完了はどこで確認するか"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-13T09:33:28
url: https://qiita.com/hiro123/items/42c6272ab9d80130f7bf
---

# WorkersのwaitUntilで202を返した後、失敗と完了はどこで確認するか

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月13日 09:33
- **URL**: [https://qiita.com/hiro123/items/42c6272ab9d80130f7bf](https://qiita.com/hiro123/items/42c6272ab9d80130f7bf)

## 概要

waitUntilへPromiseを渡して202を返しても、後続処理の成功を返したことにはなりません。応答を読み終えた時点と、処理が完了・失敗した時点を別々に記録します。
ローカルのworkerdで、外部依存に相当する処理を途中で止め、応答の後から成功・失敗を返して比較しま...

---

*この記事は自動収集システムによって保存されました。*
