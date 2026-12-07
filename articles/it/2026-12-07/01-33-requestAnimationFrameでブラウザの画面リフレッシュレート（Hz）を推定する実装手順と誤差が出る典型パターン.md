---
title: "requestAnimationFrameでブラウザの画面リフレッシュレート（Hz）を推定する実装手順と誤差が出る典型パターン"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-07T01:33:19
url: https://qiita.com/veznik/items/2caa257fff5b3b37636a
---

# requestAnimationFrameでブラウザの画面リフレッシュレート（Hz）を推定する実装手順と誤差が出る典型パターン

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 01:33
- **URL**: [https://qiita.com/veznik/items/2caa257fff5b3b37636a](https://qiita.com/veznik/items/2caa257fff5b3b37636a)

## 概要

はじめに
120Hz や 144Hz、240Hz のモニターを使っていても、OS のディスプレイ設定やブラウザの省電力モード、HDMI ケーブルの帯域制限などが原因で、実際には 60Hz で描画されているケースは少なくありません。
フロントエンド開発でアニメーションや C...

---

*この記事は自動収集システムによって保存されました。*
