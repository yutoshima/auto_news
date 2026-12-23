---
title: "Amazon SES の Easy DKIM で、署名するヘッダーの指定やオーバーサインはできますか？"
source: "DevelopersIO"
category: "it"
published: 2026-12-23T02:47:27
url: https://dev.classmethod.jp/articles/tsnote-ses-easydkim-q-specify-the-header-fields-to-sign/
---

# Amazon SES の Easy DKIM で、署名するヘッダーの指定やオーバーサインはできますか？

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月23日 02:47
- **URL**: [https://dev.classmethod.jp/articles/tsnote-ses-easydkim-q-specify-the-header-fields-to-sign/](https://dev.classmethod.jp/articles/tsnote-ses-easydkim-q-specify-the-header-fields-to-sign/)

## 概要

Amazon SESのEasy DKIMではヘッダー指定やオーバーサインに対応していませんが、手動DKIM署名を使えば実現できます。実際に手動署名でオーバーサインしたメールを送信し、受信側で検証に通ることを確かめてみました。

---

*この記事は自動収集システムによって保存されました。*
