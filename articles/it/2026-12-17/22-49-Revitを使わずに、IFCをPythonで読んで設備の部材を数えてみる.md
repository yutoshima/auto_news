---
title: "Revitを使わずに、IFCをPythonで読んで設備の部材を数えてみる"
source: "Zenn"
category: "it"
published: 2026-12-17T22:49:35
url: https://zenn.dev/hitomi_mep/articles/ifc-python-mep-quantity
---

# Revitを使わずに、IFCをPythonで読んで設備の部材を数えてみる

## メタデータ

- **情報源**: Zenn
- **カテゴリ**: it
- **公開日時**: 2026年12月17日 22:49
- **URL**: [https://zenn.dev/hitomi_mep/articles/ifc-python-mep-quantity](https://zenn.dev/hitomi_mep/articles/ifc-python-mep-quantity)

## 概要

建築設備の設計をしています。積算では、ダクトや配管の長さ、吹出口やバルブの個数を図面から拾います。最近はBIMで設計する案件も増えてきて、「モデルがあるなら数量はそこから出せないのかな」と思うようになりました。 ただ、私はRevitを使ったことがありません。普段の作図はAutoCADです。そこで私は、BIMの共通フォーマットであるIFCなら、Revitがなくても中身を読めるのでは？と考えて試してみました。この記事では、PythonのIfcOpenShellでIFCを開き、設備の部材を系統・種類ごとに数えて、ダクトと配管の長さをCSVに出すところまでを書きます。 IFCは、建物の部材を「ク...

---

*この記事は自動収集システムによって保存されました。*
