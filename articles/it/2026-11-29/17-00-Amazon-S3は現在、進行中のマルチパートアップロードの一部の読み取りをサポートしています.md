---
title: "Amazon S3は現在、進行中のマルチパートアップロードの一部の読み取りをサポートしています"
source: "AWS What's New"
category: "it"
published: 2026-11-29T17:00:00
url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/
---

# Amazon S3は現在、進行中のマルチパートアップロードの一部の読み取りをサポートしています

## メタデータ

- **情報源**: AWS What's New
- **カテゴリ**: it
- **公開日時**: 2026年11月29日 17:00
- **URL**: [https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/)

## 概要

Amazon S3 は、分割アップロードの各パートが到着した時点で即座に読み取り可能にします。オブジェクトのアップロードが完了する前でも、各パートが到着するとアプリケーションはダウンストリーム処理を開始でき、アップロードと処理を並行して実行できます。これにより、メディアの取り込み、トランスコード、分析、AI文字起こしなどの処理パイプラインを加速できます。

新しい GetPart API を使用すると、アップロード中および完了後のいずれの時点でも、パート全体またはパート内のバイト範囲を読み取ることができます。

---

*この記事は自動収集システムによって保存されました。*
