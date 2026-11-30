---
title: "Amazon S3 Files は、VPC の外部にいるエージェントからのマウントをサポートするようになりました"
source: "AWS What's New"
category: "it"
published: 2026-11-29T20:05:00
url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/
---

# Amazon S3 Files は、VPC の外部にいるエージェントからのマウントをサポートするようになりました

## メタデータ

- **情報源**: AWS What's New
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 20:05
- **URL**: [https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)

## 概要

エージェントが仮想プライベートクラウド（VPC）外部で実行されている状態で、Amazon S3 Files ファイルシステムをマウントできるようになり、エージェントが直接 Amazon S3 のデータをファイルとして扱えるようになります。

多くのエージェントは Amazon Bedrock AgentCore Runtime や AWS Lambda MicroVM のコンテナ内で実行されており、デフォルトでは VPC への接続を持っていません。従来は、これらのエージェントからファイルシステムをマウントするために AgentCore Runtime と Lambda MicroVM を VPC アクセス対応に設定していました。現在では、エージェントがファイルをマウントします。

---

*この記事は自動収集システムによって保存されました。*
