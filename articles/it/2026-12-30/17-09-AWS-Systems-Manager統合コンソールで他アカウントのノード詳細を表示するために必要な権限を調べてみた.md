---
title: "AWS Systems Manager統合コンソールで他アカウントのノード詳細を表示するために必要な権限を調べてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-30T17:09:03
url: https://dev.classmethod.jp/articles/ssm-unified-console-cross-account-node-permissions/
---

# AWS Systems Manager統合コンソールで他アカウントのノード詳細を表示するために必要な権限を調べてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 17:09
- **URL**: [https://dev.classmethod.jp/articles/ssm-unified-console-cross-account-node-permissions/](https://dev.classmethod.jp/articles/ssm-unified-console-cross-account-node-permissions/)

## 概要

AWS Systems Managerの統合コンソールで他アカウントのノード詳細を表示するには、ReadOnlyAccessに加えてssm:ExecuteAPIとiam:PassRoleが必要でした。CloudTrailでの原因調査と、権限の組み合わせを変えて切り分けた結果を紹介します。

---

*この記事は自動収集システムによって保存されました。*
