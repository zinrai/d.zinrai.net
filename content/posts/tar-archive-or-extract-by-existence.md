---
title: "tar のオプションを覚えなくてもアーカイブの作成と展開ができるツールを作ってみた"
date: 2026-12-12T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 12日目の記事です。

ファイル名を1つ渡すだけで、 tar でアーカイブを作ったり展開したりしてくれるツールを作ってみました。

[zinrai/tarbit](https://github.com/zinrai/tarbit)

## なんで作ったのか

tar のコマンドラインが、いつまで経っても記憶に定着しません。

```
$ tar czf output.tar.gz output
$ mkdir archive && tar xzf archive.tar.gz -C archive
```

作るときは `c`、展開するときは `x`、 gzip なら `z`、 bzip2 なら `j`、 xz なら `J` と、組み合わせを毎回ググっていたので、よしなに tar でアーカイブを作ったり展開したりしてくれるツールを作りました。

## 使い方

tarbit がインストールされていることを前提に使い方を説明していきます。

アーカイブのファイル名を1つ渡します。 `output` ディレクトリがあれば、 `output.tar.gz` を作ります。

```
$ tarbit output.tar.gz
Command: (cd /home/user/work && tar cfz output.tar.gz output)
```

`archive.tar.gz` があれば、 `archive` ディレクトリを作ってその中に展開します。

```
$ tarbit archive.tar.gz
Command: (cd /home/user/work/archive && tar xfz /home/user/work/archive.tar.gz)
```

実行した tar のコマンドラインも表示されます。圧縮の形式は拡張子 (`.tar.gz`、 `.tar.bz2`、 `.tar.xz` など) で判断します。

詳細は [README](https://github.com/zinrai/tarbit) を参照してください。

## 作るか展開するかはファイルがあるかで決める

tarbit には、作るのか展開するのかを指定するオプションがありません。渡したファイル名のアーカイブがあれば展開し、拡張子を除いた名前のディレクトリがあればアーカイブを作ります。

**tar のオプションを覚えられないから作ったツールなので、 tarbit 自身にもオプションを持たせず、ファイルがあるかどうかで作るか展開するかを決めると割り切りました。** アーカイブとディレクトリの両方があるときは、どちらかを推測せずにエラーで止まります。
