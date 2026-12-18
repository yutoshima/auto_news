---
title: "ゲームのプレイ映像をプレイヤーの端末からAmazon IVSに直接送って配信してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-17T12:23:48
url: https://dev.classmethod.jp/articles/game-client-video-amazon-ivs-api-gateway/
---

# ゲームのプレイ映像をプレイヤーの端末からAmazon IVSに直接送って配信してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 12:23
- **URL**: [https://dev.classmethod.jp/articles/game-client-video-amazon-ivs-api-gateway/](https://dev.classmethod.jp/articles/game-client-video-amazon-ivs-api-gateway/)

## 概要

プレイヤーのMacで描いたゲームの画面をffmpegでエンコードし、Amazon IVSに直接送って配信しました。ストリームキーはAPI GatewayとLambdaで作ったAPIから受け取り、プレイヤーの端末にキーを渡すときの本番での扱いも考えてみました。

---

*この記事は自動収集システムによって保存されました。*
