---
title: "ReadOnlyAccessの更新で増えたアクションをIsDataPlaneで分類し、Denyを見直す"
source: "DevelopersIO"
category: "it"
published: 2026-12-30T05:26:59
url: https://dev.classmethod.jp/articles/iam-readonlyaccess-version-diff-isdataplane/
---

# ReadOnlyAccessの更新で増えたアクションをIsDataPlaneで分類し、Denyを見直す

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 05:26
- **URL**: [https://dev.classmethod.jp/articles/iam-readonlyaccess-version-diff-isdataplane/](https://dev.classmethod.jp/articles/iam-readonlyaccess-version-diff-isdataplane/)

## 概要

ReadOnlyAccessでs3:GetObjectなどを拒否しても、PartiQLやS3 Tablesなど別のアクションで認可される操作ではデータを取得できます。該当するアクションを確認し、ポリシーの更新で増えたアクションをIsDataPlaneの値で分類するスクリプトを書いて確認しました。

---

*この記事は自動収集システムによって保存されました。*
