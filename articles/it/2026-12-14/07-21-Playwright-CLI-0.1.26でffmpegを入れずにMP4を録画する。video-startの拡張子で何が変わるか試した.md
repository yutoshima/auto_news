---
title: "Playwright CLI 0.1.26でffmpegを入れずにMP4を録画する。video-startの拡張子で何が変わるか試した"
source: "DevelopersIO"
category: "it"
published: 2026-12-14T07:21:44
url: https://dev.classmethod.jp/articles/playwright-cli-mp4-video-without-ffmpeg/
---

# Playwright CLI 0.1.26でffmpegを入れずにMP4を録画する。video-startの拡張子で何が変わるか試した

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月14日 07:21
- **URL**: [https://dev.classmethod.jp/articles/playwright-cli-mp4-video-without-ffmpeg/](https://dev.classmethod.jp/articles/playwright-cli-mp4-video-without-ffmpeg/)

## 概要

Playwright CLI 0.1.26から、video-startで.mp4を指定するとChromium内蔵のエンコーダーでAV1のMP4を録画でき、ffmpegが要りません。ffmpegのない環境で0.1.25と比べ、録画したファイルの中身と再生できる場所を確かめました。

---

*この記事は自動収集システムによって保存されました。*
