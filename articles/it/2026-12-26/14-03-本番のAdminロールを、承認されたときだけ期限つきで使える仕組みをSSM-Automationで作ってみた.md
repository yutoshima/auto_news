---
title: "本番のAdminロールを、承認されたときだけ期限つきで使える仕組みをSSM Automationで作ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-26T14:03:31
url: https://dev.classmethod.jp/articles/hasuto-temporary-admin-role-ssm-automation/
---

# 本番のAdminロールを、承認されたときだけ期限つきで使える仕組みをSSM Automationで作ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月26日 14:03
- **URL**: [https://dev.classmethod.jp/articles/hasuto-temporary-admin-role-ssm-automation/](https://dev.classmethod.jp/articles/hasuto-temporary-admin-role-ssm-automation/)

## 概要

本番のAdminロールを普段はだれも使えない状態にし、承認したときだけ期限つきで使えるようにしてみました。IAM ロールの信頼ポリシーに aws:CurrentTime で期限を付けた Allow の行を、承認者が Systems Manager のランブックで足すだけの仕組みです。

---

*この記事は自動収集システムによって保存されました。*
