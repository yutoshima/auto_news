---
title: "M5StickS3 と MQTT とラズパイで、工場設備の稼働監視を作ってみた"
source: "DevelopersIO"
category: "it"
published: 2026-12-10T08:15:03
url: https://dev.classmethod.jp/articles/hasuto-m5sticks3-mqtt-raspberrypi-equipment-monitoring/
---

# M5StickS3 と MQTT とラズパイで、工場設備の稼働監視を作ってみた

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月10日 08:15
- **URL**: [https://dev.classmethod.jp/articles/hasuto-m5sticks3-mqtt-raspberrypi-equipment-monitoring/](https://dev.classmethod.jp/articles/hasuto-m5sticks3-mqtt-raspberrypi-equipment-monitoring/)

## 概要

M5StickS3 で揺れを測って稼働・停止を判定し、MQTT でラズパイに集めて SQLite に記録する仕組みを、閉じたネットワークで作りました。卓上コンベアで 2 時間動かして、切り替わりの記録の漏れと遅れを確かめた結果も載せています。

---

*この記事は自動収集システムによって保存されました。*
