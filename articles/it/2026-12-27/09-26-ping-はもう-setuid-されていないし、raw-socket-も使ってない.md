---
title: "ping はもう setuid されていないし、raw socket も使ってない"
source: "はてブ テクノロジー"
category: "it"
published: 2026-12-27T09:26:20
url: https://zenn.dev/kariya_mitsuru/articles/7c3e9a51d0b264
---

# ping はもう setuid されていないし、raw socket も使ってない

## メタデータ

- **情報源**: はてブ テクノロジー
- **カテゴリ**: it
- **公開日時**: 2026年12月27日 09:26
- **URL**: [https://zenn.dev/kariya_mitsuru/articles/7c3e9a51d0b264](https://zenn.dev/kariya_mitsuru/articles/7c3e9a51d0b264)

## 概要

はじめに ping と言えば setuid されたプログラムの代表格である。ICMP を送るには raw socket が必要で、raw socket を使うには特権が必要で、だから ping には setuid が付いている。そう思っていた。 いや、さすがに今は setuid じゃなくて Capability[1] の CAP_NET_RAW を付けてるんだよね？ぐらいまでは知識をアッ...

---

*この記事は自動収集システムによって保存されました。*
