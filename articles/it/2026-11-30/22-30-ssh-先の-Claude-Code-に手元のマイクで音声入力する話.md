---
title: "ssh 先の Claude Code に手元のマイクで音声入力する話"
source: "Zenn"
category: "it"
published: 2026-11-30T22:30:05
url: https://zenn.dev/daiius/articles/micmux-ssh-microphone-forwarding
---

# ssh 先の Claude Code に手元のマイクで音声入力する話

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月30日 22:30
- **URL**: [https://zenn.dev/daiius/articles/micmux-ssh-microphone-forwarding](https://zenn.dev/daiius/articles/micmux-ssh-microphone-forwarding)

## 概要

リモート開発サーバーに Claude Code を常駐させ、手元の端末から ssh 接続する方 Claude アプリからでなく、ターミナルから使用することが中心の方 手元の端末のマイクから、ssh 先マシンで音声入力を使用したい方 remote control を使用すれば Claude アプリから音声入力できます。 ですが最初に claude コマンドをリポジトリ中で打つときにはターミナル + ssh からですし、ちょっとしたコマンドを手動で実行したかったりします。 そこで Claude アプリとターミナルを行き来しなくても済むようにしたい、という計画を立てています。今回は音声入力を ...

---

*この記事は自動収集システムによって保存されました。*
