---
title: "strongSwan を入れた EC2 をカスタマーゲートウェイにして、Site-to-Site VPN を最小構成で疎通させてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-16T08:45:28
url: https://dev.classmethod.jp/articles/site-to-site-vpn-strongswan-minimal/
---

# strongSwan を入れた EC2 をカスタマーゲートウェイにして、Site-to-Site VPN を最小構成で疎通させてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 08:45
- **URL**: [https://dev.classmethod.jp/articles/site-to-site-vpn-strongswan-minimal/](https://dev.classmethod.jp/articles/site-to-site-vpn-strongswan-minimal/)

## 概要

strongSwan を入れた EC2 をカスタマーゲートウェイにして、Site-to-Site VPN を静的ルーティングと事前共有キーの最小構成で疎通させてみました。参考テンプレートの Amazon Linux 2 のサポート終了や、既定のトンネルオプションで弱い暗号方式が選ばれた点など、ハマった点も書きました。

---

*この記事は自動収集システムによって保存されました。*
