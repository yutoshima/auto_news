---
title: "AWS Control Tower で複数アカウントの管理を続けて解除すると、一部のアカウントの管理が解除されないときの対処方法"
source: "DevelopersIO"
category: "it"
published: 2026-12-15T08:58:32
url: https://dev.classmethod.jp/articles/tsnote-controltower-unmanage-account-one-at-a-time-001/
---

# AWS Control Tower で複数アカウントの管理を続けて解除すると、一部のアカウントの管理が解除されないときの対処方法

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月15日 08:58
- **URL**: [https://dev.classmethod.jp/articles/tsnote-controltower-unmanage-account-one-at-a-time-001/](https://dev.classmethod.jp/articles/tsnote-controltower-unmanage-account-one-at-a-time-001/)

## 概要

AWS Control Tower で複数のアカウントの管理を続けて解除すると、「Account Factory cannot deregister this account right now because another execution is in progress」で失敗することがあります。管理解除は 1 アカウントずつ、前のアカウントが [未登録] になってから実行してください。

---

*この記事は自動収集システムによって保存されました。*
