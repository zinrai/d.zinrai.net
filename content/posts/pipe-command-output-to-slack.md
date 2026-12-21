---
title: "コマンドの出力をパイプで Slack に送るツールを作ってみた"
date: 2026-12-21T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 21日目の記事です。

標準入力を読んで、 Slack の Incoming Webhook に送るツールを作ってみました。

[zinrai/pipe2slack](https://github.com/zinrai/pipe2slack)

## なんで作ったのか

コマンドの実行結果を Slack に通知したいと思いました。

シェルスクリプトとしても実装できます。

```
$ df -h | jq -Rs '{text: .}' | curl -s -X POST -H 'Content-Type: application/json' --data @- "$(cat ~/.config/pipe2slack/webhook_url)"
```

ただ、出力を JSON の文字列にして Incoming Webhook に送るには、 jq や curl が必要です。そのためだけにサーバーへ依存関係を追加したくなかったので、 Go の標準ライブラリだけで実装して、バイナリを1つ置けば使えるようにしました。

## 使い方

Webhook の URL だけを書いたファイルを用意します。

```
$ mkdir -p ~/.config/pipe2slack
$ echo "https://hooks.slack.com/services/XXXX/YYYY/ZZZZ" > ~/.config/pipe2slack/webhook_url
```

コマンドの出力をパイプで渡すと、 Slack に送られます。

```
$ df -h | pipe2slack
```

標準入力が空のときは、何も送りません。別の場所に置いた URL のファイルを使うときは、 `-config` で指定します。

詳細は [README](https://github.com/zinrai/pipe2slack) を参照してください。

## まとめて1つのメッセージとして送る

pipe2slack は、標準入力を最後まで読んでから、まとめて1つのメッセージとして送ります。コマンドが終わるまで何も送られないので、 `tail -f` のように流れ続ける出力を1行ずつ送ることはできません。

送るのは Webhook の `text` だけで、出力はそのまま Slack のテキストとして扱われます。コードブロックで囲んだり、整形したりはしません。
