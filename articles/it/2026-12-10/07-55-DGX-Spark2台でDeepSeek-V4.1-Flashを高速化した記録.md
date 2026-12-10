---
title: "DGX Spark2台でDeepSeek-V4.1-Flashを高速化した記録"
source: "Zenn"
category: "it"
published: 2026-12-10T07:55:53
url: https://zenn.dev/bita/articles/504ba1c06f18f3
---

# DGX Spark2台でDeepSeek-V4.1-Flashを高速化した記録

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 07:55
- **URL**: [https://zenn.dev/bita/articles/504ba1c06f18f3](https://zenn.dev/bita/articles/504ba1c06f18f3)

## 概要

この記事は bitA Advent Calendar 2026 9日目の記事です。 社内向けコーディング支援基盤（bita-code claude）の推論サーバーを9世代（v1〜v9）にわたって高速化しました。対象は2台のNVIDIA DGX Spark（GB10、アーキテクチャSM121）で動かすDeepSeek-V4.1-Flash-1017-EXL3-2.9bpwです。最終的に単体・複数人の生成速度は約2倍、長文読込は約1.8倍、GPU上のKVキャッシュ容量は約5.1倍（294,655→1,506,188トークン）まで伸ばせました。 この記事はローカルLLMや社内向け推論基盤を運用...

---

*この記事は自動収集システムによって保存されました。*
