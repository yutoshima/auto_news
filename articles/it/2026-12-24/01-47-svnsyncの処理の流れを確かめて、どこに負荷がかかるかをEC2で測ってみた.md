---
title: "svnsyncの処理の流れを確かめて、どこに負荷がかかるかをEC2で測ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T01:47:08
url: https://dev.classmethod.jp/articles/svn-svnsync-load/
---

# svnsyncの処理の流れを確かめて、どこに負荷がかかるかをEC2で測ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 01:47
- **URL**: [https://dev.classmethod.jp/articles/svn-svnsync-load/](https://dev.classmethod.jp/articles/svn-svnsync-load/)

## 概要

svnsyncが1リビジョンごとに行う処理の流れをSubversionのソースで確かめ、EC2で負荷のかかる場所を測ってみました。ファイル数の違いと、同期先をhttp://にしたときのBasic認証（bcrypt）と権限確認の影響を、設定を変えて切り分けてみました。

---

*この記事は自動収集システムによって保存されました。*
