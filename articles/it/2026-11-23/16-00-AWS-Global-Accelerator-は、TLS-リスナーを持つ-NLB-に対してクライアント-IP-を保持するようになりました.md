---
title: "AWS Global Accelerator は、TLS リスナーを持つ NLB に対してクライアント IP を保持するようになりました"
source: "AWS What's New"
category: "it"
published: 2026-11-23T16:00:00
url: https://aws.amazon.com/about-aws/whats-new/2026/11/global-accelerator-client-ip-nlb-tls/
---

# AWS Global Accelerator は、TLS リスナーを持つ NLB に対してクライアント IP を保持するようになりました

## メタデータ

- **情報源**: AWS What's New
- **カテゴリ**: it
- **公開日時**: 2026年11月23日 16:00
- **URL**: [https://aws.amazon.com/about-aws/whats-new/2026/11/global-accelerator-client-ip-nlb-tls/](https://aws.amazon.com/about-aws/whats-new/2026/11/global-accelerator-client-ip-nlb-tls/)

## 概要

AWS Global Acceleratorは、TLSリスナーを持つNetwork Load Balancer（NLB）エンドポイントへ送信されるトラフィックのクライアントIPアドレスを現在保持します。NLBでTLSを終了しても、アプリケーション内で元のクライアントIPアドレスを確認できます。これにより、実際のクライアントIPに基づいてセキュリティグループ、ジオブロック、レート制限、不正検知、監査ログ、許可リスト、コンプライアンス制御を適用できます。

以前は、TLSリスナーを持つNLBを加速器に追加しても、c

---

*この記事は自動収集システムによって保存されました。*
