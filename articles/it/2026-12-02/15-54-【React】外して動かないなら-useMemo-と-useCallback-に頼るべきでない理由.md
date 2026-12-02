---
title: "【React】外して動かないなら useMemo と useCallback に頼るべきでない理由"
source: "Qiita (React)"
category: "it"
published: 2026-12-02T15:54:54
url: https://qiita.com/mizuki_wakabayashi/items/c53d4f31795706429a73
---

# 【React】外して動かないなら useMemo と useCallback に頼るべきでない理由

## メタデータ

- **情報源**: Qiita (React)
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 15:54
- **URL**: [https://qiita.com/mizuki_wakabayashi/items/c53d4f31795706429a73](https://qiita.com/mizuki_wakabayashi/items/c53d4f31795706429a73)

## 概要

止まったはずの useEffect がまた動く

useEffect の依存に入れたオブジェクトのせいで通信が何度も走るので、useMemo で包んで止めた
依存配列の警告を消すために、関数を useCallback で包んだ
コールバック関数のような役割なので、なんと...

---

*この記事は自動収集システムによって保存されました。*
