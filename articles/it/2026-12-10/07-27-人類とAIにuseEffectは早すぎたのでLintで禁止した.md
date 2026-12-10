---
title: "人類とAIにuseEffectは早すぎたのでLintで禁止した"
source: "Zenn"
category: "it"
published: 2026-12-10T07:27:28
url: https://zenn.dev/microcms/articles/b46c5028f73452
---

# 人類とAIにuseEffectは早すぎたのでLintで禁止した

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 07:27
- **URL**: [https://zenn.dev/microcms/articles/b46c5028f73452](https://zenn.dev/microcms/articles/b46c5028f73452)

## 概要

弊社が開発しているmicroCMSというプロダクトでは、管理画面にReactを使用しています。 このReactにはuseEffectというAPIがありますが、うまく扱うためには絶妙な判断を要し、Reactの習熟度を測るためにも使えるほど扱いが難しいAPIです。 このAIエージェント全盛の時代に、人間にとってもAIエージェントにとっても扱いが難しいuseEffectを、レビューや心がけで正しく使わせるのではなく、機械的に使用を禁止するようにしました。 この記事ではその取り組みの背景や実際にどのような作業をしたのかを紹介します。 元々rulesファイルであったりエージェントSKILLで、us...

---

*この記事は自動収集システムによって保存されました。*
