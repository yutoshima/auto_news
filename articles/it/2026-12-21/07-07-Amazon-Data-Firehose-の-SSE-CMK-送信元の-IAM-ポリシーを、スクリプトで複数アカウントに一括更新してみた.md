---
title: "Amazon Data Firehose の SSE-CMK 送信元の IAM ポリシーを、スクリプトで複数アカウントに一括更新してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-21T07:07:40
url: https://dev.classmethod.jp/articles/amazon-data-firehose-sse-cmk-iam-policy-bulk-update/
---

# Amazon Data Firehose の SSE-CMK 送信元の IAM ポリシーを、スクリプトで複数アカウントに一括更新してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 07:07
- **URL**: [https://dev.classmethod.jp/articles/amazon-data-firehose-sse-cmk-iam-policy-bulk-update/](https://dev.classmethod.jp/articles/amazon-data-firehose-sse-cmk-iam-policy-bulk-update/)

## 概要

AWS Health の通知を受けて、Amazon Data Firehose のセキュリティ対応として、複数アカウントの IAM ポリシーに KMS 権限を一括追加する方法を紹介します。CloudShell スクリプトで、影響範囲の特定から更新、確認まで効率的に進める手順をまとめました。

---

*この記事は自動収集システムによって保存されました。*
