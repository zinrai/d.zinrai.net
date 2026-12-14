---
title: "Hyper-V の NAT ネットワークを JSON で宣言的に構築するツールを作ってみた"
date: 2026-12-01T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 1日目の記事です。

Hyper-V の NAT ネットワークを JSON ファイルで定義して、コマンド一発で構築できるツールを作ってみました。

[zinrai/hynat-craft](https://github.com/zinrai/hynat-craft)

## なんで作ったのか

会社では開発端末として Windows が提供されています。一方で、私はデスクトップ環境として Debian GNU/Linux sid を20年ほど愛用しており、開発端末でも使い慣れた sid の環境で作業したいと考え、 Hyper-V 上で Debian GNU/Linux sid を動かすことにしました。

VirtualBox であれば NAT ネットワークは GUI でポチポチするだけで用意できますが、 Hyper-V では GUI から NAT ネットワークを作成できず、 PowerShell で次のようなコマンドをいくつも実行する必要があります。

```
PS> New-VMSwitch -Name 'DevNetworkSwitch' -SwitchType Internal
PS> Get-NetAdapter -Name 'vEthernet (DevNetworkSwitch)'
PS> New-NetIPAddress -InterfaceIndex 12 -IPAddress '192.168.100.1' -PrefixLength 24
PS> New-NetNat -Name 'DevNetworkNAT' -InternalIPInterfaceAddressPrefix '192.168.100.0/24'
PS> Add-NetNatStaticMapping -NatName 'DevNetworkNAT' -Protocol TCP -ExternalIPAddress '0.0.0.0' -ExternalPort 2222 -InternalIPAddress '192.168.100.10' -InternalPort 22
```

仮想スイッチを作り、ホスト側にできたネットワークアダプタにゲートウェイの IP アドレスを付け、そのサブネットを NAT し、必要ならポートフォワーディングのルールを足す、という流れです。これらのコマンドでどのようなネットワークができるのかは、 [README](https://github.com/zinrai/hynat-craft) に図でまとめています。

ネットワーク構成を変えたいときや作り直したいときにも、これらのコマンドを順番を気にしながら実行し直さなければならずストレスフルだったので、あるべきネットワークの状態を JSON で定義し、コマンド一発で構築できるようにしたくて作りました。

## 使い方

Hyper-V が有効になっている Windows 10/11 Pro または Windows Server で、管理者権限の PowerShell から実行します。

作成したい NAT ネットワークを JSON ファイルで定義します。

```json
{
  "action": "apply",
  "network": {
    "name": "DevNetwork",
    "subnet": "192.168.100.0/24"
  },
  "portForwarding": [
    {
      "name": "ssh",
      "protocol": "TCP",
      "externalPort": 2222,
      "internalIP": "192.168.100.10",
      "internalPort": 22
    }
  ],
  "vms": [
    {
      "name": "sid",
      "ip": "192.168.100.10",
      "memo": "Debian GNU/Linux sid"
    }
  ]
}
```

JSON ファイルを指定して実行すると、先ほどのコマンド群が順番に実行されます。

```
PS> .\hynat-craft.ps1 -ConfigFile networks\dev.json
```

実行される PowerShell のコマンドはすべて表示されるので、裏で何が行われているのかを確認できます。実行時の出力例やネットワークの削除方法は [README](https://github.com/zinrai/hynat-craft) を参照してください。

## 既存のリソースは一度削除してから作り直す

hynat-craft は、既存のリソースとの差分を見て必要な分だけ変更するということはしません。実行するたびに、ポートフォワーディングのルール、 NAT 、ゲートウェイの IP アドレス、仮想スイッチを一度すべて削除し、 JSON の定義どおりに作り直します。

差分を見て更新する実装にすると、手で変更されたリソースとの食い違いや、リソースどうしの依存関係を考えなければならなくなります。 **開発環境で使うことを前提にしているので、毎回作り直すと割り切りました。** こうすることで実装がシンプルになり、何度実行しても JSON に書いたとおりの状態になります。

その代わり、作り直している間は VM の通信が一時的に途切れます。本番環境のように通信を止められない環境には向きません。
