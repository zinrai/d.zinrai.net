---
title: "live-build の lb config をよく使う設定で組み立てるツールを作ってみた"
date: 2026-12-16T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 16日目の記事です。

Debian の live image を作る live-build の `lb config` を、よく使うパラメータを既定値にして実行し、よく使う設定はコマンドラインオプションから渡せるようにしたツールを作ってみました。

[zinrai/deblive-config](https://github.com/zinrai/deblive-config)

## なんで作ったのか

live-build では、まず `lb config` で設定を作り、 `lb build` でイメージを作ります。この `lb config` のコマンドラインを組み立てるのが面倒でした。例えば sid の amd64 向けに ISO イメージを作るなら、次のようになります。

```
$ lb config --distribution sid --architecture amd64 --binary-images iso-hybrid --archive-areas main --apt-indices true --mirror-bootstrap http://httpredir.debian.org/debian --mirror-binary http://httpredir.debian.org/debian
```

さらに、追加でインストールするパッケージは `config/package-lists/` にリストのファイルを置き、手元の `.deb` は `config/packages.chroot/` に置く、といった具合に、設定によってはファイルを決まった場所に用意する必要があります。

そこで、よく使うパラメータは既定値にして、よく使う設定はコマンドラインオプションから渡すだけで済むようにしました。

## 使い方

live-build がインストールされていて、 deblive-config のリポジトリを clone してあることを前提に使い方を説明していきます。

空のディレクトリで、追加するパッケージを指定して deblive-config を実行します。

```
$ mkdir live && cd live
$ /path/to/deblive-config.py --install-packages "vim,git"
```

前の節の `lb config` のコマンドラインが組み立てられて実行され、指定したパッケージのリストが `config/package-lists/` に置かれます。あとは `lb build` でイメージを作ります。

```
$ sudo lb build
```

詳細は [README](https://github.com/zinrai/deblive-config) を参照してください。

## lb config のオプションをすべては扱わない

deblive-config が既定値を持つのは、 `--distribution` や `--architecture` など、よく使う一部のオプションだけです。それ以外の `lb config` のオプションは、 deblive-config では解釈せずにそのまま `lb config` に渡します。

lb config のオプションをすべて deblive-config で扱うことはせず、よく使うものにだけ既定値を持たせて、それ以外は lb config にそのまま渡すと割り切りました。
