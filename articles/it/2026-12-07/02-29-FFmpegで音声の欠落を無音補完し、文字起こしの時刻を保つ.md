---
title: "FFmpegで音声の欠落を無音補完し、文字起こしの時刻を保つ"
source: "Qiita (Python)"
category: "it"
published: 2026-12-07T02:29:03
url: https://qiita.com/hironakamura_ai/items/19c98c7b07f409bdeff0
---

# FFmpegで音声の欠落を無音補完し、文字起こしの時刻を保つ

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月07日 02:29
- **URL**: [https://qiita.com/hironakamura_ai/items/19c98c7b07f409bdeff0](https://qiita.com/hironakamura_ai/items/19c98c7b07f409bdeff0)

## 概要

文字起こしの結果を元動画に重ねるなら、音声の欠落はWAVに書き出す前に無音で埋めておく。FFmpegで途中の1秒を抜いた音声を作って変換したら、後半の音がきっちり1秒前に詰まった。WAVを作った後で同じ補正をかけても、その1秒は戻らなかった。
手元では最初、変換後の長さだけ...

---

*この記事は自動収集システムによって保存されました。*
