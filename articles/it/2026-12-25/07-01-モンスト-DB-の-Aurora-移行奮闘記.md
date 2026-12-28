---
title: "モンスト DB の Aurora 移行奮闘記"
source: "Zenn"
category: "it"
published: 2026-12-25T07:01:38
url: https://zenn.dev/mixi/articles/3f3206091ff47f
---

# モンスト DB の Aurora 移行奮闘記

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月25日 07:01
- **URL**: [https://zenn.dev/mixi/articles/3f3206091ff47f](https://zenn.dev/mixi/articles/3f3206091ff47f)

## 概要

オンプレミスで運用されていたモンストの MariaDB サーバーを、4回に分けて Aurora に移行しました データの移行及び検証には AWS DMS（FullLoad + CDC + Validation）を使い、問題があった場合の切り戻しも AWS DMS を使って準備をしました DMS に問題が発生した場合に備え、代替のデータ修正・検証方法として percona toolkit を採用し、手順を整備しました リハーサルを重ねても、本番では次のような問題が起きました オンプレ側の timeout が DMS の推奨値より短く、接続断でメンテナンスを延長 net_read_timeo...

---

*この記事は自動収集システムによって保存されました。*
