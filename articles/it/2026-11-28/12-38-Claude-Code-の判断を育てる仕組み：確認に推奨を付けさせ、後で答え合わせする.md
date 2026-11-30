---
title: "Claude Code の判断を育てる仕組み：確認に推奨を付けさせ、後で答え合わせする"
source: "Zenn"
category: "it"
published: 2026-11-28T12:38:14
url: https://zenn.dev/activecore/articles/ai-ask-recommend-answer-check
---

# Claude Code の判断を育てる仕組み：確認に推奨を付けさせ、後で答え合わせする

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年11月28日 12:38
- **URL**: [https://zenn.dev/activecore/articles/ai-ask-recommend-answer-check](https://zenn.dev/activecore/articles/ai-ask-recommend-answer-check)

## 概要

AI に仕事を任せると、確認が増える。「この文を送っていいですか」「この変更を取り込んでいいですか」。1 つずつは正しい確認でも、数が増えると全部を読むのがつらくなる。私の手元では、ある 3 作業日 (私が仕事をした日で 3 日) に AI からの確認が 180 回あり、答えられたのは 97 回だった。 この記事で答える問いは 1 つ。AI が「聞くか、自分で進めるか」「何を勧めるか」を、もっと適切に決められるようにするには、何をすればよいか。確認の多さは、その判断がずれている事の表れだと考えた。 芯は 2 つだ。AI の確認には必ず「私ならこうする」という推奨を付けさせる。そして答えが...

---

*この記事は自動収集システムによって保存されました。*
