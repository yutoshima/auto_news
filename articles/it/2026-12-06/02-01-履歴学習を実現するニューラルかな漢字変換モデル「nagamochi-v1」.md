---
title: "履歴学習を実現するニューラルかな漢字変換モデル「nagamochi-v1」"
source: "Zenn"
category: "it"
published: 2026-12-06T02:01:28
url: https://zenn.dev/azookey/articles/1f566c7167b6e4
---

# 履歴学習を実現するニューラルかな漢字変換モデル「nagamochi-v1」

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月06日 02:01
- **URL**: [https://zenn.dev/azookey/articles/1f566c7167b6e4](https://zenn.dev/azookey/articles/1f566c7167b6e4)

## 概要

2024年に公開したazooKey（macOS）では「ニューラルかな漢字変換システム Zenzai」という新しい仕組みを提案・搭載し、従来式の変換では実現不可能だった高精度な変換と実用的な速度を両立しました。 今回、これまで利用していた「zenz」というニューラルかな漢字変換モデルのシリーズと異なるアーキテクチャを持つ「nagamochi-v1」というモデルを構築し、履歴学習を大きく改善しました。この記事では履歴学習がこれまで難しかった背景や、nagamochi-v1の仕組みを紹介します。 nagamochi-v1は以下で試すことができます。 Zenzaiのコアにあるのは、zenzと呼ぶ...

---

*この記事は自動収集システムによって保存されました。*
