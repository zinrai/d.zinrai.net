---
title: "ssh をログアウトすると ssh-agent も一緒に止まるようにするツールを作ってみた"
date: 2026-12-23T08:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 23日目の記事です。

実行するコマンドと一緒に ssh-agent を起動して鍵を登録し、コマンドが終わったら ssh-agent も止まるようにするツールを作ってみました。

[zinrai/ephemeral-ssh-agent](https://github.com/zinrai/ephemeral-ssh-agent)

## なんで作ったのか

ssh -A を使うときのおまじないとして、次のように手で実行することがあります。

```
$ eval "$(ssh-agent -s)"
$ ssh-add ~/.ssh/id_ed25519
$ ssh -A user@host.example.com
```

ssh-agent を起動していたことを忘れて、また ssh-agent を起動してしまい、気が付くと ssh-agent がたくさん残っており、 ssh-agent を意識しなくてよい仕組みを作れたりはしないかと常々思っていました。

ssh-agent(1) を眺めていたら、 ssh-agent にコマンドを渡すと、そのコマンドを子プロセスとして実行し、コマンドが終了すると ssh-agent も終了する、と書かれていました。これを unix の仕組みと組み合わせれば、 ssh をログアウトしたときに ssh-agent も停止する仕組みを実装できるのではないかと考え、やってみたらできました。

中身は、ほぼ次の1行です。

```
exec ssh-agent bash -c "ssh-add $keys && exec \"\$@\"" _ "$@"
```

ssh-agent が起動した bash で鍵を登録し、 exec で渡されたコマンドに置き換えます。コマンドは ssh-agent の子プロセスなので、 ssh-agent に接続するための環境変数 (`SSH_AUTH_SOCK`) をそのまま受け継ぎ、コマンドが終了すれば ssh-agent も終了します。

## 使い方

登録する鍵を `EPHEMERAL_SSH_AGENT_KEYS` に指定して、 ssh-agent を使うコマンドを渡します。

```
$ EPHEMERAL_SSH_AGENT_KEYS=~/.ssh/id_ed25519 ephemeral-ssh-agent.sh ssh -A user@host.example.com
```

ssh をログアウトすると、この ssh のために起動した ssh-agent も止まります。鍵が複数あるときは、 `,` で区切って指定します。

詳細は [README](https://github.com/zinrai/ephemeral-ssh-agent) を参照してください。

## ssh-agent はコマンドごと

ssh-agent はコマンドごとに起動し、ほかの端末やコマンドとは共有しません。そのため、パスフレーズ付きの鍵であれば、コマンドを実行するたびにパスフレーズを入力することになります。

ssh-agent の起動を意識しなくてよくなり、私としてはとても満足しています。
