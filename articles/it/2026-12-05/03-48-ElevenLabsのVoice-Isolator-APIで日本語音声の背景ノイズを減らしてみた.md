---
title: "ElevenLabsのVoice Isolator APIで日本語音声の背景ノイズを減らしてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-05T03:48:47
url: https://dev.classmethod.jp/articles/elevenlabs-voice-isolator-api/
---

# ElevenLabsのVoice Isolator APIで日本語音声の背景ノイズを減らしてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月05日 03:48
- **URL**: [https://dev.classmethod.jp/articles/elevenlabs-voice-isolator-api/](https://dev.classmethod.jp/articles/elevenlabs-voice-isolator-api/)

## 概要

換気扇のような連続ノイズを混ぜた日本語の合成ナレーションを、ElevenLabsのVoice Isolator APIで処理しました。同じ音声を処理前後で聞き比べ、話し始める前の0.6秒に残った背景音をFFmpegで測ります。

---

*この記事は自動収集システムによって保存されました。*
