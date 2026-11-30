---
title: "【 Google Cloud 】 Cloud SQL のバックアップを別組織の大阪リージョンの Backup Vault に置いて、DRとランサムウェア対策を兼用する構成を試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-29T06:12:00
url: https://dev.classmethod.jp/articles/google-cloudsql-cross-org-bk-myan-20261129/
---

# 【 Google Cloud 】 Cloud SQL のバックアップを別組織の大阪リージョンの Backup Vault に置いて、DRとランサムウェア対策を兼用する構成を試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 06:12
- **URL**: [https://dev.classmethod.jp/articles/google-cloudsql-cross-org-bk-myan-20261129/](https://dev.classmethod.jp/articles/google-cloudsql-cross-org-bk-myan-20261129/)

## 概要

東京リージョンの Cloud SQL の拡張バックアップを、別の組織の大阪リージョンにある Backup Vault に保存し、本番側の権限が無い状態・本番のインスタンスを削除した後・本番のプロジェクトを削除した後に、別の組織のプロジェクトの大阪リージョンへリストアできるかを試してみました。

---

*この記事は自動収集システムによって保存されました。*
