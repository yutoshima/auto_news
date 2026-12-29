---
title: "Argo CDがプライベートリポジトリを読めなくなったので、Deploy Keyで直してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-28T06:35:31
url: https://dev.classmethod.jp/articles/argocd-private-repository-deploy-key/
---

# Argo CDがプライベートリポジトリを読めなくなったので、Deploy Keyで直してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月28日 06:35
- **URL**: [https://dev.classmethod.jp/articles/argocd-private-repository-deploy-key/](https://dev.classmethod.jp/articles/argocd-private-repository-deploy-key/)

## 概要

リポジトリをプライベートにしたらArgo CDが読めなくなり、Deploy KeyとSealed Secretsで直しました。その手順と、直したのに画面でエラーが出るときの対処法を紹介します。
アプリは動き続けるため、2週間ほど気づけなかった話も書いています。

---

*この記事は自動収集システムによって保存されました。*
