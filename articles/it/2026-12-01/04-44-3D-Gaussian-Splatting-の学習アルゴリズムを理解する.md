---
title: "3D Gaussian Splatting の学習アルゴリズムを理解する"
source: "Zenn"
category: "it"
published: 2026-12-01T04:44:01
url: https://zenn.dev/abist_inno/articles/f37b3e90678e05
---

# 3D Gaussian Splatting の学習アルゴリズムを理解する

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月01日 04:44
- **URL**: [https://zenn.dev/abist_inno/articles/f37b3e90678e05](https://zenn.dev/abist_inno/articles/f37b3e90678e05)

## 概要

今回、Rust と wgpu を使用して、複数の撮影画像から 3DGS データを生成するアプリケーションを開発しました。 以前の記事3D Gaussian Splatting ビューワを作るでは、学習済みの Gaussian を読み込み、描画するまでの仕組みを解説しました。 この記事では、今回開発したアプリケーションをもとに、3D Gaussian Splatting（3DGS）の学習アルゴリズムについて解説します。 ソースコードは以下のリポジトリで公開しています。 今回開発したアプリケーションでは、COLMAP データと撮影画像を入力として、Gaussian の学習から PLY ファイ...

---

*この記事は自動収集システムによって保存されました。*
