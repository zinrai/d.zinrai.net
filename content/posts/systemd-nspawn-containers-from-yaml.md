---
title: "systemd-nspawn のコンテナとネットワークを YAML で宣言して作るツールを作ってみた"
date: 2026-12-04T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 4日目の記事です。

systemd-nspawn のコンテナと、それらをつなぐブリッジを YAML ファイルで宣言しておき、作成から起動、停止、削除までをまとめて行うツールを作ってみました。

[zinrai/decnspawn](https://github.com/zinrai/decnspawn)

## なんで作ったのか

systemd-creds を使ってサーバー上で機密情報を管理する方法を検証したくなりました。確かめたかったのは systemd-creds 単体の動作ではなく、複数台のサーバーが連携するシステムの中で、エッジのサーバーが持つ機密情報を systemd-creds で管理する構成でした。そのために複数台のサーバーを用意する必要があり、 systemd-nspawn のコンテナを使おうと思い立ちました。

ところが systemd-nspawn のコンテナをネットワークにつなぐには、 `.nspawn` ファイル、ホストの systemd-networkd、コンテナの中の systemd-networkd と、何か所にも設定を書く必要があります。コンテナ1台をブリッジにつなぐだけでも、次のような作業になります。

```
$ sudo machinectl clone trixie web1
$ sudo tee /etc/systemd/nspawn/web1.nspawn <<'EOF'
[Exec]
Boot=yes

[Network]
Private=yes
VirtualEthernet=no
VirtualEthernetExtra=ve-web1-0:eth0
EOF
$ sudo tee /etc/systemd/network/50-br0.netdev <<'EOF'
[NetDev]
Name=br0
Kind=bridge
EOF
$ sudo tee /etc/systemd/network/50-br0.network <<'EOF'
[Match]
Name=br0

[Network]
Address=192.168.100.1/24
ConfigureWithoutCarrier=yes
EOF
$ sudo tee /etc/systemd/network/50-ve-web1-0.network <<'EOF'
[Match]
Name=ve-web1-0

[Network]
Bridge=br0
EOF
$ sudo tee /var/lib/machines/web1/etc/systemd/network/50-eth0.network <<'EOF'
[Match]
Name=eth0

[Network]
Address=192.168.100.10/24
EOF
$ sudo networkctl reload
$ sudo machinectl start web1
```

ファイル名の先頭を `50-` にしているのは、 systemd に同梱されている `80-container-ve.network` より先にマッチさせるためです。これがないと、コンテナのインターフェースで DHCP サーバーが動いてしまいます。

これをコンテナの台数分、チマチマと繰り返すことになります。手でコマンドを叩くにしても、書き捨てのスクリプトでセットアップするにしても、再現性がありません。どのコンテナをどのブリッジにつなぐかを YAML で宣言しておけば、よしなに systemd-nspawn のコンテナを作成、起動、停止してくれるツールが欲しくなり、作りました。

## 使い方

decnspawn がインストールされていて、コンテナの元になる rootfs を `/var/lib/machines/trixie` に用意してあることを前提に使い方を説明していきます。 rootfs の作り方は [README](https://github.com/zinrai/decnspawn) を参照してください。

ブリッジとコンテナを YAML ファイルで宣言します。ここでは、外に出られる `br0` と、コンテナ同士だけがつながる `internal0` を用意し、 `web1` を両方に、 `db1` を `internal0` だけにつないでいます。

```yaml
networks:
  - name: br0
    address: 192.168.100.1/24
    masquerade: true
  - name: internal0
    address: 192.168.200.1/24

containers:
  - name: web1
    base: trixie
    networks:
      - bridge: br0
        ipv4_address: 192.168.100.10/24
        ipv4_gateway: 192.168.100.1
      - bridge: internal0
        ipv4_address: 192.168.200.10/24

  - name: db1
    base: trixie
    networks:
      - bridge: internal0
        ipv4_address: 192.168.200.20/24
```

コンテナとブリッジを作成して、起動します。

```
$ sudo decnspawn create -f containers.yaml
$ sudo decnspawn start -f containers.yaml
```

起動したコンテナには `machinectl` でログインできます。

```
$ sudo machinectl shell web1
```

検証が終わったら、停止してから削除します。

```
$ sudo decnspawn stop -f containers.yaml
$ sudo decnspawn destroy -f containers.yaml
```

宣言できる項目や生成されるファイルの詳細は [README](https://github.com/zinrai/decnspawn) を参照してください。

## コンテナの中は作らない

decnspawn が作るのは、コンテナの rootfs と、コンテナをつなぐネットワークまでです。コンテナの中のユーザーやパッケージ、サービスの設定は行いません。

コンテナの中まで YAML で宣言できるようにすると、それは構成管理ツールを作り直すことになります。 **decnspawn はコンテナという箱と、箱同士をつなぐネットワークを用意するところまでと割り切りました。** コンテナの中は、作成したコンテナに対して Ansible などの構成管理ツールを実行して作ります。

同じ理由で、コンテナの元になる rootfs も decnspawn では作りません。 debootstrap などで手で用意しておき、 decnspawn はそれを `machinectl clone` で複製するだけです。元の rootfs を変更したり削除したりすることはありません。
