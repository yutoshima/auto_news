---
title: "Raspberry Pi Pico の動かし方"
source: "Zenn"
category: "it"
published: 2026-12-19T04:32:55
url: https://zenn.dev/megeton/articles/c534f700abf98d
---

# Raspberry Pi Pico の動かし方

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月19日 04:32
- **URL**: [https://zenn.dev/megeton/articles/c534f700abf98d](https://zenn.dev/megeton/articles/c534f700abf98d)

## 概要

macOS 15.7.3 Arduino IDE 2.3.11 Raspberry Pi Pico H 基本設定 → 設定 → 追加ボードマネージャのURL に以下のURLを追加する。 ツール → ボード → ボードマネージャ から Raspberry Pi Pico/RP2040/RP2350 version 6.5.0 を選択してインストールする。 ただUSBで繋いでも反応してくれない。BOOTSEL を押しながらでないとダメなようだ。ただし二回目以降はそのまま繋げても反応した。 ツール → ボードで Raspberry Pi Pico を選択する ポートで /dev/cu.usbm...

---

*この記事は自動収集システムによって保存されました。*
