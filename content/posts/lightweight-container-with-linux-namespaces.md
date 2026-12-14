---
title: "Linux の namespace でコンテナを自作してみた"
date: 2026-12-14T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 14日目の記事です。

Linux の namespace を使って、 debootstrap などで用意した rootfs からコンテナを作って動かすツールを作ってみました。

[zinrai/procshed](https://github.com/zinrai/procshed)

## なんで作ったのか

2015年に、シェルスクリプトでコンテナを実現している [MINCS](https://github.com/mhiramat/mincs) (Mini Container Shellscripts) を目にしてから、自分でもコンテナを自作してみたいという気持ちがずっとありました。

Docker ほどしっかり隔離されていなくても、検証に使うくらいなら十分だろうというくらいのコンテナを目指して作ってみました。 PID、 Mount、 UTS、 IPC、 Net の namespace を分けています。

## 使い方

コンテナの元になる rootfs を debootstrap で用意してあることを前提に使い方を説明していきます。コンテナをつなぐブリッジは、別に作った [netshed](https://github.com/zinrai/netshed) で用意しておきます。

コンテナを YAML で宣言します。

```yaml
containers:
  web:
    rootfs: /var/local/procshed/rootfs/bookworm
    networks:
      - bridge: vm0
        address: 10.0.1.1/24
```

コンテナを作成して起動し、中でコマンドを実行します。

```
$ sudo procshed create -config procshed.yaml
$ sudo procshed start -config procshed.yaml
$ sudo procshed exec web /bin/bash
```

`create` は rootfs をコンテナごとにコピーするので、コンテナの中での変更は停止して起動し直しても残ります。

詳細は [README](https://github.com/zinrai/procshed) を参照してください。

## 隔離は検証に使える程度

procshed は namespace でプロセスやファイルシステム、ネットワークを分けるだけです。 capability の削減や seccomp、 user namespace、 cgroup によるリソースの制限は行いません。コンテナの中の root は、ホストの root と同じです。

**悪意のあるプロセスや信頼できないコードから守ることは目指さず、手元での検証に使える程度の隔離と割り切りました。** どこまで隔離していて、どこからしていないかは、 Docker との比較も含めて [DESIGN.md](https://github.com/zinrai/procshed/blob/main/DESIGN.md) にまとめています。
