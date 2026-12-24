---
title: "svnadmin verifyの実行中に、EC2のどこに負荷がかかるのかを調べてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T01:58:51
url: https://dev.classmethod.jp/articles/svn-verify-ebs/
---

# svnadmin verifyの実行中に、EC2のどこに負荷がかかるのかを調べてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 01:58
- **URL**: [https://dev.classmethod.jp/articles/svn-verify-ebs/](https://dev.classmethod.jp/articles/svn-verify-ebs/)

## 概要

Subversionのリポジトリを確認するsvnadmin verifyを実行すると、EC2のどこに負荷がかかるのかを調べてみました。処理の流れをソースで確かめたうえで、gp3のスループットを3通りに変えて、EBSの読み込み量、CPU使用率、I/O待ちを測ってみました。

---

*この記事は自動収集システムによって保存されました。*
