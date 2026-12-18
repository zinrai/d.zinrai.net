---
title: "OID を定義している MIB ファイルを特定するツールを作ってみた"
date: 2026-12-03T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 3日目の記事です。

OID やシンボル名を指定すると、それを定義している MIB ファイルのパスを表示するツールを作ってみました。

[zinrai/mib-file-lookup](https://github.com/zinrai/mib-file-lookup)

## なんで作ったのか

[SNMP Exporter](https://github.com/prometheus/snmp_exporter) の generator で使うベンダー MIB を、ひとつのディレクトリにフラットに置いて管理していました。ベンダーごとのディレクトリに整理しようとしたところ、 `generator.yml` に書いている OID が、どの MIB ファイルで定義されているのかを調べる手段がありませんでした。

Net-SNMP の `snmptranslate -Td` を使うと、 OID がどの MIB モジュールで定義されているのかは分かります。

```
$ snmptranslate -M ./mibs -m ALL -IR -Td sysDescr | grep FROM
  -- FROM	SNMPv2-MIB
```

ただし、分かるのはモジュール名までで、ファイルのパスは表示されません。ベンダー MIB はファイル名とモジュール名が一致していないことも多いので、モジュール名を手がかりに MIB ファイルの中身を grep して探すことになります。

```
$ grep -l 'SNMPv2-MIB DEFINITIONS' ./mibs/*
./mibs/SNMPv2-MIB.txt
```

`generator.yml` に書いている OID の数だけこれを繰り返すのは大変です。 Net-SNMP の Perl バインディング (libsnmp-perl) を使えば、 OID からモジュール名を引くところまでは数行で書けるので、 perl でこの2段階をまとめれば簡単に作れるのではないかと思い付き、作りました。

## 使い方

MIB ファイルの読み込みに libsnmp-perl を使うので、インストールしておきます。

```
$ sudo apt-get install libsnmp-perl
```

libsnmp-perl をインストールせずに使えるように、 Docker イメージも用意しています。

OID かシンボル名と、 MIB ファイルを置いているディレクトリを指定します。

```
$ perl mib-file-lookup.pl --oid sysDescr --mib-dir ./mibs
./mibs/SNMPv2-MIB.txt
```

```
$ perl mib-file-lookup.pl --oid 1.3.6.1.2.1.2.2.1.2 --mib-dir ./mibs
./mibs/IF-MIB.txt
```

`generator.yml` に書いている OID をすべて調べれば、 generator に必要な MIB ファイルの一覧が得られます。

```
$ for oid in $(yq '.modules[].walk[]' generator.yml); do
  perl mib-file-lookup.pl --oid "$oid" --mib-dir ./mibs
done | sort -u
```

## MIB の解釈は Net-SNMP に任せる

mib-file-lookup は、 MIB ファイルを自前で解析しません。 OID からモジュール名を引くところは Net-SNMP に任せ、自分で行うのは「そのモジュールを定義しているファイルを探す」ところだけです。

MIB の構文や IMPORTS の依存関係を自分で解析しようとすると、それだけで大きな実装になります。 **SNMP Exporter の generator と同じ Net-SNMP に MIB を解釈させると割り切りました。** generator が読める MIB であれば、 mib-file-lookup でも同じように OID を解決できます。
