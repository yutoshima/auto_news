---
title: "Rust のリリースビルドではオーバーフローするダメージ計算を Rattle ではビルドエラーで検出できた"
source: "DevelopersIO"
category: "it"
published: 2026-12-20T02:04:51
url: https://dev.classmethod.jp/articles/rattle-vs-rust-dungeon-damage-overflow/
---

# Rust のリリースビルドではオーバーフローするダメージ計算を Rattle ではビルドエラーで検出できた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月20日 02:04
- **URL**: [https://dev.classmethod.jp/articles/rattle-vs-rust-dungeon-damage-overflow/](https://dev.classmethod.jp/articles/rattle-vs-rust-dungeon-damage-overflow/)

## 概要

Anthropic が公開した検証つきのプログラミング言語 Rattle と Rust で同じ戦闘ゲームをビルドし、ダメージ計算の不具合を検出できるタイミングを比べてみました。Rust ではビルドが成功する計算の不具合を、Rattle ではコードを Rattle 本来の書き方にすることで、テストを書かずにビルド時に検出できました。

---

*この記事は自動収集システムによって保存されました。*
