---
title: "AWS Site-to-Site VPN のトンネルのステータスが 「ダウン」 のまま変わりません。原因を教えてください"
source: "DevelopersIO"
category: "it"
published: 2026-12-04T09:00:09
url: https://dev.classmethod.jp/articles/tsnote-site-to-site-vpn-available-tunnel-down/
---

# AWS Site-to-Site VPN のトンネルのステータスが 「ダウン」 のまま変わりません。原因を教えてください

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月04日 09:00
- **URL**: [https://dev.classmethod.jp/articles/tsnote-site-to-site-vpn-available-tunnel-down/](https://dev.classmethod.jp/articles/tsnote-site-to-site-vpn-available-tunnel-down/)

## 概要

AWS Site-to-Site VPN でトンネルが「ダウン」のままになる問題に遭遇しました。デフォルトではルーター側が IKE ネゴシエーションを開始する必要があり、設定を読み込んだだけでは確立しないことが原因でした。ルーター側からの開始か AWS 側からの開始に変更することで解決します。その対策と実験結果をまとめます。

---

*この記事は自動収集システムによって保存されました。*
