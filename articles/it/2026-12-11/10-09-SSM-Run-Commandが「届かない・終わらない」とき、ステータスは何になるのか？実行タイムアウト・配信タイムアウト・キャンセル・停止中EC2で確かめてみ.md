---
title: "SSM Run Commandが「届かない・終わらない」とき、ステータスは何になるのか？実行タイムアウト・配信タイムアウト・キャンセル・停止中EC2で確かめてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-11T10:09:00
url: https://dev.classmethod.jp/articles/202612-mitsuguchi-ssm-run-command-kensho/
---

# SSM Run Commandが「届かない・終わらない」とき、ステータスは何になるのか？実行タイムアウト・配信タイムアウト・キャンセル・停止中EC2で確かめてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月11日 10:09
- **URL**: [https://dev.classmethod.jp/articles/202612-mitsuguchi-ssm-run-command-kensho/](https://dev.classmethod.jp/articles/202612-mitsuguchi-ssm-run-command-kensho/)

## 概要

AWS SSM Run Command のステータスは `Success` と `Failed` だけじゃないんです。タイムアウトやキャンセルなど、様々なケースを実際に検証して、各ステータスの違いや所要時間を実測してみました。

---

*この記事は自動収集システムによって保存されました。*
