---
title: "[LLMの仕組みから理解する] Strands Decider はどう動いているのか"
source: "Zenn"
category: "it"
published: 2026-11-29T07:14:55
url: https://zenn.dev/aws_japan/articles/strands-decider-how-it-works
---

# [LLMの仕組みから理解する] Strands Decider はどう動いているのか

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 07:14
- **URL**: [https://zenn.dev/aws_japan/articles/strands-decider-how-it-works](https://zenn.dev/aws_japan/articles/strands-decider-how-it-works)

## 概要

Jev を代表として決定モデルが登場し、最近では本番システムの中に組み込まれているとの話題も耳にするようになりました。System One とも呼ばれるこのモデルは、判断したい文章と選択肢を渡すとどの選択肢がどれだけの確率かを返します。 Strands Decider は、AWS がオープンソースで公開しているエージェントの SDK である Strands Agents の実験プロジェクト群 strands-labs から 2026 年 10 月に公開された決定モデルです。問い合わせの振り分け、ツール呼び出しの可否、yes/no の判定、順序のある尺度での採点のような、エージェントの中で...

---

*この記事は自動収集システムによって保存されました。*
