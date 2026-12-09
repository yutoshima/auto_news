---
title: "Regional NAT Gateway をCloudFormationで自動モードから手動モードに切り替えてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-09T01:19:49
url: https://dev.classmethod.jp/articles/myan-aws-natgw-mode-changes-20261130/
---

# Regional NAT Gateway をCloudFormationで自動モードから手動モードに切り替えてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月09日 01:19
- **URL**: [https://dev.classmethod.jp/articles/myan-aws-natgw-mode-changes-20261130/](https://dev.classmethod.jp/articles/myan-aws-natgw-mode-changes-20261130/)

## 概要

Regional NAT Gateway を CloudFormation で自動モードから手動モードに切り替える際の動作を、実際の検証結果をもとにまとめました。変更セットでは置換不要と表示されても、実際にはNAT Gatewayが作り直されることや、送信元IPの扱いについて紹介します。

---

*この記事は自動収集システムによって保存されました。*
