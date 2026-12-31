---
title: "Claude Codeのコネクタで書き込み先を事前に宣言させるフックを作ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-30T15:18:55
url: https://dev.classmethod.jp/articles/claude-code-write-intent-hook/
---

# Claude Codeのコネクタで書き込み先を事前に宣言させるフックを作ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 15:18
- **URL**: [https://dev.classmethod.jp/articles/claude-code-write-intent-hook/](https://dev.classmethod.jp/articles/claude-code-write-intent-hook/)

## 概要

コネクタの書き込みを承認が必要な設定にしても、Claude Codeの確認画面では書き込み先が分かりません。書き込む前にClaudeに書き込み先を宣言させ、フックで照合してmacOSのダイアログで見せる仕組みを、Google Driveの例で紹介します。

---

*この記事は自動収集システムによって保存されました。*
