---
title: "踏み台サーバーの先にあるサーバーと ssh と tar でファイルをやり取りするツールを作ってみた"
date: 2026-12-06T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 6日目の記事です。

踏み台サーバーを経由しないとログインできないサーバーとの間で、 ssh と tar を使ってファイルをアップロード、ダウンロードするツールを作ってみました。

[zinrai/hopcp](https://github.com/zinrai/hopcp)

## なんで作ったのか

踏み台サーバーを経由しないと SSH でログインできず、 ProxyJump が禁止されているサーバーインフラが身近にありました。 ProxyJump は踏み台サーバーから先へ TCP フォワーディングを張る仕組みなので、踏み台サーバーの sshd で `AllowTcpForwarding no` などが設定されていると使えません。

この構成で、踏み台サーバーの先にあるサーバーにファイルをアップロードしたり、そこからファイルをダウンロードしたりするにはどうすればよいか考えました。

どこで目にしたのかは覚えていないのですが、 ssh と tar を組み合わせてストリームでファイルを送る方法が自分の記憶にあり、調べてみると、 tar の出力をパイプで別の tar に渡してコピーする方法は [FreeBSD の tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1) にも昔からのやり方として載っていました。

```
cd srcdir ; tar -cf - . | (cd destdir ; tar -xpf -)
```

これを ssh 越しに、さらに踏み台サーバーを経由して行えばよいと考えました。踏み台サーバーの上で2本目の ssh をコマンドとして実行し、その標準入出力に tar を流します。 TCP フォワーディングは使わないので、 ProxyJump が禁止されていても動きます。

```
$ tar cf - ./report.tar.gz | ssh -A alice@gw.example.com "ssh 192.0.2.10 tar xpf - -C /home/alice"
```

踏み台サーバーにはファイルを書き込まず、 tar もアップロード、ダウンロードする両端にあれば足ります。これを scp と同じ書き方で使えるようにしたのが hopcp です。

## 使い方

踏み台サーバーへのログインに使うコマンドを、環境変数 `HOPCP_VIA` に設定します。2本目の ssh は踏み台サーバーの上で実行されるので、ここでは `-A` でエージェントを転送しています。

```
$ export HOPCP_VIA="ssh -A alice@gw.example.com"
```

あとは scp と同じように、リモート側を `host:path` で指定します。

```
$ hopcp ./report.tar.gz 192.0.2.10:/home/alice
$ hopcp 192.0.2.10:/var/log/syslog ./
```

詳細は [README](https://github.com/zinrai/hopcp) を参照してください。

## パスはクォートせずに拒否する

リモート側のパスは、踏み台サーバーとその先のサーバーで2回シェルを通ります。2段階のシェルに対して正しくクォートするのは間違えやすいので、 **シェルの構文になり得る文字を含むリモート側のパスは、クォートせずに拒否すると割り切りました。** スペースを含むパスも受け付けません。使える文字は [README](https://github.com/zinrai/hopcp) を参照してください。

ローカル側のパスはシェルを通らないので、この制限はありません。
