---
title: "AWS Systems Manager統合コンソールのレポートでインスタンス名が空になるので名前と対応付ける方法を試してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-31T07:27:13
url: https://dev.classmethod.jp/articles/ssm-unified-console-report-instance-name/
---

# AWS Systems Manager統合コンソールのレポートでインスタンス名が空になるので名前と対応付ける方法を試してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月31日 07:27
- **URL**: [https://dev.classmethod.jp/articles/ssm-unified-console-report-instance-name/](https://dev.classmethod.jp/articles/ssm-unified-console-report-instance-name/)

## 概要

AWS Systems Manager統合コンソールのノードのレポートは、EC2にNameタグがあっても「Name」列が空になります。代用としてAmazon Inspector、AWS Configの高度なクエリ、SSMインベントリとAthenaで、IDと名前を対応付ける方法を試しました。

---

*この記事は自動収集システムによって保存されました。*
