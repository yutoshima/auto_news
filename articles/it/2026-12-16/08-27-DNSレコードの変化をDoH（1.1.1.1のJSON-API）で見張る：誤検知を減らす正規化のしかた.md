---
title: "DNSレコードの変化をDoH（1.1.1.1のJSON API）で見張る：誤検知を減らす正規化のしかた"
source: "Qiita (JavaScript)"
category: "it"
published: 2026-12-16T08:27:37
url: https://qiita.com/mashroom5648/items/5540652a75726f2b8355
---

# DNSレコードの変化をDoH（1.1.1.1のJSON API）で見張る：誤検知を減らす正規化のしかた

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 08:27
- **URL**: [https://qiita.com/mashroom5648/items/5540652a75726f2b8355](https://qiita.com/mashroom5648/items/5540652a75726f2b8355)

## 概要

顧客サイトの DNS レコードが知らないうちに変わったら気づけるように、Cloudflare Workers で定期的に DNS を引いて前回と比べる処理を書きました。Workers では dig が使えないので、Cloudflare の DNS over HTTPS（Do...

---

*この記事は自動収集システムによって保存されました。*
