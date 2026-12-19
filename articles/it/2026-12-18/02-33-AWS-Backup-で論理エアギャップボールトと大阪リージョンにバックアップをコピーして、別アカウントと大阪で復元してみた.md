---
title: "AWS Backup で論理エアギャップボールトと大阪リージョンにバックアップをコピーして、別アカウントと大阪で復元してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-18T02:33:04
url: https://dev.classmethod.jp/articles/myan-aws-backup-lag-restore-20261218/
---

# AWS Backup で論理エアギャップボールトと大阪リージョンにバックアップをコピーして、別アカウントと大阪で復元してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月18日 02:33
- **URL**: [https://dev.classmethod.jp/articles/myan-aws-backup-lag-restore-20261218/](https://dev.classmethod.jp/articles/myan-aws-backup-lag-restore-20261218/)

## 概要

AWS Backup の論理エアギャップボールトを使って、アカウント侵害・DR・ランサムウェアに対策したバックアップ構成を検討し、実際に復元できるか確認してみました。EC2・RDS・Aurora を別アカウントと大阪リージョンで復元するまでの手順と、つまずいた点をまとめています。

---

*この記事は自動収集システムによって保存されました。*
