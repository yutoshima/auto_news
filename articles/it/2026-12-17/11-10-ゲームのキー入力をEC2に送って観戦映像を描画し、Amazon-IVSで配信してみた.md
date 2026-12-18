---
title: "ゲームのキー入力をEC2に送って観戦映像を描画し、Amazon IVSで配信してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-17T11:10:04
url: https://dev.classmethod.jp/articles/ec2-gpu-spectator-video-amazon-ivs/
---

# ゲームのキー入力をEC2に送って観戦映像を描画し、Amazon IVSで配信してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 11:10
- **URL**: [https://dev.classmethod.jp/articles/ec2-gpu-spectator-video-amazon-ivs/](https://dev.classmethod.jp/articles/ec2-gpu-spectator-video-amazon-ivs/)

## 概要

プレイヤーの端末からはゲームのキー入力だけを送り、EC2のGPUインスタンスで同じ試合を動かして観戦映像を描画し、Amazon IVSで配信しました。入力してから視聴者の画面に出るまでの遅延も、IVS PlayerとAVPlayerで比べてみました。

---

*この記事は自動収集システムによって保存されました。*
