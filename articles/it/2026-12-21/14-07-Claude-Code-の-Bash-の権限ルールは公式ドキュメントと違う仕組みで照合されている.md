---
title: "Claude Code の Bash の権限ルールは公式ドキュメントと違う仕組みで照合されている"
source: "DevelopersIO"
category: "it"
published: 2026-12-21T14:07:37
url: https://dev.classmethod.jp/articles/claude-code-bash-permission-rule-compound-command/
---

# Claude Code の Bash の権限ルールは公式ドキュメントと違う仕組みで照合されている

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月21日 14:07
- **URL**: [https://dev.classmethod.jp/articles/claude-code-bash-permission-rule-compound-command/](https://dev.classmethod.jp/articles/claude-code-bash-permission-rule-compound-command/)

## 概要

Claude Code の Bash の deny / ask ルールが、複合コマンドを分割する前の行全体とも照合されてしまうことを検証しました。後ろに連結したコマンドのオプションにもルールが該当し、意図しない確認や拒否が発生します。

---

*この記事は自動収集システムによって保存されました。*
