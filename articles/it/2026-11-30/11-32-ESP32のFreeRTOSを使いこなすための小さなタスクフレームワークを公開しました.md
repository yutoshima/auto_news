---
title: "ESP32のFreeRTOSを使いこなすための小さなタスクフレームワークを公開しました"
source: "Zenn"
category: "it"
published: 2026-11-30T11:32:27
url: https://zenn.dev/bishi/articles/20261130a_article
---

# ESP32のFreeRTOSを使いこなすための小さなタスクフレームワークを公開しました

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月30日 11:32
- **URL**: [https://zenn.dev/bishi/articles/20261130a_article](https://zenn.dev/bishi/articles/20261130a_article)

## 概要

ESP32（ESP-IDF / FreeRTOS）向けの小さなタスクフレームワーク「eava RTOS Framework for ESP32」を公開しました。略して erf、関数の接頭辞も erf_ です。 FreeRTOS にはタスク・キュー・タイマといった道具がそろっています。ただ、道具があることと、それを使って安定して動くファームウェアを組めることは別の話です。1つのタスクに機能を詰め込みすぎる、処理の順序がタイミング次第で入れ替わる、キューがあふれてメッセージが消えたことに気づかない、といった問題は、道具の使い方のところで起こります。 このフレームワークがねらっているのは次の3...

---

*この記事は自動収集システムによって保存されました。*
