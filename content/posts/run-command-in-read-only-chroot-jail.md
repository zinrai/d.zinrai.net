---
title: "ホストのディレクトリを読み取り専用で見せる chroot jail でコマンドを実行するツールを作ってみた"
date: 2026-12-17T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 17日目の記事です。

ホストのシステムディレクトリを読み取り専用で bind mount して chroot jail を組み立て、その中でコマンドを実行するツールを作ってみました。

[zinrai/chroot-jailer](https://github.com/zinrai/chroot-jailer)

## なんで作ったのか

[kazuho/jailing](https://github.com/kazuho/jailing) を見て、 Go で作ってみたくなったので作ってみました。

jailing は、ホストのシステムディレクトリを読み取り専用で見せる chroot jail を組み立てて、その中でコマンドを実行する Perl のスクリプトです。 chroot-jailer の設計も jailing にならっています。

## 使い方

chroot-jailer がインストールされていることを前提に使い方を説明していきます。

jail のディレクトリを指定して、中で実行するコマンドを渡します。 jail がなければ作ってから、コマンドを実行します。

```
$ sudo chroot-jailer run --root /var/lib/jail/example /bin/sh
```

jail の中では、 `/usr/bin` などのシステムディレクトリは読み取り専用で、 ホストの `/home` や `/var`、 `/usr/local` のようにユーザーのデータが置かれがちなディレクトリの中身は見えません。見せたいディレクトリは、 `--bind` (読み書き) や `--robind` (読み取り専用) で渡します。

使い終わったら、 bind mount を外します。

```
$ sudo chroot-jailer umount --root /var/lib/jail/example
```

詳細は [README](https://github.com/zinrai/chroot-jailer) を参照してください。

## 隔離ではなく制限

chroot-jailer は namespace も cgroup も使いません。 jail の中のコマンドも、ホストのプロセスやネットワークをそのまま共有します。変わるのは、コマンドから読めるものと書き込める場所だけです。

コンテナのように隔離することは目指さず、コマンドが読み書きできる範囲を制限するところまでで、悪意のあるコードを閉じ込めるためのものではありません。
