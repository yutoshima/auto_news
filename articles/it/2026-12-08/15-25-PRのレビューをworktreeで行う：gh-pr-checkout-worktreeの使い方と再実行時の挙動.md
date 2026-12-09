---
title: "PRのレビューをworktreeで行う：gh pr checkout --worktreeの使い方と再実行時の挙動"
source: "DevelopersIO"
category: "it"
published: 2026-12-08T15:25:43
url: https://dev.classmethod.jp/articles/gh-pr-checkout-worktree/
---

# PRのレビューをworktreeで行う：gh pr checkout --worktreeの使い方と再実行時の挙動

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月08日 15:25
- **URL**: [https://dev.classmethod.jp/articles/gh-pr-checkout-worktree/](https://dev.classmethod.jp/articles/gh-pr-checkout-worktree/)

## 概要

gh pr checkout --worktreeを使い、作業中のブランチを切り替えずにPRをworktreeでレビューする手順をGitHub CLI 2.106.1で確かめました。fork由来のPRで入る追跡設定、同じコマンドを再実行したときの挙動、片付け方も紹介します。

---

*この記事は自動収集システムによって保存されました。*
