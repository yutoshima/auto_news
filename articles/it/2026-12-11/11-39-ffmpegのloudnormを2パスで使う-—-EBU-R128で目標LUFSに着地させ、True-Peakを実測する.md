---
title: "ffmpegのloudnormを2パスで使う — EBU R128で目標LUFSに着地させ、True Peakを実測する"
source: "Qiita (Python)"
category: "it"
published: 2026-12-11T11:39:59
url: https://qiita.com/pocketkitdev/items/f68bbbbd8b9962e398ba
---

# ffmpegのloudnormを2パスで使う — EBU R128で目標LUFSに着地させ、True Peakを実測する

## メタデータ

- **情報源**: Qiita (Python)
- **カテゴリ**: it
- **公開日時**: 2026年12月11日 11:39
- **URL**: [https://qiita.com/pocketkitdev/items/f68bbbbd8b9962e398ba](https://qiita.com/pocketkitdev/items/f68bbbbd8b9962e398ba)

## 概要

動画やポッドキャストを書き出したあと、「他の動画より小さい」「アップロードしたら音量が下がった」「マスターのリミットランプが一瞬光った」ということが起きます。原因はたいてい、プラットフォーム側のラウドネス正規化と、書き出し側の「全体を+3dB」という雑な調整の組み合わせです...

---

*この記事は自動収集システムによって保存されました。*
