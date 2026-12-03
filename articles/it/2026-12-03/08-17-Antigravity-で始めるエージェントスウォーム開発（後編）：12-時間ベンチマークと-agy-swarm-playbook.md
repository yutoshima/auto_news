---
title: "Antigravity で始めるエージェントスウォーム開発（後編）：12 時間ベンチマークと agy swarm playbook"
source: "Zenn"
category: "it"
published: 2026-12-03T08:17:55
url: https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2
---

# Antigravity で始めるエージェントスウォーム開発（後編）：12 時間ベンチマークと agy swarm playbook

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月03日 08:17
- **URL**: [https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2](https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2)

## 概要

佐藤一憲（Google Cloud, Developer Advocate） English version 前編では、スウォーム開発が求められる理由と Antigravity の /swarm の仕組みを紹介しました。前編の最後で触れたとおり、92 件のバックログを素の /swarm に渡して 12 時間走らせると、スコアは 65.8 点にとどまりました。ワーカーはまとめ役の指示待ちになり（平均 6.4 体のうち実際に動いていたのは 2.8 体だけ）、84 回の並列マージのうち 47 回でコンフリクトが起きて合計 405 行のコードが失われ、初期 issue が片付いたあとは 158 ...

---

*この記事は自動収集システムによって保存されました。*
