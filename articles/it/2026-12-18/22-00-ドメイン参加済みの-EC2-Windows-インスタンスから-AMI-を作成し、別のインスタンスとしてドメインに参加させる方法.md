---
title: "ドメイン参加済みの EC2 Windows インスタンスから AMI を作成し、別のインスタンスとしてドメインに参加させる方法"
source: "DevelopersIO"
category: "it"
published: 2026-12-18T22:00:06
url: https://dev.classmethod.jp/articles/ec2-windows-domain-joined-ami-clone-sysprep/
---

# ドメイン参加済みの EC2 Windows インスタンスから AMI を作成し、別のインスタンスとしてドメインに参加させる方法

## メタデータ

- **情報源**: DevelopersIO
- **カテゴリ**: it
- **公開日時**: 2026年12月18日 22:00
- **URL**: [https://dev.classmethod.jp/articles/ec2-windows-domain-joined-ami-clone-sysprep/](https://dev.classmethod.jp/articles/ec2-windows-domain-joined-ami-clone-sysprep/)

## 概要

ドメイン参加済みの EC2 Windows インスタンスを AMI から複製すると、元のインスタンスと AD 上で競合します。
この記事では、隔離用のセキュリティグループでドメインから外し、Sysprep を実行してから別名でドメインに参加させることで、元のインスタンスに影響を与えずに複製する手順を紹介します。

---

*この記事は自動収集システムによって保存されました。*
