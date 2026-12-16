---
title: "Claude Codeで .pem を拒否するならサンドボックスの allowRead で証明書を許可しよう"
source: "DevelopersIO"
category: "it"
published: 2026-12-16T06:52:24
url: https://dev.classmethod.jp/articles/claude-code-sandbox-pem-allowread/
---

# Claude Codeで .pem を拒否するならサンドボックスの allowRead で証明書を許可しよう

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月16日 06:52
- **URL**: [https://dev.classmethod.jp/articles/claude-code-sandbox-pem-allowread/](https://dev.classmethod.jp/articles/claude-code-sandbox-pem-allowread/)

## 概要

Claude Codeで Read(//**/*.pem) を拒否すると、サンドボックスの読み取りの拒否にも入り、macOSではルート証明書も読めなくなります。curl、git、Python、AWS CLIが証明書のエラーで止まりました。拒否は残したまま、allowRead に証明書のパスを6つ足して直しました。

---

*この記事は自動収集システムによって保存されました。*
