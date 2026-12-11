---
title: "Cookie がないのに！？ AWS WAF と ELB for Envoy の検知挙動の違いについて"
source: "はてブ テクノロジー"
category: "it"
published: 2026-12-11T04:52:35
url: https://zenn.dev/cscloud_blog/articles/481325e14cfd2b
---

# Cookie がないのに！？ AWS WAF と ELB for Envoy の検知挙動の違いについて

## メタデータ

- **情報源**: はてブ テクノロジー
- **カテゴリ**: it
- **公開日時**: 2026年12月11日 04:52
- **URL**: [https://zenn.dev/cscloud_blog/articles/481325e14cfd2b](https://zenn.dev/cscloud_blog/articles/481325e14cfd2b)

## 概要

どうもセキュリティエンジニアの西川です。皆様いかがお過ごしでしょうか、私はインフルエンザに罹患し、やっと復調してまいりました。 今回は、ALB と ELB for Envoy（最近出たやつ）に同一の Web ACL を関連付け、AWS WAF の検知挙動を比較する検証を行いました。 結論から申し上げますと、ELB for Envoy では、Cookie...

---

*この記事は自動収集システムによって保存されました。*
