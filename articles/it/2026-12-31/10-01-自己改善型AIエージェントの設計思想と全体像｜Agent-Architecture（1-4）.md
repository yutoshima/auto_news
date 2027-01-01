---
title: "自己改善型AIエージェントの設計思想と全体像｜Agent Architecture（1/4）"
source: "Zenn"
category: "it"
published: 2026-12-31T10:01:53
url: https://zenn.dev/y8dectir/articles/61e0756987b143
---

# 自己改善型AIエージェントの設計思想と全体像｜Agent Architecture（1/4）

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月31日 10:01
- **URL**: [https://zenn.dev/y8dectir/articles/61e0756987b143](https://zenn.dev/y8dectir/articles/61e0756987b143)

## 概要

OpenAIのAgent Improvement Loopでは、実行履歴とフィードバックから評価テストを作り、改善案をCodexに引き渡すまでの流れが紹介されています。AnthropicのDreaming with a dynamic workflowでは、終了したセッションから得た知見をWiki形式にまとめ、次のセッションで参照できるようにしています。 こうした流れを受けて、金融市場の取引手法を探索するエージェントを作り、日々の研究に使っています。 Agent Architecture（全4回） 第1回 自己改善型AIエージェントの設計思想と全体像（この記事） 第2回 AIエージェント...

---

*この記事は自動収集システムによって保存されました。*
