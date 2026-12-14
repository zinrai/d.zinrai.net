---
title: "Docker コンテナからの通信を1つの IP アドレスに絞るツールを作ってみた"
date: 2026-12-08T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 8日目の記事です。

起動している Docker コンテナから外への通信を、指定した1つの IP アドレスにだけ絞るツールを作ってみました。

[zinrai/egress-pin](https://github.com/zinrai/egress-pin)

## なんで作ったのか

起動した Docker コンテナから、特定の対象にしかアクセスできないようにしたい状況がありました。

コンテナの中で nftables を設定するには、コンテナに `CAP_NET_ADMIN` を付与する必要があります。

```
$ docker run --cap-add NET_ADMIN ...
```

capability を付与すると、コンテナの中で root を奪取されたときに、 nftables を好きなように操作されてしまいます。アクセスを絞るためのルールを、絞られる側が外せてしまうことになります。

また、サーバーで動かすプログラムなので、コンテナの停止と連動してルールも削除されるようにしたいと考えました。コンテナに capability を付与せずに通信を絞ることと、コンテナの停止と連動してルールが消えること、この2つがやりたくて作りました。

コンテナはそれぞれ Linux の network namespace を持っていて、 nftables のルールセットも network namespace ごとにあります。ホストからコンテナの network namespace に入ってルールを書き込めば、コンテナに capability を付与する必要はありません。書き込んだルールは network namespace と一緒に、コンテナの停止とともに消えます。

## 使い方

egress-pin がインストールされていることを前提に使い方を説明していきます。

コンテナのプロセスの PID と、通信を許可する IP アドレスを指定します。

```
$ docker run -d --name app ...
$ sudo egress-pin --pid "$(docker inspect -f '{{.State.Pid}}' app)" --ip 10.0.0.12
```

これ以降、コンテナから外への通信は、ループバック、外から受けた接続への応答、 `10.0.0.12` への通信を除いて破棄されます。

詳細は [README](https://github.com/zinrai/egress-pin) を参照してください。

## 常駐しない

egress-pin はルールを書き込んだら終了します。常駐してコンテナの起動を見張ることはしません。

コンテナを再起動すると新しい network namespace が作られ、そこにはルールがありません。 **常駐せず、1回実行したら終わりと割り切りました。** コンテナを起動するたびに egress-pin を実行し、 egress-pin が失敗したらコンテナの起動も失敗として扱うようにして、ルールのないコンテナが動き続けないようにします。
