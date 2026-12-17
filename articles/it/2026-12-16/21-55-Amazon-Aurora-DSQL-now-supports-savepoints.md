---
title: "Amazon Aurora DSQL now supports savepoints"
source: "AWS What's New"
category: "it"
published: 2026-12-16T21:55:00
url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/
---

# Amazon Aurora DSQL now supports savepoints

## メタデータ

- **情報源**: AWS What's New
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 21:55
- **URL**: [https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/)

## 概要

<p><a href="https://aws.amazon.com/rds/aurora/dsql/">Amazon Aurora DSQL</a> now supports savepoints with the PostgreSQL SAVEPOINT, RELEASE SAVEPOINT, and ROLLBACK TO SAVEPOINT commands. You can undo part of a transaction, or recover from an error, without restarting the whole transaction.</p> 
<p>A savepoint marks a point inside a transaction. If a later statement fails, for example with a unique key violation, ROLLBACK TO SAVEPOINT undoes the statements that ran after the savepoint, and the tra

---

*この記事は自動収集システムによって保存されました。*
