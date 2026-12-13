---
title: "AgentCore GatewayのMemoryコネクタでユーザーごとに記憶を分けられるか検証してみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-13T04:47:43
url: https://dev.classmethod.jp/articles/agentcore-gateway-memory-connector-per-user-isolation/
---

# AgentCore GatewayのMemoryコネクタでユーザーごとに記憶を分けられるか検証してみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月13日 04:47
- **URL**: [https://dev.classmethod.jp/articles/agentcore-gateway-memory-connector-per-user-isolation/](https://dev.classmethod.jp/articles/agentcore-gateway-memory-connector-per-user-isolation/)

## 概要

Amazon Bedrock AgentCore GatewayのMemoryコネクタとAgentCore Policyで、AgentCore Memoryの記憶をユーザーごとに分けられるかを検証しました。ポリシーがない状態とある状態で、他のユーザーのactorIdを指定した結果を確認したので紹介します。

---

*この記事は自動収集システムによって保存されました。*
