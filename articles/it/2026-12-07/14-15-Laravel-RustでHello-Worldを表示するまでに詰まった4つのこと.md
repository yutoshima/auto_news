---
title: "Laravel RustでHello Worldを表示するまでに詰まった4つのこと"
source: "Zenn"
category: "it"
published: 2026-12-07T14:15:15
url: https://zenn.dev/ait/articles/laravel-rust-hello-world-pitfalls
---

# Laravel RustでHello Worldを表示するまでに詰まった4つのこと

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 14:15
- **URL**: [https://zenn.dev/ait/articles/laravel-rust-hello-world-pitfalls](https://zenn.dev/ait/articles/laravel-rust-hello-world-pitfalls)

## 概要

2026年12月1日に、Laravelの書き方をRustで使えるフレームワーク「Laravel Rust」の最初のベータが公開されました。ルーティング、ミドルウェア、セッション、認証、モデル、キューなどをそろえたフルスタックのフレームワークで、基盤はAxumとTokioです。PHPやComposerは使いません。 この記事は、macOSで新しいアプリを作り、/helloにHello, World!を表示するまでの記録です。公式の手順に沿って進め、途中で詰まった4か所と、それぞれの直し方を書きます。 確認した環境は次のとおりです。 macOS（Apple Silicon） Rust 1.1...

---

*この記事は自動収集システムによって保存されました。*
