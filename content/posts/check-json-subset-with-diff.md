---
title: "JSON がもう一方の JSON に含まれているかを確かめて、含まれていないところを diff っぽく表示するツールを作ってみた"
date: 2026-12-20T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 20日目の記事です。

1つ目の JSON が2つ目の JSON に含まれているかを確かめて、含まれていなければ含まれていないところを diff っぽく表示するツールを作ってみました。

[zinrai/json-subset](https://github.com/zinrai/json-subset)

## なんで作ったのか

HTTP API のレスポンスに、期待するフィールドが含まれているかを確かめたいことがあります。 jq の `contains` でも確かめられますが、結果は `true` か `false` だけです。

```
$ jq -s '.[0] as $a | .[1] | contains($a)' required.json response.json
false
```

`false` になったときに、どのフィールドが足りないのかがわかりません。 jq の式を組み立てれば違いを出せますが、読むのも直すのも難しい式になります。

`contains` は文字列を部分一致で比べます。期待した値が `"ali"` で、実際の値が `"alice"` でも、含まれていると判断されて `true` になります。

```
$ cat expected.json
{"name": "ali"}
$ cat actual.json
{"name": "alice", "age": 30}
$ jq -s '.[0] as $a | .[1] | contains($a)' expected.json actual.json
true
```

期待した値と違っていても、確かめたつもりで通ってしまいます。 JSON の差分を取る [jd](https://github.com/josephburnett/jd) は、2つの JSON の違いをすべて示すもので、片方がもう片方に含まれているかを確かめるモードはありません。

そこで、値は一致するかで比べ、含まれていなければ含まれていないところを diff っぽく表示するツールを作りました。

## 使い方

期待するフィールドを `required.json` に書いておきます。

```json
{"user": {"name": "alice", "email": "alice@example.com"}}
```

1つ目に期待する JSON 、2つ目に確かめる JSON を渡します。含まれていなければ、含まれていないところに `-` が付いて表示されます。

```
$ json-subset required.json response.json
FAIL: First JSON is not a subset of second JSON.

 {
   "user": {
-    "email": "alice@example.com",
     "name": "alice"
   }
 }
```

含まれていれば終了コード 0、含まれていなければ 1 で終わるので、スクリプトやテストからも使えます。

詳細は [README](https://github.com/zinrai/json-subset) を参照してください。

## 配列の順番は見ない

json-subset は、配列の要素の順番を見ません。 `["a", "b"]` は `["b", "a", "c"]` に含まれていると判断します。

要素の数は見るので、同じ要素が重なっていれば、その数だけ2つ目の JSON にも必要です。 `[1, 1]` は `[1]` に含まれていないと判断し、足りない2つ目の `1` に `-` が付きます。

```
$ json-subset expected.json actual.json
FAIL: First JSON is not a subset of second JSON.

 [
   1,
-  1
 ]
```

配列の順番まで確かめたいときには使えません。
