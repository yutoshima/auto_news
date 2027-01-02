---
title: "localStorage のデータを JSON で書き出して戻す: 2回読み込んでも増えない・古い控えで上書きしない復元"
source: "Qiita (JavaScript)"
category: "it"
published: 2027-01-02T02:57:01
url: https://qiita.com/fair_fennel1981/items/9110d838103d67829fca
---

# localStorage のデータを JSON で書き出して戻す: 2回読み込んでも増えない・古い控えで上書きしない復元

## メタデータ

- **情報源**: Qiita (JavaScript)
- **カテゴリ**: it
- **公開日時**: 2027年01月02日 02:57
- **URL**: [https://qiita.com/fair_fennel1981/items/9110d838103d67829fca](https://qiita.com/fair_fennel1981/items/9110d838103d67829fca)

## 概要

はじめに
localStorage に保存するアプリに「書き出し」と「読み込み」を付けるとき、読み込みの作り方しだいで次のことが起きます。

症状
原因
直し方

2回読み込むと同じ項目が増える
配列の後ろに足しているだけ

id で突き合わせる

直した内容...

---

*この記事は自動収集システムによって保存されました。*
