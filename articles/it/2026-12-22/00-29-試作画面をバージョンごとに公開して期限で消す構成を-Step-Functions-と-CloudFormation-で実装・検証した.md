---
title: "試作画面をバージョンごとに公開して期限で消す構成を Step Functions と CloudFormation で実装・検証した"
source: "DevelopersIO"
category: "it"
published: 2026-12-22T00:29:28
url: https://dev.classmethod.jp/articles/stepfunctions-cfn-preview-cleanup/
---

# 試作画面をバージョンごとに公開して期限で消す構成を Step Functions と CloudFormation で実装・検証した

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月22日 00:29
- **URL**: [https://dev.classmethod.jp/articles/stepfunctions-cfn-preview-cleanup/](https://dev.classmethod.jp/articles/stepfunctions-cfn-preview-cleanup/)

## 概要

試作画面をバージョンごとの URL で公開し、期限が切れたら自動で削除する仕組みを Step Functions と CloudFormation で作り、AWS で動かして確かめました。手動での削除・公開の失敗・期限切れのどの場合も、バージョンごとのスタックは残りませんでした。

---

*この記事は自動収集システムによって保存されました。*
