---
title: "Amazon S3 Files は、VPC 外部のエージェントからのマウントをサポートするようになりました"
source: "AWS What's New"
category: "it"
published: 2026-11-29T20:05:00
url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/
---

# Amazon S3 Files は、VPC 外部のエージェントからのマウントをサポートするようになりました

## メタデータ

- **情報源**: AWS What's New
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 20:05
- **URL**: [https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)

## 概要

あなたのエージェントが仮想プライベートクラウド（VPC）外部で実行される場合でも、Amazon S3 Filesファイルシステムをマウントできるようになり、エージェントはAmazon S3内のデータをファイルとして直接扱えるようになります。

多くのエージェントは、デフォルトではVPCに接続されていない Amazon Bedrock AgentCore Runtime や AWS Lambda MicroVM のコンテナ内で実行されます。以前は、これらのエージェントからファイルシステムをマウントするために AgentCore Runtime と Lambda MicroVM を VPC アクセス可能に設定していました。現在は、エージェントがファイルをマウントします。

---

*この記事は自動収集システムによって保存されました。*
