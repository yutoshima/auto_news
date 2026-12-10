---
title: "S3 にアップロードされた JPEG 写真から、Lambda で再エンコードせずに位置情報などのメタデータを消してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-10T10:00:09
url: https://dev.classmethod.jp/articles/s3-lambda-jpeg-exif-gps-strip-without-reencoding/
---

# S3 にアップロードされた JPEG 写真から、Lambda で再エンコードせずに位置情報などのメタデータを消してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 10:00
- **URL**: [https://dev.classmethod.jp/articles/s3-lambda-jpeg-exif-gps-strip-without-reencoding/](https://dev.classmethod.jp/articles/s3-lambda-jpeg-exif-gps-strip-without-reencoding/)

## 概要

会員制サービスでユーザーがプロフィール写真をアップロードすると、EXIF に撮影場所の情報が残ってしまいます。今回は、Lambda と S3 を使って写真を再エンコードせずにメタデータだけを削除し、画質を保ったまま安全に配信する仕組みを東京リージョンで構築してみました。

---

*この記事は自動収集システムによって保存されました。*
