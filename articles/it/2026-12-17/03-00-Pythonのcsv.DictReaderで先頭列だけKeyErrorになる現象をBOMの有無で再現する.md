---
title: "Pythonのcsv.DictReaderで先頭列だけKeyErrorになる現象をBOMの有無で再現する"
source: "Qiita (Python)"
category: "it"
published: 2026-12-17T03:00:32
url: https://qiita.com/Datasense/items/2931fda05208762c57bc
---

# Pythonのcsv.DictReaderで先頭列だけKeyErrorになる現象をBOMの有無で再現する

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 03:00
- **URL**: [https://qiita.com/Datasense/items/2931fda05208762c57bc](https://qiita.com/Datasense/items/2931fda05208762c57bc)

## 概要

Pythonのcsv.DictReaderで先頭列だけKeyErrorになるときは、repr()で列名を確認してみましょう。列名の先頭に\ufeffが付いていれば、UTF-8のBOMが文字として残っている可能性があります。入力がUTF-8だと確認できている場合は、utf-8...

---

*この記事は自動収集システムによって保存されました。*
