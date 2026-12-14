---
title: "mutual TLS の検証に使う CA と証明書をコマンド一発で作るツールを作ってみた"
date: 2026-12-07T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 7日目の記事です。

mutual TLS の検証に使う CA と、その CA で署名したサーバー証明書、クライアント証明書をコマンド一発で作るツールを作ってみました。

[zinrai/ephemeral-ca](https://github.com/zinrai/ephemeral-ca)

## なんで作ったのか

mutual TLS を検証する機会がよくあります。サーバーだけでなくクライアントも証明書を提示して認証し合うので、検証には CA と、その CA で署名したサーバー証明書、クライアント証明書がそろっている必要があります。

これらを openssl の難解なコマンドで手作りしていました。 CA を作り、サーバー証明書とクライアント証明書を1枚ずつ署名するだけでも、次のような作業になります。

```
$ openssl req -x509 -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
    -keyout ca.key -out ca.crt -days 30 -subj "/CN=test CA"

$ openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
    -keyout squid.test.key -out squid.test.csr -subj "/CN=squid.test"
$ openssl x509 -req -in squid.test.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
    -days 1 -out squid.test.crt \
    -extfile <(printf "subjectAltName=DNS:squid.test,DNS:localhost,IP:127.0.0.1\nextendedKeyUsage=serverAuth\n")

$ openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
    -keyout alice.key -out alice.csr -subj "/CN=alice"
$ openssl x509 -req -in alice.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
    -days 1 -out alice.crt -extfile <(printf "extendedKeyUsage=clientAuth\n")
```

検証のたびにこれを手で実行するのが面倒だったので、 mutual TLS の検証に使う CA と証明書をコマンド一発で作れるツールを作りました。

## 使い方

ephemeral-ca がインストールされていることを前提に使い方を説明していきます。

出力先のディレクトリと、サーバー証明書に入れる名前、クライアント証明書の名前を指定します。

```
$ ephemeral-ca -out ./testca -server squid.test,localhost,127.0.0.1 -clients alice,bob
```

`./testca` に CA の証明書と鍵、 `server/` にサーバー証明書、 `clients/` にクライアント証明書が作られます。

同じディレクトリを指定して実行し直すと、作成済みの CA を使ってクライアント証明書を追加できます。

```
$ ephemeral-ca -out ./testca -clients carol
```

詳細は [README](https://github.com/zinrai/ephemeral-ca) を参照してください。

## CA を運用する機能は持たせない

ephemeral-ca には、証明書の失効や CRL の公開、発行した証明書を削除する機能がありません。発行した証明書の有効期限も、既定では24時間です。

失効や削除まで扱うと、それは CA を運用するためのツールになります。 **使い捨ての検証用に割り切り、 CA を運用する機能は持たせませんでした。** 期限が切れたら、同じコマンドを実行し直して作り直します。
