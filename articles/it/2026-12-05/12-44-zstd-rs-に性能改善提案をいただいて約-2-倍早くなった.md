---
title: "zstd-rs に性能改善提案をいただいて約 2 倍早くなった"
source: "はてブ テクノロジー"
category: "it"
published: 2026-12-05T12:44:05
url: https://voluntas.ghost.io/rapid-zstd-rs/
---

# zstd-rs に性能改善提案をいただいて約 2 倍早くなった

## メタデータ

- **情報源**: はてブ テクノロジー
- **カテゴリ**: it
- **公開日時**: 2026年12月05日 12:44
- **URL**: [https://voluntas.ghost.io/rapid-zstd-rs/](https://voluntas.ghost.io/rapid-zstd-rs/)

## 概要

時雨堂では WebAssembly (WasM) で Zstd を使っているため、Wasm に特化した Zstd を Rust で実装しました。性能は正直あまり考えず堅牢性を最優先実装しました。 その結果、公式を Emscripten で Wasm 化したライブラリより 2-3 倍遅い Zstd ライブラリができあがりました。圧縮率は特に変わらないのでとても満足してい...

---

*この記事は自動収集システムによって保存されました。*
