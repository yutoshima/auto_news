---
title: "Azure利用費をリソースグループ別に毎日チェックし、閾値超過したらSlackに通知するようにしてみた（Logic Apps + マネージドID）"
source: "DevelopersIO"
category: "it"
published: 2026-12-02T07:51:19
url: https://dev.classmethod.jp/articles/azure-cost-daily-check-logic-apps-slack/
---

# Azure利用費をリソースグループ別に毎日チェックし、閾値超過したらSlackに通知するようにしてみた（Logic Apps + マネージドID）

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 07:51
- **URL**: [https://dev.classmethod.jp/articles/azure-cost-daily-check-logic-apps-slack/](https://dev.classmethod.jp/articles/azure-cost-daily-check-logic-apps-slack/)

## 概要

Azure検証環境で予想外のコスト増加に気づくのが遅れた経験から、RG別の日次コストチェックをLogic Appsで自動化しました。マネージドIDとSlack連携を活用した再発防止の仕組みを、ハマったポイントとともにお伝えします。

---

*この記事は自動収集システムによって保存されました。*
