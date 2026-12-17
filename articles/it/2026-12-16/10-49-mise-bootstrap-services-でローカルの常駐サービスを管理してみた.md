---
title: "mise bootstrap services でローカルの常駐サービスを管理してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-16T10:49:46
url: https://dev.classmethod.jp/articles/mise-bootstrap-services-privoxy/
---

# mise bootstrap services でローカルの常駐サービスを管理してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 10:49
- **URL**: [https://dev.classmethod.jp/articles/mise-bootstrap-services-privoxy/](https://dev.classmethod.jp/articles/mise-bootstrap-services-privoxy/)

## 概要

brew services や各 CLI 側のデーモン管理をやめて mise に寄せたい方向けに、mise bootstrap services の使い方をまとめました。mise daemons との違いを整理しつつ、Privoxy で Snowflake 向け通信のみ SOCKS5 プロキシ経由にする具体例を紹介します。

---

*この記事は自動収集システムによって保存されました。*
