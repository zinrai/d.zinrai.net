---
title: "受け取った HTTP リクエストのヘッダーやボディをキャプチャするツールを作ってみた"
date: 2026-12-09T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 9日目の記事です。

受け取った HTTP リクエストのヘッダーやボディを、1行の JSON として標準出力に記録する HTTP サーバーを作ってみました。

[zinrai/http-request-capture](https://github.com/zinrai/http-request-capture)

## なんで作ったのか

webhook を受け取るアプリケーションを開発していると、公式ドキュメントを読んだだけでは、実際にどのようなデータ構造の JSON が送られてくるのか読み取りにくい場面がよくあります。

そこで、受け取ったリクエストの JSON や HTTP ヘッダーをそのまま記録する HTTP サーバーを起動しておき、そこに webhook を投げ付けて、実際に送られてくる内容をキャプチャしようと考えました。

HTTP リクエストをキャプチャするだけのツールなら簡単に実装できそうで、さまざまな場面で活躍する息の長い道具になるだろうと考え、既存の実装が OSS などにあるかは調べずに作りました。

## 使い方

http-request-capture がインストールされていることを前提に使い方を説明していきます。

HTTP サーバーを起動します。 webhook を送ってくるサービスなど、外から届くようにするには、待ち受けるアドレスを `-addr` で指定します。

```
$ http-request-capture -addr :8000
```

webhook の送り先にこのサーバーの URL を登録して、 webhook を発生させます。ここでは webhook の代わりに curl で送ってみます。

```
$ curl -X POST -H "Content-Type: application/json" -H "X-Event-Type: issue.created" \
    -d '{"event":"issue.created","issue":{"id":42,"labels":["bug"]}}' \
    http://localhost:8000/webhook
```

受け取ったリクエストのメソッド、パス、ヘッダー、ボディが1行の JSON で表示されます。

```
{"time":"2026-12-14T23:29:20.23636731+09:00","level":"INFO","msg":"request captured","method":"POST","path":"/webhook","query":{},"headers":{"Accept":["*/*"],"Content-Length":["60"],"Content-Type":["application/json"],"User-Agent":["curl/8.23.0"],"X-Event-Type":["issue.created"]},"body":{"event":"issue.created","issue":{"id":42,"labels":["bug"]}},"body_parsed":true}
```

ボディが JSON だけでなくフォーム (`application/x-www-form-urlencoded`) で送られてきた場合も、項目ごとに分けて記録します。

詳細は [README](https://github.com/zinrai/http-request-capture) を参照してください。
