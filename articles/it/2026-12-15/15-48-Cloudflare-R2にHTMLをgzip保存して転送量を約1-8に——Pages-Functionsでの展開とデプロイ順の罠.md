---
title: "Cloudflare R2にHTMLをgzip保存して転送量を約1/8に——Pages Functionsでの展開とデプロイ順の罠"
source: "Qiita (Python)"
category: "it"
published: 2026-12-15T15:48:17
url: https://qiita.com/sakutto-panda/items/549f361f560beb0a4459
---

# Cloudflare R2にHTMLをgzip保存して転送量を約1/8に——Pages Functionsでの展開とデプロイ順の罠

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月15日 15:48
- **URL**: [https://qiita.com/sakutto-panda/items/549f361f560beb0a4459](https://qiita.com/sakutto-panda/items/549f361f560beb0a4459)

## 概要

3 行まとめ

R2 への全件アップロードが遅い原因を測ったら、並列数ではなく転送量で決まっていた（HTML 平均 約230KB、8・24・48 並列のどれでも 約0.5MB/s）。HTML を gzip で保存して、転送量を約1/8にした
gzip は mtime=0 ...

---

*この記事は自動収集システムによって保存されました。*
