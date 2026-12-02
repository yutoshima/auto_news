---
title: "Amazon EBS がサポートした multi-AZ ボリュームの書き込み遅延（QD1）を、AZ ペアを変えて測ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-02T12:40:15
url: https://dev.classmethod.jp/articles/ebs-multi-az-volumes-az-pair-latency/
---

# Amazon EBS がサポートした multi-AZ ボリュームの書き込み遅延（QD1）を、AZ ペアを変えて測ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月02日 12:40
- **URL**: [https://dev.classmethod.jp/articles/ebs-multi-az-volumes-az-pair-latency/](https://dev.classmethod.jp/articles/ebs-multi-az-volumes-az-pair-latency/)

## 概要

gp3 と io2 の multi-AZ ボリュームの性能を fio で測定しました。io2 の multi-AZ ボリュームは、QD1 の IOPS が通常のボリュームの 2562〜3069 から 517〜1016 に低下しました。ネットワーク遅延が大きい AZ の組み合わせでは、書き込み遅延の増加幅がありました。

---

*この記事は自動収集システムによって保存されました。*
