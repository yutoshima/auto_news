---
title: "Azure Blob Storageで古い編集による上書きをETagで防ぐ"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T06:54:57
url: https://dev.classmethod.jp/articles/azure-blob-etag-if-match/
---

# Azure Blob Storageで古い編集による上書きをETagで防ぐ

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 06:54
- **URL**: [https://dev.classmethod.jp/articles/azure-blob-etag-if-match/](https://dev.classmethod.jp/articles/azure-blob-etag-if-match/)

## 概要

Azure Blob Storageの同じファイルを2人が編集すると、後の保存で先に保存した変更が消えることがあります。Azure CLIでETagを条件に保存し、古いETagを指定したREST APIの応答がHTTP 412になり、先の変更が残ることを確かめました。

---

*この記事は自動収集システムによって保存されました。*
