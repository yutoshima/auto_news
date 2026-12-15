---
title: "Playwright で操作マニュアルを自動生成する (2/3) — 実装編：1 つの内容定義からヘルプ・Markdown・画像を作る"
source: "Zenn"
category: "it"
published: 2026-12-14T23:05:50
url: https://zenn.dev/motowo/articles/playwright-manual-auto-generation-2
---

# Playwright で操作マニュアルを自動生成する (2/3) — 実装編：1 つの内容定義からヘルプ・Markdown・画像を作る

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月14日 23:05
- **URL**: [https://zenn.dev/motowo/articles/playwright-manual-auto-generation-2](https://zenn.dev/motowo/articles/playwright-manual-auto-generation-2)

## 概要

画面の文言を 1 か所変えると、アプリ内ヘルプと手順書と画像の 3 か所が古くなります。この回では、TypeScript の内容定義を 1 つだけ書き、そこからアプリ内ヘルプ・Markdown の手順書・赤枠と番号の付いたスクリーンショットの 3 つを作ります。撮影したい画面の状態は URL で再現し、Playwright で撮って注釈（赤枠と番号）を重ねます。公式の toHaveScreenshot() で足りる範囲と、自前の差分判定にした理由も比べます。 第 1 回では、このマニュアル修正の手間を、撮り直し・書き直し・画面との食い違いの 3 つに分けて仕組みを設計しました。今回は、第...

---

*この記事は自動収集システムによって保存されました。*
