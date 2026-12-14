---
title: "開発端末のホストと VM の間でファイルをやり取りするため WebDAV サーバーを作ってみた"
date: 2026-12-15T00:32:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 15日目の記事です。

開発端末のホストと、その上で動かしている VM の間でファイルをやり取りするために、ディレクトリを WebDAV で公開するだけの小さな WebDAV サーバーを作ってみました。

[zinrai/devdav](https://github.com/zinrai/devdav)

## なんで作ったのか

会社では Windows を強いられていて、 Hyper-V 上の Debian GNU/Linux sid で生活しています。

Hyper-V 上の Debian と、ホストの Windows の間でファイルをどうやり取りするかを考えたとき、 Debian に Samba をセットアップしてメンテナンスするのは死ぬほど面倒臭いと思いました。

そこで考えたのが、次の組み合わせです。

1. Windows 上で WebDAV サーバーを起動する
2. Windows から Debian に ssh で接続し、リモートフォワードで Debian 側の 127.0.0.1:8080 を Windows の WebDAV サーバーにつなぐ
3. Debian 側で rclone を使い、 WebDAV をディレクトリにマウントする

![Windows と Debian の間でファイルをやり取りする仕組み](../../imgs/share-files-between-host-and-vm-with-webdav/devdav-architecture.svg)

Debian の rclone が 127.0.0.1:8080 にアクセスすると、 ssh のトンネルを通って Windows の WebDAV サーバーに届きます。ファイルは Windows 側にだけ置かれ、 Debian からはマウントしたディレクトリ越しに読み書きします。速くはありませんが、これで Windows と Debian の間でファイルをやり取りする仕組みが実現できると考えました。

この組み合わせのうち、 Windows 上で動かす WebDAV サーバーの部分として devdav を作りました。

## 使い方

Windows に devdav と OpenSSH のクライアントが、 Debian に rclone がインストールされていることを前提に使い方を説明していきます。

Windows で、共有するディレクトリを指定して devdav を起動します。待ち受けるアドレスは、既定で `127.0.0.1:8080` です。

```
PS> devdav -dir $env:USERPROFILE\share
```

別の PowerShell から、 Debian にリモートフォワード付きで ssh 接続します。

```
PS> ssh -R 8080:127.0.0.1:8080 debian
```

Debian 側で、 rclone で WebDAV をマウントします。

```
$ rclone config create devdav webdav url=http://127.0.0.1:8080 vendor=other
$ mkdir -p ~/devdav
$ rclone mount devdav: ~/devdav --daemon --vfs-cache-mode writes
```

これで、 Debian の `~/devdav` から Windows の共有したディレクトリを読み書きできます。

詳細は [README](https://github.com/zinrai/devdav) を参照してください。

## 認証も TLS も持たせない

devdav には、認証も TLS も、アクセス制御もありません。ディレクトリを WebDAV で公開するだけです。

**devdav は 127.0.0.1 で待ち受け、外からは ssh のトンネル越しにだけ使うと割り切りました。** ネットワークに向けて公開するのではなく、ssh でつないだ自分の Debian からだけ使うので、認証や暗号化は ssh に任せています。
