---
title: "android CLIを使って、Compose PreviewのUI差分をスクショテストなしでASを開かずにPR上で確認する"
source: "Zenn"
category: "it"
published: 2026-12-02T00:00:06
url: https://zenn.dev/syarihu/articles/0fc1c752ced34b
---

# android CLIを使って、Compose PreviewのUI差分をスクショテストなしでASを開かずにPR上で確認する

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 00:00
- **URL**: [https://zenn.dev/syarihu/articles/0fc1c752ced34b](https://zenn.dev/syarihu/articles/0fc1c752ced34b)

## 概要

2026年10月にandroid CLIへ入った android preview render を使うと、Android Studioもエミュレータも使わずにCompose PreviewをPNGにできる 「状態ごとにPreviewを作る」をCompose実装の規約に書き、「Composableの変更があればbefore/afterを撮ってPR本文に表で貼る」をPR作成のskillに書いておくと、AIエージェントがPRを作るたびに見た目の差分がPRに載る スクリーンショットテストの代わりにはならない。スクリーンショットテストを入れていないプロジェクトで、Previewを見るためだけにAn...

---

*この記事は自動収集システムによって保存されました。*
