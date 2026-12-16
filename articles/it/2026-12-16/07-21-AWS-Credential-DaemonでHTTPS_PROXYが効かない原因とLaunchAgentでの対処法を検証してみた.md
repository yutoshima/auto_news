---
title: "AWS Credential DaemonでHTTPS_PROXYが効かない原因とLaunchAgentでの対処法を検証してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-16T07:21:37
url: https://dev.classmethod.jp/articles/credsd-https-proxy-launchagent/
---

# AWS Credential DaemonでHTTPS_PROXYが効かない原因とLaunchAgentでの対処法を検証してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 07:21
- **URL**: [https://dev.classmethod.jp/articles/credsd-https-proxy-launchagent/](https://dev.classmethod.jp/articles/credsd-https-proxy-launchagent/)

## 概要

送信元IP制限があるIAMロールでAWS Credential Daemonを使うと、creds側にHTTPS_PROXYを付けてもトークン交換が弾かれることがあります。CloudTrailで実際の送信元IPを検証し、macOSのLaunchAgentでプロキシを通す手順と注意点をまとめました。

---

*この記事は自動収集システムによって保存されました。*
