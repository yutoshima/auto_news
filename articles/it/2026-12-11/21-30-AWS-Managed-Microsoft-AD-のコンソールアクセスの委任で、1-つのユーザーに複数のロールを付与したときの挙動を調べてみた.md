---
title: "AWS Managed Microsoft AD のコンソールアクセスの委任で、1 つのユーザーに複数のロールを付与したときの挙動を調べてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-11T21:30:04
url: https://dev.classmethod.jp/articles/aws-msad-management-console-access-multiple-roles/
---

# AWS Managed Microsoft AD のコンソールアクセスの委任で、1 つのユーザーに複数のロールを付与したときの挙動を調べてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月11日 21:30
- **URL**: [https://dev.classmethod.jp/articles/aws-msad-management-console-access-multiple-roles/](https://dev.classmethod.jp/articles/aws-msad-management-console-access-multiple-roles/)

## 概要

AWS Managed Microsoft AD の 1 ユーザーに複数の IAM ロールを付与した場合の挙動を検証しました。サインイン時のロール選択画面、選択したロールの権限、ユーザーへの割り当てを 1 ロールに戻した場合とグループ経由で割り当てた場合の挙動をまとめます。

---

*この記事は自動収集システムによって保存されました。*
