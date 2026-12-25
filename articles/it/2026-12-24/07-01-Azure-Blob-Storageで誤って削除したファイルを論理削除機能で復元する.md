---
title: "Azure Blob Storageで誤って削除したファイルを論理削除機能で復元する"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T07:01:51
url: https://dev.classmethod.jp/articles/azure-blob-soft-delete/
---

# Azure Blob Storageで誤って削除したファイルを論理削除機能で復元する

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 07:01
- **URL**: [https://dev.classmethod.jp/articles/azure-blob-soft-delete/](https://dev.classmethod.jp/articles/azure-blob-soft-delete/)

## 概要

Azure Blobの論理削除を有効にしてから、同じBlobを削除し、通常一覧と削除済み一覧の違いを確かめました。バージョン管理なしの構成でundeleteを実行し、元の内容と一致するまでを紹介します。ポータルでは保持設定を確認しています。

---

*この記事は自動収集システムによって保存されました。*
