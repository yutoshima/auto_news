---
title: "Security Command Centerのミュートルールでcontainsを使うならNOT containsも足そう"
source: "DevelopersIO"
category: "it"
published: 2026-12-07T08:04:59
url: https://dev.classmethod.jp/articles/scc-mute-rule-not-contains/
---

# Security Command Centerのミュートルールでcontainsを使うならNOT containsも足そう

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 08:04
- **URL**: [https://dev.classmethod.jp/articles/scc-mute-rule-not-contains/](https://dev.classmethod.jp/articles/scc-mute-rule-not-contains/)

## 概要

Security Command Centerのミュートルールで配列の項目にcontainsを使うと、どれか1つの要素が一致すればミュートされます。BigQueryの決まったコピー処理の検出結果だけをミュートするために、NOT containsで「これ以外を含まない」を足した書き方をまとめます。

---

*この記事は自動収集システムによって保存されました。*
