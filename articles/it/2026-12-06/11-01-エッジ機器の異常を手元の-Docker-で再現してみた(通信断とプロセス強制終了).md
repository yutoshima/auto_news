---
title: "エッジ機器の異常を手元の Docker で再現してみた(通信断とプロセス強制終了)"
source: "DevelopersIO"
category: "it"
published: 2026-12-06T11:01:36
url: https://dev.classmethod.jp/articles/edge-fault-injection-with-docker/
---

# エッジ機器の異常を手元の Docker で再現してみた(通信断とプロセス強制終了)

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月06日 11:01
- **URL**: [https://dev.classmethod.jp/articles/edge-fault-injection-with-docker/](https://dev.classmethod.jp/articles/edge-fault-injection-with-docker/)

## 概要

エッジ機器の異常を、手元の Docker と iptables で再現する方法の例を示します。通信断とプロセス強制終了を試したところ、この構成では、通信断だけでは欠損が出ませんでした。通信断が検知される前にプロセスを強制終了すると、その間の分が失われました。

---

*この記事は自動収集システムによって保存されました。*
