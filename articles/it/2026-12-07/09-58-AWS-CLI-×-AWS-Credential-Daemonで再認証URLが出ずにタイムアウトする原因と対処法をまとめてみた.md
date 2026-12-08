---
title: "AWS CLI × AWS Credential Daemonで再認証URLが出ずにタイムアウトする原因と対処法をまとめてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-07T09:58:02
url: https://dev.classmethod.jp/articles/credsd-credential-process-login-url/
---

# AWS CLI × AWS Credential Daemonで再認証URLが出ずにタイムアウトする原因と対処法をまとめてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 09:58
- **URL**: [https://dev.classmethod.jp/articles/credsd-credential-process-login-url/](https://dev.classmethod.jp/articles/credsd-credential-process-login-url/)

## 概要

AWS Credential Daemonをcredential_processに設定すると、AWS CLI使用時に再認証URLが表示されずタイムアウトすることがあります。botocoreのstderrバッファリングという原因と、/dev/ttyを使った回避策・非TTY環境との使い分けを紹介します。

---

*この記事は自動収集システムによって保存されました。*
