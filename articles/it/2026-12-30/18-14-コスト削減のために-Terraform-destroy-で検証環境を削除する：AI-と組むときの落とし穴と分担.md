---
title: "コスト削減のために Terraform destroy で検証環境を削除する：AI と組むときの落とし穴と分担"
source: "Zenn"
category: "it"
published: 2026-12-30T18:14:03
url: https://zenn.dev/harieshokunin/articles/terraform-destroy-staging-teardown
---

# コスト削減のために Terraform destroy で検証環境を削除する：AI と組むときの落とし穴と分担

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 18:14
- **URL**: [https://zenn.dev/harieshokunin/articles/terraform-destroy-staging-teardown](https://zenn.dev/harieshokunin/articles/terraform-destroy-staging-teardown)

## 概要

使われなくなった stg 環境（ECS / Aurora / CloudFront / Lambda@Edge / Auth0 / S3 など）を terraform destroy で削除しました。コマンドを打つのは人、Claude はコマンドを出して出力を読む役、と分けて進めました -refresh=false の plan では削除対象が 94 件と出ましたが、出力の途中にリージョン未設定のエラーが埋もれていて、本当は 201 件でした。Plan: の行だけでなく Error の有無も必ず見ます 「別管理」と思っていた stack が同じ DNS ゾーンや Auth0 を使っていま...

---

*この記事は自動収集システムによって保存されました。*
