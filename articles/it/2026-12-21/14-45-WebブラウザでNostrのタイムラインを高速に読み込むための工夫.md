---
title: "WebブラウザでNostrのタイムラインを高速に読み込むための工夫"
source: "Zenn"
category: "it"
published: 2026-12-21T14:45:03
url: https://zenn.dev/lkjsxc/articles/7fe7ebbf80f2f2
---

# WebブラウザでNostrのタイムラインを高速に読み込むための工夫

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 14:45
- **URL**: [https://zenn.dev/lkjsxc/articles/7fe7ebbf80f2f2](https://zenn.dev/lkjsxc/articles/7fe7ebbf80f2f2)

## 概要

本記事は Nostr Advent Calendar 2026 の参加記事です。 Nostrで複数のリレーを購読していると、タイムラインに表示されるのは1件の投稿でも、同じイベントが短時間に何度も届くことがあります。 このとき、別のリレーから同じイベントが届くたびに、署名の検証もやり直す必要があるでしょうか。では、同じアカウントの別のイベントが届いた場合はどうでしょうか。 私（lkjsxc）は現在、Nostrクライアント「lava89」のエンジンをもとに、Webブラウザ向けNostrライブラリ「lava89lib」を開発しています。本記事では、タイムラインの読み込みを例に、lava89l...

---

*この記事は自動収集システムによって保存されました。*
