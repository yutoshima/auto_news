---
title: "Cloudflare Accessで利用者を制限したアプリの/healthだけを公開する：public path overrideの一致範囲を確かめた"
source: "DevelopersIO"
category: "it"
published: 2026-12-12T01:33:44
url: https://dev.classmethod.jp/articles/cloudflare-access-public-path-overrides/
---

# Cloudflare Accessで利用者を制限したアプリの/healthだけを公開する：public path overrideの一致範囲を確かめた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月12日 01:33
- **URL**: [https://dev.classmethod.jp/articles/cloudflare-access-public-path-overrides/](https://dev.classmethod.jp/articles/cloudflare-access-public-path-overrides/)

## 概要

Cloudflare Accessの既存アプリに、認証なしで公開するパスを足せるpublic path overrideが入りました。workers.devのWorkerで、完全一致とワイルドカードの範囲、大文字小文字やエンコードの扱い、狭いパスの別アプリとの優先を確かめました。

---

*この記事は自動収集システムによって保存されました。*
