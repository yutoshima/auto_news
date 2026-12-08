---
title: "PythonとopensslでP-256のCA鍵を点検する（試験用CAで終了コード0・1・2を確かめる）"
source: "Qiita (Python)"
category: "it"
published: 2026-12-08T07:22:36
url: https://qiita.com/masakazuimai/items/dc95a853a355ed9bc8b7
---

# PythonとopensslでP-256のCA鍵を点検する（試験用CAで終了コード0・1・2を確かめる）

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月08日 07:22
- **URL**: [https://qiita.com/masakazuimai/items/dc95a853a355ed9bc8b7](https://qiita.com/masakazuimai/items/dc95a853a355ed9bc8b7)

## 概要

HTTPS サイトを管理していて、証明書の点検を手元で再現したい方に向けた手順です。RSA と ECDSA（どちらも公開鍵署名に使う方式）の証明書を併用している場合、RSA 側だけを点検すると、ECDSA 側の中間 CA にある P-256 鍵を見落とします。CA は証明書...

---

*この記事は自動収集システムによって保存されました。*
