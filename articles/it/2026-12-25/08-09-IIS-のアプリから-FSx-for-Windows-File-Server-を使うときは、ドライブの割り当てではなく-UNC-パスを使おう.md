---
title: "IIS のアプリから FSx for Windows File Server を使うときは、ドライブの割り当てではなく UNC パスを使おう"
source: "DevelopersIO"
category: "it"
published: 2026-12-25T08:09:25
url: https://dev.classmethod.jp/articles/fsx-windows-unc-path/
---

# IIS のアプリから FSx for Windows File Server を使うときは、ドライブの割り当てではなく UNC パスを使おう

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月25日 08:09
- **URL**: [https://dev.classmethod.jp/articles/fsx-windows-unc-path/](https://dev.classmethod.jp/articles/fsx-windows-unc-path/)

## 概要

EC2上のIISアプリから割り当てたドライブが見えない――その理由と解決策を、実際の検証を通じて紹介します。FSx に接続する際には UNC パスを使いましょう。

---

*この記事は自動収集システムによって保存されました。*
