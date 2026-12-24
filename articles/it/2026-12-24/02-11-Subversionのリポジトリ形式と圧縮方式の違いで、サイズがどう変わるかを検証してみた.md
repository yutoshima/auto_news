---
title: "Subversionのリポジトリ形式と圧縮方式の違いで、サイズがどう変わるかを検証してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-24T02:11:28
url: https://dev.classmethod.jp/articles/svn-repository-size/
---

# Subversionのリポジトリ形式と圧縮方式の違いで、サイズがどう変わるかを検証してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月24日 02:11
- **URL**: [https://dev.classmethod.jp/articles/svn-repository-size/](https://dev.classmethod.jp/articles/svn-repository-size/)

## 概要

Subversionのリポジトリ形式と圧縮方式（zlib・LZ4）の違いで、サイズがどう変わるかを検証しました。テキスト・画像・3Dデータ・JPEG・ZIPを同じ条件で読み込んで比べ、svnsyncとdump/loadで圧縮方式を指定する方法も確認してみました。

---

*この記事は自動収集システムによって保存されました。*
