---
title: "Cloudflare Workers の OIDC Bindings を試してみる"
source: "Zenn"
category: "it"
published: 2026-12-17T16:26:54
url: https://zenn.dev/mierune/articles/cloudflare-workers-oidc-bindings
---

# Cloudflare Workers の OIDC Bindings を試してみる

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 16:26
- **URL**: [https://zenn.dev/mierune/articles/cloudflare-workers-oidc-bindings](https://zenn.dev/mierune/articles/cloudflare-workers-oidc-bindings)

## 概要

Cloudflare から Workers 向けの OIDC Bindings（federated_credentials / oidc_tokens）が発表されました。 公式ブログのタイトルが「You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers」で、そのままなんですが「Worker 自身が見ないトークンなら漏洩させようがないよね」という話です。 Workers から AWS や GCP、Anthropic、OpenAI などの外部サービスを叩くとき、これまでは API キーやシーク...

---

*この記事は自動収集システムによって保存されました。*
