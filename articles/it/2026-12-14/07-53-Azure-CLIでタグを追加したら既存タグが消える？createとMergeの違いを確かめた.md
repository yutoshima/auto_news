---
title: "Azure CLIでタグを追加したら既存タグが消える？createとMergeの違いを確かめた"
source: "DevelopersIO"
category: "it"
published: 2026-12-14T07:53:13
url: https://dev.classmethod.jp/articles/azure-tags-merge/
---

# Azure CLIでタグを追加したら既存タグが消える？createとMergeの違いを確かめた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月14日 07:53
- **URL**: [https://dev.classmethod.jp/articles/azure-tags-merge/](https://dev.classmethod.jp/articles/azure-tags-merge/)

## 概要

Azure CLIでタグを1個追加するつもりが、既存タグを置き換えてしまうことがあります。同じNSGでaz tag createとMergeを実行し、REST APIとポータルで結果を確認しました。指定しないタグの保持と、同名タグの値更新を分けて紹介します。

---

*この記事は自動収集システムによって保存されました。*
