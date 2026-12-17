---
title: "React的クリーンアーキテクチャ ~Atomic Designとモノレポでカオスな src/components から脱却する試み~"
source: "Qiita (React)"
category: "it"
published: 2026-12-16T22:06:31
url: https://qiita.com/ko-sato-primebrains/items/9a19e46ed6f8525913ca
---

# React的クリーンアーキテクチャ ~Atomic Designとモノレポでカオスな src/components から脱却する試み~

## メタデータ

- **情報源**: Qiita (React)
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 22:06
- **URL**: [https://qiita.com/ko-sato-primebrains/items/9a19e46ed6f8525913ca](https://qiita.com/ko-sato-primebrains/items/9a19e46ed6f8525913ca)

## 概要

導入
Reactのコーディングをしながら、こう考えた。
src/componentsに共通UI部品を突っ込んでいくと肥大化していく。src/components配下でさらにネストをするとカオスになる。粒度の異なるcomponentが同階層にいるのは窮屈だ。とかくにsrc/...

---

*この記事は自動収集システムによって保存されました。*
