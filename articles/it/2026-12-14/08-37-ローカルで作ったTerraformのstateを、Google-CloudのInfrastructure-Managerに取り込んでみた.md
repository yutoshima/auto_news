---
title: "ローカルで作ったTerraformのstateを、Google CloudのInfrastructure Managerに取り込んでみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-14T08:37:28
url: https://dev.classmethod.jp/articles/google-cloud-infrastructure-manager-import-statefile/
---

# ローカルで作ったTerraformのstateを、Google CloudのInfrastructure Managerに取り込んでみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月14日 08:37
- **URL**: [https://dev.classmethod.jp/articles/google-cloud-infrastructure-manager-import-statefile/](https://dev.classmethod.jp/articles/google-cloud-infrastructure-manager-import-statefile/)

## 概要

ローカルのterraform applyで作り、Cloud Storageにstateを置いていたリソースを、Google CloudのInfrastructure Managerに取り込み、ロックの解除で変更が反映される点や、差分が出なくなるまでの手順を確認してみました。

---

*この記事は自動収集システムによって保存されました。*
