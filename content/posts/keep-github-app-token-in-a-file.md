---
title: "GitHub App のトークンを期限が切れる前に取り直してファイルに書くツールを作ってみた"
date: 2026-12-22T03:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 22日目の記事です。

GitHub App の installation access token を取得してファイルに書き、期限が切れる前に書き換え続けるツールを作ってみました。

[zinrai/github-app-tokend](https://github.com/zinrai/github-app-tokend)

## なんで作ったのか

GitHub App として GitHub の API を使うには、アプリケーションが次のことをする必要があります。

1. App の秘密鍵で JWT に署名する (有効期限は10分以内)
2. その JWT で `/app/installations/<installation ID>/access_tokens` に POST して、 installation access token を取得する
3. トークンは1時間で期限が切れるので、切れる前に取り直す

GitHub App を使ったアプリケーションを作るたびに、この GitHub App のためのロジックをアプリケーションに毎回書くのは、アプリケーションが増えるとコストになると感じました。そこで、 GitHub App のトークンを取得することだけに特化したツールを作ってみました。

## 使い方

App の client ID と秘密鍵、 installation ID、トークンを書くファイルを指定して起動します。

```
$ github-app-tokend \
    -client-id Iv1.abc123 \
    -private-key /etc/github-app-tokend/key.pem \
    -installation-id 87654321 \
    -out /run/github-app-tokend/token
```

起動するとトークンを取得してファイルに書き、期限が切れる前に書き換え続けます。アプリケーションは、トークンが必要になるたびにファイルを読むだけです。

```
$ curl -s -H "Authorization: Bearer $(cat /run/github-app-tokend/token)" https://api.github.com/installation/repositories
```

`-oneshot` を付けると、トークンを1回だけ書いて終了します。

詳細は [README](https://github.com/zinrai/github-app-tokend) を参照してください。

## トークンはファイルで渡すだけ

github-app-tokend は、トークンをファイルに書くだけです。ファイルはパーミッション 0600 で書かれ、読めるプロセスであれば誰でもトークンを使えます。どのプロセスに使わせるかは、 `-out` で指定するファイルの置き場所とパーミッションで決まります。

curl でもプログラミング言語を問わずに使えるように、トークンはファイルで渡すようにしました。
