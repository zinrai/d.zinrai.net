---
title: "Docker のボリュームを別の名前のボリュームにコピーするツールを作ってみた"
date: 2026-12-05T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 5日目の記事です。

Docker のボリュームの中身を、別の名前のボリュームにコピーするツールを作ってみました。

[zinrai/docker-volume-copy](https://github.com/zinrai/docker-volume-copy)

## なんで作ったのか

Docker のボリュームの名前を変えたくなったのですが、 `docker volume` には名前を変えるサブコマンドがありません。名前を変えるには、新しい名前のボリュームを作り、両方をマウントしたコンテナを起動して中身をコピーすることになります。

```
$ docker volume create postgres_data_v18
$ docker run --rm -v postgres_data:/src:ro -v postgres_data_v18:/dst busybox cp -a /src/. /dst/
```

そこで、ボリュームの中身を別の名前のボリュームにコピーするツールを作りました。

## 使い方

docker コマンドが使えることを前提に使い方を説明していきます。

コピー元とコピー先のボリューム名を指定します。

```
$ ./docker-volume-copy.sh --source postgres_data --dest postgres_data_v18
+ docker info
+ docker volume inspect postgres_data
+ docker ps -q --filter volume=postgres_data
+ docker ps -q --filter volume=postgres_data_v18
+ docker volume inspect postgres_data_v18
+ docker volume create postgres_data_v18
+ docker run --rm -v postgres_data:/src:ro -v postgres_data_v18:/dst busybox:stable-glibc cp -a /src/. /dst/
```

実行した docker コマンドが順に表示されるので、ホストに対して何をしたのかがそのまま記録として残ります。コピー元のボリュームを使っているコンテナが動いていたり、コピー先のボリュームが空でなかったりすると、何も変更せずに止まります。

詳細は [README](https://github.com/zinrai/docker-volume-copy) を参照してください。

## 元のボリュームは消さない

名前を変えたかったのに、作ったのはコピーするツールです。コピーが終わっても、コピー元のボリュームはそのまま残ります。

コピーしたあとに元のボリュームを消せば名前を変えたことになりますが、ボリュームを消すと元に戻せません。コピー先の中身を確かめる前に消してしまうと、コピーに問題があったときに取り返しがつきません。 **元のボリュームをどうするかはツールの外で決めることにして、コピーするところまでと割り切りました。**

コピー先で問題なく動くことを確かめたら、元のボリュームは自分で消します。

```
$ docker volume rm postgres_data
```
