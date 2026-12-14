---
title: "リリースされているバイナリを TOML で宣言してインストールするツールを作ってみた"
date: 2026-12-02T09:00:00+09:00
---

[ssmjp Advent Calendar 2026](https://adventar.org/calendars/12758) 2日目の記事です。

GitHub などでリリースされているバイナリを TOML ファイルで宣言しておき、コマンド一発でインストールできるツールを作ってみました。

[zinrai/binsync](https://github.com/zinrai/binsync)

## なんで作ったのか

Go や Rust で書かれたツールの多くは、 GitHub の Releases などでビルド済みのバイナリが公開されています。これらを使うときは、だいたい次のような作業をしています。

```
$ wget https://get.helm.sh/helm-v4.2.2-linux-amd64.tar.gz
$ tar xzf helm-v4.2.2-linux-amd64.tar.gz
$ mv linux-amd64/helm ~/.local/bin/
$ rm -rf linux-amd64 helm-v4.2.2-linux-amd64.tar.gz
```

ツールごとに tar.gz だったり zip だったり単体のバイナリだったりして、展開したあとにどのファイルを取り出せばよいのかも違います。ツールが増えるたび、新しい環境を作るたびにこの作業を繰り返すのが死ぬほど面倒臭いうえに、たまに amd64 と arm64 を空目してダウンロードするファイルを間違えることもあり、ストレスフルでした。

ダウンロードから展開、ファイル形式の判別、チェックサムの検証までは [eget](https://github.com/zyedidia/eget) にお任せしました。 GitHub のリポジトリを指定した場合は、実行している環境の OS とアーキテクチャに合ったファイルを選んでくれるので、空目して間違えることもなくなります。

あとは「どのツールを、どのバージョンで、どこに置くか」を宣言しておけば、一覧をもとに eget を実行するだけです。 Python 3.11 から標準ライブラリに TOML を読む `tomllib` が入ったので、外部のライブラリに依存せずに TOML で宣言できるようにしたくて作りました。

## 使い方

Python 3.11 以降と eget がインストールされていることを前提に使い方を説明していきます。

インストールしたいバイナリを TOML ファイルで宣言します。 `[tools.<name>]` の `<name>` が、インストール先に置かれるファイル名になります。

```toml
# GitHub 以外で公開されているもの。バージョンは URL に含める
[tools.helm]
url = "https://get.helm.sh/helm-v4.2.2-linux-amd64.tar.gz"
target = "~/.local/bin"
file = "helm"  # アーカイブに LICENSE や README も含まれるので、取り出すファイルを指定する

# GitHub で公開されているもの。リポジトリを指定し、バージョンは tag で固定する
[tools.rg]
url = "BurntSushi/ripgrep"
tag = "15.1.0"
target = "~/.local/bin"
```

`--dry-run` を付けると、実行される eget のコマンドを確認できます。

```
$ binsync.py --manifest tools.toml --dry-run
install: eget https://get.helm.sh/helm-v4.2.2-linux-amd64.tar.gz --to /home/user/.local/bin --quiet --file helm
install: eget BurntSushi/ripgrep --to /home/user/.local/bin --quiet --tag 15.1.0
```

`--dry-run` を外して実行すると、バイナリがインストールされます。

```
$ binsync.py --manifest tools.toml
```

宣言できる項目の詳細は [README](https://github.com/zinrai/binsync) を参照してください。

## インストール済みかどうかはファイルがあるかだけで判断する

binsync は、インストール先にバイナリがすでにあれば何もしません。インストール済みのバイナリのバージョンを調べて、 TOML に書いたバージョンと比べるということはしません。

バージョンを比べようとすると、ツールごとにバージョンを表示するオプションや出力の形式が違うため、それぞれに対応しなければならなくなります。 **ファイルがあるかどうかだけで判断すると割り切りました。** こうすることで実装を単純にでき、何度実行してもすでにあるバイナリには触れず、ネットワークへのアクセスも発生しません。

その代わり、バージョンを上げたいときは TOML のバージョンを書き換えたうえで、古いバイナリを削除してから実行し直す必要があります。

```
$ rm ~/.local/bin/helm && binsync.py --manifest tools.toml
```
