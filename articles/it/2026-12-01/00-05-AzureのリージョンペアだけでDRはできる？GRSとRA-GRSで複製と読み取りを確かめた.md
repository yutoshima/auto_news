---
title: "AzureのリージョンペアだけでDRはできる？GRSとRA-GRSで複製と読み取りを確かめた"
source: "DevelopersIO"
category: "it"
published: 2026-12-01T00:05:17
url: https://dev.classmethod.jp/articles/azure-region-pairs-disaster-recovery/
---

# AzureのリージョンペアだけでDRはできる？GRSとRA-GRSで複製と読み取りを確かめた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月01日 00:05
- **URL**: [https://dev.classmethod.jp/articles/azure-region-pairs-disaster-recovery/](https://dev.classmethod.jp/articles/azure-region-pairs-disaster-recovery/)

## 概要

Azureのリージョンペアは、アプリ全体の自動復旧を保証する仕組みではありません。東日本のストレージアカウントでGRSとRA-GRSを試し、セカンダリが西日本に決まること、GRSでは読めずRA-GRSでも書けないことを確かめ、DR設計で決めることを整理します。

---

*この記事は自動収集システムによって保存されました。*
