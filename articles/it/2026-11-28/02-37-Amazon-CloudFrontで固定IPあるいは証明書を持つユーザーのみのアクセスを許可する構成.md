---
title: "Amazon CloudFrontで固定IPあるいは証明書を持つユーザーのみのアクセスを許可する構成"
source: "Zenn"
category: "it"
published: 2026-11-28T02:37:47
url: https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert
---

# Amazon CloudFrontで固定IPあるいは証明書を持つユーザーのみのアクセスを許可する構成

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 02:37
- **URL**: [https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert](https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert)

## 概要

社内向けや取引先向けの Web アプリケーションを、セキュリティグループの IP 許可リストで守っていることは多いと思います。ところが、在宅勤務や外出先の利用者のように送信元の IP を固定できない人が増えると、IP 制限だけでは運用がしんどくなります。そこで、登録済みの IP からの接続か、クライアント証明書を持っているかのいずれかの条件で通信を許可するという要件を考えます。 クライアントにも証明書を出させて検証する TLS を mTLS（相互 TLS）と呼び、Amazon CloudFront では利用者と CloudFront の間の mTLS を viewer mTLS として使...

---

*この記事は自動収集システムによって保存されました。*
