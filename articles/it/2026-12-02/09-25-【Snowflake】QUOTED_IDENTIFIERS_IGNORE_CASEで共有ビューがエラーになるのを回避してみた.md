---
title: "【Snowflake】QUOTED_IDENTIFIERS_IGNORE_CASEで共有ビューがエラーになるのを回避してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-02T09:25:11
url: https://dev.classmethod.jp/articles/snowflake-share-secure-view-quoted-identifiers-ignore-case/
---

# 【Snowflake】QUOTED_IDENTIFIERS_IGNORE_CASEで共有ビューがエラーになるのを回避してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 09:25
- **URL**: [https://dev.classmethod.jp/articles/snowflake-share-secure-view-quoted-identifiers-ignore-case/](https://dev.classmethod.jp/articles/snowflake-share-secure-view-quoted-identifiers-ignore-case/)

## 概要

共有先のsessionでQUOTED_IDENTIFIERS_IGNORE_CASEをTRUEにすると、共有したsecure viewがエラーになりました。共有元のschemaにFALSEを設定して回避した手順を紹介します。

---

*この記事は自動収集システムによって保存されました。*
