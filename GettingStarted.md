## ローカル環境で TogoGenome を動かす

Github からソースコードをダウンロードし、手元の開発マシンで動作する方法について説明します。

### TogoStanzaのインストールと起動
#### 前提

あらかじめ Ruby をインストールしておいてください。

```sh
$ ruby -v
ruby 2.2.3p173 (2015-08-18 revision 51636) [x86_64-darwin14]
```

##### bunlde のインストール

Ruby のライブラリやアプリである Gem を管理するツールである Bundler をインストールします。

```sh
$ gem install bundler
Fetching: bundler-1.10.6.gem (100%)
Successfully installed bundler-1.10.6
1 gem installed

$ bundle -v
Bundler version 1.10.6

```

既にインストールしていて、古い場合はアップデートをお勧めします。

```sh
$ gem update bundler
Updating installed gems
Updating bundler
Fetching: bundler-1.10.6.gem (100%)
Successfully installed bundler-1.10.6
Gems updated: bundler

$ bundle -v
Bundler version 1.10.6

```


#### インストール
リポジトリをcloneします。

```sh
$ git clone git@github.com:togostanza/togostanza.git
$ cd togostanza
```

ブランチを真核生物開発版にします。

```sh
$ git checkout dev
```

Bundler を使って依存ライブラリをインストールします。

```sh
$ bundle
```

#### 起動

rackup コマンドで起動します。

```sh
$ bundle exec rackup
[2015-09-15 19:10:15] INFO  WEBrick 1.3.1
[2015-09-15 19:10:15] INFO  ruby 2.2.3 (2015-08-18) [x86_64-darwin14]
[2015-09-15 19:10:15] INFO  WEBrick::HTTPServer#start: pid=29186 port=9292
```

ブラウザで http://localhost:9292/stanza にアクセスすると、TogoStanzaのスタンザ一覧が見れます。

### TogoGenomeのインストールと起動
#### 前提

あらかじめ Ruby 2.1 と Bundler をインストールしておいてください。

```sh
$ ruby -v
ruby 2.2.3p173 (2015-08-18 revision 51636) [x86_64-darwin14]
$ bundle -v
Bundler version 1.8.5
```

Bundler のインストール及びアップデート方法は上記と同様になります。

#### インストール
リポジトリをcloneします。

```sh
$ git clone git@github.com:togogenome/togogenome.git
$ cd togogenome
```

ブランチを真核生物開発版にします。

```sh
$ git checkout develop
```
Bundler を使って依存ライブラリをインストールします。

```sh
$ bundle
```

#### 設定ファイルの用意

```sh
$ cp config/endpoint.yml.sample config/endpoint.yml
$ cp config/stanza.yml.sample config/stanza.yml
```

endpoint.yml では 外部サービスのエンドポイント、
stanza.yml では レポートページに出すスタンザを管理します。

ここでは、localhost:9292 で togostanza を起動しているので、
以下のコマンドで `uri` 部分を一括変換します。

```sh
$ sed -i -e "s/togostanza.org/localhost:9292/g" config/stanza.yml
```

詳しい内容については [利用するサービスのエンドポイントを設定する](SettingEndpoint), [レポートページに出すスタンザを管理する](SettingStanzaList) になります。

#### 起動

rails コマンドでRailsサーバを起動します。

```sh
$ bundle exec rails s
=> Booting Thin
=> Rails 3.2.22 application starting in development on http://0.0.0.0:3000
=> Call with -d to detach
=> Ctrl-C to shutdown server
Thin web server (v1.6.3 codename Protein Powder)
Maximum connections set to 1024
Listening on 0.0.0.0:3000, CTRL+C to stop
```

ブラウザで http://localhost:3000/ にアクセスすると、TogoGenomeが利用できます。
スタンザの表示には、上記の TogoStanza を起動しておく必要があります。
