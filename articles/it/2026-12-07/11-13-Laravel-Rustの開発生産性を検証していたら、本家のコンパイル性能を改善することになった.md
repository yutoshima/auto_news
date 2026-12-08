---
title: "Laravel Rustの開発生産性を検証していたら、本家のコンパイル性能を改善することになった"
source: "Zenn"
category: "it"
published: 2026-12-07T11:13:34
url: https://zenn.dev/shm_7ec/articles/laravel-rust-compile-time
---

# Laravel Rustの開発生産性を検証していたら、本家のコンパイル性能を改善することになった

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 11:13
- **URL**: [https://zenn.dev/shm_7ec/articles/laravel-rust-compile-time](https://zenn.dev/shm_7ec/articles/laravel-rust-compile-time)

## 概要

2026年12月1日（米国時間）、Laravel の Rust 版である Laravel Rust のベータ版が公開されました。翌日には Laravel Go も公開されています。 Introducing Laravel for Rust 公式のベンチマークでは、Laravel Rust のピークスループットは 1,774 RPS、Laravel PHP は 97 RPS でした。約18倍です。発表直後の話題も、ほとんどがこの実行性能に関するものでした。 一方で、私が気になったのは開発時の速さです。Rust は実行が速い代わりに、コンパイルを待つ時間があります。コードを1行直してから結果...

---

*この記事は自動収集システムによって保存されました。*
