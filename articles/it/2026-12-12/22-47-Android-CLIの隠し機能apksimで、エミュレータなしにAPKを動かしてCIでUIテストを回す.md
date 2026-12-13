---
title: "Android CLIの隠し機能apksimで、エミュレータなしにAPKを動かしてCIでUIテストを回す"
source: "Zenn"
category: "it"
published: 2026-12-12T22:47:49
url: https://zenn.dev/syarihu/articles/bbfb782fef0ebc
---

# Android CLIの隠し機能apksimで、エミュレータなしにAPKを動かしてCIでUIテストを回す

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月12日 22:47
- **URL**: [https://zenn.dev/syarihu/articles/bbfb782fef0ebc](https://zenn.dev/syarihu/articles/bbfb782fef0ebc)

## 概要

Android CLI に、エミュレータを使わずに APK を Mac / Linux 上で直接動かす apksim という実験的な機能が入っている。ANDROID_CLI_APKSIM=1 を付けたときだけ使え、コマンドから画面が落ち着くまで約1.6秒、メモリは約0.5GB だった adbd モードにすると本物の adb から端末として見えて、Espresso / Compose UI テストが通る。AGP 9.5.3 なら connectedAndroidTest もそのまま動く（AGP 8 系の 8.6.0 と 8.13.2 では動かなかった） GitHub Actions の u...

---

*この記事は自動収集システムによって保存されました。*
