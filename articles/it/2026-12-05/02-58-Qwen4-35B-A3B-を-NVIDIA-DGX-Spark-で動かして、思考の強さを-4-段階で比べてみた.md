---
title: "Qwen4-35B-A3B を NVIDIA DGX Spark で動かして、思考の強さを 4 段階で比べてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-05T02:58:21
url: https://dev.classmethod.jp/articles/dgx-spark-qwen4-35b-a3b-first-touch/
---

# Qwen4-35B-A3B を NVIDIA DGX Spark で動かして、思考の強さを 4 段階で比べてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月05日 02:58
- **URL**: [https://dev.classmethod.jp/articles/dgx-spark-qwen4-35b-a3b-first-touch/](https://dev.classmethod.jp/articles/dgx-spark-qwen4-35b-a3b-first-touch/)

## 概要

公開されたばかりの Qwen4-35B-A3B を、NVFP4 版と SGLang の開発版で NVIDIA DGX Spark 1 台に載せました。15 課題を 3 回ずつ解かせると、思考なしは 35/45、思考ありは 39〜41/45。入力は 512K トークンまで通り、今回の構成での 1M はメモリ不足でした。

---

*この記事は自動収集システムによって保存されました。*
