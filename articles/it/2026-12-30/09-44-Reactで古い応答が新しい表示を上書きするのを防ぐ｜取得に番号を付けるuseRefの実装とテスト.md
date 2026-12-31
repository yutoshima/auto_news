---
title: "Reactで古い応答が新しい表示を上書きするのを防ぐ｜取得に番号を付けるuseRefの実装とテスト"
source: "Qiita (React)"
category: "it"
published: 2026-12-30T09:44:23
url: https://qiita.com/nelore/items/2636d6508a3fbdabffee
---

# Reactで古い応答が新しい表示を上書きするのを防ぐ｜取得に番号を付けるuseRefの実装とテスト

## メタデータ

- **情報源**: Qiita (React)
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 09:44
- **URL**: [https://qiita.com/nelore/items/2636d6508a3fbdabffee](https://qiita.com/nelore/items/2636d6508a3fbdabffee)

## 概要

一覧を開いて、別の画面へ移って、戻ってくる。それだけで「読み込み中…」のまま止まる不具合が、個人開発の React の画面にありました。
直すために「一覧が無ければ取り直す」処理を足すと、今度は別の問題が出てきます。取り直しが重なったとき、先に始めた取得の応答が後から届いて...

---

*この記事は自動収集システムによって保存されました。*
