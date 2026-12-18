---
title: "規約に沿ってネットワーク図を作図するツールを作ってみた"
date: 2026-12-19T03:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 19日目の記事です。

YAML でネットワークの構成を書くと、規約に沿っているかを確かめたうえで、 SVG のネットワーク図を描くツールを作ってみました。

[zinrai/netfig](https://github.com/zinrai/netfig)

## なんで作ったのか

OSS にてネットワーク図を描けそうなツールの選択肢はいろいろありますが、作図の自由度が高く、後から読む人が描いた人の意図を読み解く必要があるなと感じています。ネットワーク図も、ソースコードと同じように、描くのにかかる時間よりもずっと長く読まれ、手を入れられ続けるものだと考えています。そこで、後から読む人が理解しやすく、手を入れ続けても図の一貫性が保てるように、ネットワーク図の描き方に規約を持ち込んで作図させるツールを作ってみました。規約には [ネットワーク図の描き方入門](https://bookplus.nikkei.com/atcl/catalog/25/11/21/02321/) を使いました。

## 使い方

まず凡例 (`legend`) で、役割ごとにどの図形で描くかを決めます。次に、縦の位置を役割ごとの帯 (`bands`) で、横の位置を場所 (`locations`) で決め、そのうえでノードとリンクを書きます。

```yaml
legend:
  symbols:
    firewall: { shape: rect }
    switch:   { shape: rect }
    host:     { shape: ellipse }

layout:
  bands:
    - name: edge
      roles: [firewall]
    - name: core
      roles: [switch]
    - name: access
      roles: [host]
  locations:
    site: "0"

nodes:
  - { id: fw, role: firewall, location: site }
  - { id: sw, role: switch,   location: site }
  - { id: pc, role: host,     location: site }

links:
  - { from: fw, to: sw }
  - { from: sw, to: pc, label: lan }
```

YAML を渡すと、 SVG が標準出力に出ます。

```
$ netfig topology.yaml > diagram.svg
```

![netfig で描いたネットワーク図](../../imgs/draw-network-diagrams-by-the-rules/diagram.svg)

詳細は [README](https://github.com/zinrai/netfig) を参照してください。

## 書く人の自由を減らす

netfig では、ノードを好きな位置に置くことはできません。凡例にない役割のノードは描けず、線の種類は3つまでで、破線や点線には意味を書いておく必要があります。違反していれば、警告ではなくエラーで止まります。例えば、意味を書かずに破線の種類を凡例に足すと、次のように止まります。

```
$ netfig topology.yaml > diagram.svg
netfig: validate legend: legend.line_kinds[planned] is non-solid but has no meaning; non-solid lines must declare a meaning
```

書く人の手間は増えますが、その代わり、読む人は凡例を見れば図の形や線の意味を読み取ることができると考えています。

ただ、作図ツールを作ってはみたものの、 [Claude Code で構成図を自動生成・自動更新する](https://techblog.zozo.com/entry/architecture-diagram-with-claude-code) のように、図を AI に描かせる流れを感じます。
