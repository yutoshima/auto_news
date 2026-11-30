---
title: "GitHub ActionsからPATもGitHub App Private Keyも駆逐する"
source: "Zenn"
category: "it"
published: 2026-11-27T02:51:13
url: https://zenn.dev/tmknom/articles/github-app-token-exchange-system
---

# GitHub ActionsからPATもGitHub App Private Keyも駆逐する

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月27日 02:51
- **URL**: [https://zenn.dev/tmknom/articles/github-app-token-exchange-system](https://zenn.dev/tmknom/articles/github-app-token-exchange-system)

## 概要

GitHub ActionsではGITHUB_TOKENで権限が足りない場合、PAT（Personal Access Token）やGitHub App Token（Installation Access Token）を使います。PATに比べるとGitHub App Tokenはだいぶマシですが、Private Keyの管理が課題になります。そこで GATES というソフトウェアを作ってみたので紹介します。 GitHub App Tokenをワークフロー内で直接生成するには、GitHub AppのPrivate Keyをワークフローへ渡すのが一般的です。actions/create-gi...

---

*この記事は自動収集システムによって保存されました。*
