---
title: "自宅k3sのPostgreSQLを毎日GCSにバックアップして、リストアまで確かめてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-30T01:58:57
url: https://dev.classmethod.jp/articles/k3s-postgresql-backup-gcs-restore/
---

# 自宅k3sのPostgreSQLを毎日GCSにバックアップして、リストアまで確かめてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月30日 01:58
- **URL**: [https://dev.classmethod.jp/articles/k3s-postgresql-backup-gcs-restore/](https://dev.classmethod.jp/articles/k3s-postgresql-backup-gcs-restore/)

## 概要

自宅のラズパイが突然止まり、家計簿のDBがSSD1台にしかないと気づきました。そこで、k3sのCronJobでPostgreSQLを毎日Google Cloudにバックアップしました。サービスアカウントキーを置かない認証、2回目で失敗した原因、リストアして中身まで比べた結果をまとめています。

---

*この記事は自動収集システムによって保存されました。*
