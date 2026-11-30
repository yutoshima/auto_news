---
title: "Amazon S3 の新機能「GetPart」でマルチパートアップロード中のパートを読んでみた"
source: "DevelopersIO"
category: "it"
published: 2026-11-30T03:32:57
url: https://dev.classmethod.jp/articles/amazon-s3-getpart-multipart-upload/
---

# Amazon S3 の新機能「GetPart」でマルチパートアップロード中のパートを読んでみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年11月30日 03:32
- **URL**: [https://dev.classmethod.jp/articles/amazon-s3-getpart-multipart-upload/](https://dev.classmethod.jp/articles/amazon-s3-getpart-multipart-upload/)

## 概要

マルチパートアップロードの途中でも、パートを全体またはバイト範囲で読めました。パートの到着は PartUploaded 通知で受け取れます。JSONL や CSV のようなレコード単位のデータは、パート境界をまたぐレコードが欠けてもよい場合に、完了を待たずに後段の処理を始められる可能性があります。

---

*この記事は自動収集システムによって保存されました。*
