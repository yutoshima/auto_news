---
title: "ブラウザはHTMLをどうやって画面に出すのか、Chromeの静止ページでレンダリングの流れとスレッドを覗いてみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-20T08:44:57
url: https://dev.classmethod.jp/articles/hasuto-chrome-static-page-rendering-pipeline/
---

# ブラウザはHTMLをどうやって画面に出すのか、Chromeの静止ページでレンダリングの流れとスレッドを覗いてみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月20日 08:44
- **URL**: [https://dev.classmethod.jp/articles/hasuto-chrome-static-page-rendering-pipeline/](https://dev.classmethod.jp/articles/hasuto-chrome-static-page-rendering-pipeline/)

## 概要

Chromeで静止ページが画面に出るまでを、RenderingNGの解説で整理し、トレースで確かめました。ラスタと描画はGPUプロセスで動いていた一方、文書でCompositor threadの仕事とされるLayerizeは、main threadでCommitより前に出ていました。

---

*この記事は自動収集システムによって保存されました。*
