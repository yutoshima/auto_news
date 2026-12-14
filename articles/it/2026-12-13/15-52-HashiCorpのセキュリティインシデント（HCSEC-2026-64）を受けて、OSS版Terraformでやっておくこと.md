---
title: "HashiCorpのセキュリティインシデント（HCSEC-2026-64）を受けて、OSS版Terraformでやっておくこと"
source: "DevelopersIO"
category: "it"
published: 2026-12-13T15:52:47
url: https://dev.classmethod.jp/articles/terraform-hcsec-2026-64-lock-file-version-pinning/
---

# HashiCorpのセキュリティインシデント（HCSEC-2026-64）を受けて、OSS版Terraformでやっておくこと

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月13日 15:52
- **URL**: [https://dev.classmethod.jp/articles/terraform-hcsec-2026-64-lock-file-version-pinning/](https://dev.classmethod.jp/articles/terraform-hcsec-2026-64-lock-file-version-pinning/)

## 概要

HCSEC-2026-64で公式が推奨する依存関係の固定と自動アップグレードの回避を、OSS版Terraformでどう行うかをまとめました。ロックファイルのコミット、CIでのterraform init -lockfile=readonly、バージョンの絞り込みなどを扱います。

---

*この記事は自動収集システムによって保存されました。*
