---
title: "さようならRails"
source: "Zenn"
category: "it"
published: 2026-12-22T09:10:40
url: https://zenn.dev/iototaku/articles/deb065a8ddb58a
---

# さようならRails

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月22日 09:10
- **URL**: [https://zenn.dev/iototaku/articles/deb065a8ddb58a](https://zenn.dev/iototaku/articles/deb065a8ddb58a)

## 概要

13年間Railsで動かしてきた落し物ドットコムを、Codexに頼んでGoに書き換えた。 全面移行を指示してから本番で動くまでに約2時間半程度しかかからず、画面デザインの軽微な不具合も翌日までに解消された。 Webもバックグラウンド処理も、Fargateの最小構成（0.25 vCPU、512 MiB）のタスク1つに収まった。CPUとメモリの割り当てはともに80%減り、Savings Plansの単価で月に約4,570円分の削減になる。 移行前後の各8時間で比べると、平均メモリ使用量は2,200 MiBから65 MiBに減り、平均CPU使用量は98.4%減った。 落し物ドットコムを、Rub...

---

*この記事は自動収集システムによって保存されました。*
