---
title: "[アップデート] CloudWatch Observations（プレビュー）が出たので、アラームなしで障害を検知して AWS DevOps Agent に自動調査させてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-01T08:22:14
url: https://dev.classmethod.jp/articles/try-cloudwatch-observations-devops-agent-investigation/
---

# [アップデート] CloudWatch Observations（プレビュー）が出たので、アラームなしで障害を検知して AWS DevOps Agent に自動調査させてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月01日 08:22
- **URL**: [https://dev.classmethod.jp/articles/try-cloudwatch-observations-devops-agent-investigation/](https://dev.classmethod.jp/articles/try-cloudwatch-observations-devops-agent-investigation/)

## 概要

CloudWatch Observations（プレビュー）を、OpenTelemetry の計装をしていないサーバーレスアプリで試し、CloudWatch アラームを1本も作らずに DynamoDB のスロットリングを検知して AWS DevOps Agent が自動で調査するところまで確かめました。検知から根本原因・緩和策が出るまでの時系列と、自動調査の重大度の既定値などの注意点をまとめています。

---

*この記事は自動収集システムによって保存されました。*
