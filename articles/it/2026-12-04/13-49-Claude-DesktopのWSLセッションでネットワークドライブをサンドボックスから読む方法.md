---
title: "Claude DesktopのWSLセッションでネットワークドライブをサンドボックスから読む方法"
source: "DevelopersIO"
category: "it"
published: 2026-12-04T13:49:27
url: https://dev.classmethod.jp/articles/claude-code-wsl-sandbox-network-drive/
---

# Claude DesktopのWSLセッションでネットワークドライブをサンドボックスから読む方法

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月04日 13:49
- **URL**: [https://dev.classmethod.jp/articles/claude-code-wsl-sandbox-network-drive/](https://dev.classmethod.jp/articles/claude-code-wsl-sandbox-network-drive/)

## 概要

Claude DesktopのWSLセッションで、Windowsで割り当てたネットワークドライブをClaude Codeに読ませられるかを試しました。シンボリックリンクでは読めず、mount -t drvfsでマウントすると、サンドボックスを有効にしたままBashコマンドとReadツールから読めました。

---

*この記事は自動収集システムによって保存されました。*
