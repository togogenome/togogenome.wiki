## レポートページを追加する

レポートページの追加は、 Rails の機能開発として 1リクエスト(1画面)を作成することになり、
具体的には以下ような作業が必要です。

- 設定ファイル(stanza.yml)の更新
- コントローラの作成
- ビューの作成
- モデルの作成
- ルーティングの記述

本ページでは、"Virus" というレポートページを作る前提で、その手順を紹介していきます。

### 設定ファイル(stanza.yml)の更新

まずは、設定ファイル([config/stanza.yml](https://github.com/togogenome/togogenome/blob/master/config/stanza.yml.sample))を更新しますが、
基本的な話は、[レポートページに出すスタンザを管理する](https://github.com/togogenome/togogenome/wiki/SettingStanzaList) に記載しておりますのでご一読下さい。

`genes:` や `organisms:` 等の階層で、レポートページが分けており、
その階層に新たに `viruses:` を追加し、そのスタンザの情報を記述していきます。

尚、Yaml サンプル内の `virus_size_nano` や `virus_names` というスタンザは実際には存在しません。
チュートリアル用の記述になりますので、実際にレポートページに出したいスタンザをご指定下さい。

```yaml
defaults: &defaults
  genes:
    nanostanza:

      ...(snip)...

    togostanza:
      -
        uri: http://togostanza.org/stanza/protein_names
        name: Protein names

      -
        uri: http://togostanza.org/stanza/genome_jbrowse
        name: Genomic context

      ...(snip)...

  # 以下、新たに追加した Virus 用のレポートページに出すスタンザ
  viruses:
    nanostanza:
      -
        uri: http://togostanza.org/stanza/virus_size_nano
        span: 1

    togostanza:
      -
        uri: http://togostanza.org/stanza/virus_names
        name: Virus names
```

### Virusレポートページのコントローラとビューの雛形を作成

コントローラとビューの作成を `rails g controller` コマンドで行います。

`rails g controller <レポート> show --no-controller-specs --no-view-specs ` という形式で実行し、アクションとしては `show` のみを指定します。

また、オプションの `--no-controller-specs` `--no-view-specs` により Rspec のテストファイルを生成しない指定しています。
テストを書く場合は、このオプションを付けずに実行して下さい。

以下は、実際の実行例になります。

```sh
$ bundle exec rails g controller virus show --no-controller-specs --no-view-specs
     create  app/controllers/virus_controller.rb
      route  get "virus/show"
     invoke  haml
     create    app/views/virus
     create    app/views/virus/show.html.haml
     invoke  rspec
     invoke  assets
     invoke    coffee
     invoke    scss
```

生成された app/controllers/virus_controller.rb

```ruby
class VirusController < ApplicationController
  def show
  end
end
```

生成された app/views/virus/show.html.haml

```haml
%h1 Virus#show
%p Find me in app/views/virus/show.html.haml
```

コントローラは Ruby、ビューは [Haml](http://haml.info/) で記述します。

### コントローラを実装する

app/controllers/virus_controller.rb を更新します。

```ruby
class VirusController < ApplicationController
  def show(id)                  
    @virus_id = id              
    @virus = Virus.find(id)
  end
end
```

`show` アクションは、paramater として id を受け取ります。

この id は Rails の Active Record が生成する id とは異なります。
TogoGenome はデータストアとして RDBMS ではなく RDFを用いているため、SPARQL で検索する上で必要な URI を構築しやすい形で id を用いています。
具体的には、以下の taxonomy のレポートページ http://togogenome.org/taxonomy/11520 の場合、
id は `"11520"` を受け付け、URI `<http://identifiers.org/taxonomy/11520>` をSPARQL検索に用います。

`show` アクション内の 2行目 `Virus.find` は Virusに関する情報(正確には、画面の表示時に必要なラベル名) を取得するメソッドとして用意しましたが、まだ実装はありません。
次のステップで実装しようと思います。

### Virus モデルを実装する

Active Record を利用していないからか、Rails コマンドでの Generator では生成できないため、
app/models 以下に直接ファイルを作ります。

```sh
$ touch app/models/virus.rb
```

以下の様に `find` メソッドを用意します。

```ruby
class Virus
  include Queryable

  class << self
    def find(id)
      sparql = <<-SPARQL.strip_heredoc
        SELECT DISTINCT ?name
        FROM <http://togogenome.org/graph/taxonomy>
        WHERE {
          <http://identifiers.org/taxonomy/#{id}> rdfs:label ?name .
        }
      SPARQL

      OpenStruct.new(query(sparql).first)
    end
  end
end
```

引数に id を受け取り、それを元に名前を求めています。
`query` メソッドは、引数のSPARQL文字列で、SPARQLエンドポイントへの問い合わせを行う、Queryableモジュールのメソッドです。


ここでは、具体的に id に `"11520"` が渡された場合、以下の SPARQL を発行し、

```sql
SELECT DISTINCT ?name
FROM <http://togogenome.org/graph/taxonomy>
WHERE {
  <http://identifiers.org/taxonomy/11520> rdfs:label ?name .
}
```

結果としては、`[{name: "Influenza B virus"}]` が`query`メソッドの結果としては取得でき、
`find` メソッドの返り値としては `<OpenStruct name="Influenza B virus">` になります。

この `find` メソッドに関して、メソッド名や返り値の形式には、特に決まりはありません。

`find` というメソッド名は Rails に合わせて付けており、
`@virus = Virus.find(id)` で取得したオブジェクトに、`@virus.name` という形でアクセスできると自然な感じになると思いそう記述しています。

文字列でラベル名を返すメソッドにして、それを直接表示しても問題ありませんが、
既存のレポートページはすべて、上記メソッド名と返り値にしています。

### ビューを実装します
コントローラ、モデルができたので、ビューを実装します。

app/views/virus/show.html.haml を以下のように更新します。

```haml
.container-fluid
  #nav-wrapper
    #navbar.navbar
      .navbar-inner
        %ul.nav
          - Stanza.providers.viruses.togostanza.each do |stanza|
            %li= link_to stanza.name, "##{stanza.uri.split('/').last}"

  #header.tg-report-header
    %p.tg-report-type Virus report
    %h1
      %span#tg-title-id= @virus_id
      %span#tg-title-label= @virus.name

  %section#nanostanzas.row-fluid
    - Stanza.providers.viruses.nanostanza.each do |stanza|
      .nanostanza-container{data: {stanza: stanza.uri, stanza_virus_id: @virus_id, nanostanza_span: stanza.span}}

  - Stanza.providers.viruses.togostanza.each do |stanza|
    %section{id: stanza.uri.split('/').last}
      .page-header
        %h2= stanza.name
      %div{data: {stanza: stanza.uri, stanza_virus_id: @virus_id}}

= content_for :javascript do
  = javascript_include_tag "http://togostanza.org/stanza/assets/stanza.js"
```

HTML の構造は他のレポートページと同様になり、TogoGenome 用の CSS が綺麗に適応されます。

`Stanza.providers.viruses.togostanza` や `Stanza.providers.viruses.nanostanza` に対し
アクセスしていますが、こちらが一番最初に更新した stanza.yml に記述したスタンザの配列データになります。
`nanostanza:` の `uri:` や `span:`、`togostanza:` の `uri:`, `name:` で指定していた情報を `each` で順次アクセスし、表示やタグの生成に利用しています。

### ルーティングの更新

config/routes.rb を更新し、GET `/virus/:id` と virus コントローラの show アクションを結び付けます。

まず、config/routes.rb の2行目あたりにある `get "virus/show"` を削除します。

これは、序盤の `bundle exec rails g controller virus show` コマンド実行時に追加されたものですが
これでは、`GET /virus/show` という URL になるので消します。

次に、
`resources :virus, only: %w(show), constraints: { id: /[\w\-\:\.]+/ }`
を追加します。

```ruby
 TogoGenome::Application.routes.draw do
   root to: 'root#index'
 
   ...(snip)...

   resources :gene,        only: %w(show), constraints: { id: /[\w\-\:\.\/]+/ }
   resources :organism,    only: %w(show), constraints: { id: /[\w\-\:\.]+/ }
   resources :environment, only: %w(show), constraints: { id: /[\w\-\:\.]+/ }
   resources :phenotype,   only: %w(show), constraints: { id: /MPO_\d+/ }
   resources :virus,       only: %w(show), constraints: { id: /[\w\-\:\.]+/ } # <= 追加
 
   namespace :api do
     post '/gggenome', to: 'gggenome#show'
   end
 end
```

これで、`GET /virus/:id` でアクセスできるようになりました。

constraints の指定により、
id の形式として、正規表現 `/[\w\-\:\.]+/` にマッチするもののみにしています。

こちらは、その id の仕様に合わせて指定して下さい。

### サーバの起動

最後に、サーバを起動して下さい。

```sh
$ bundle exec rails s                                                                                          130 ↵
=> Booting Thin
=> Rails 3.2.22 application starting in development on http://0.0.0.0:3000
=> Call with -d to detach
=> Ctrl-C to shutdown server
Thin web server (v1.6.3 codename Protein Powder)
Maximum connections set to 1024
Listening on 0.0.0.0:3000, CTRL+C to stop
```

以下の URL でアクセスできれば完成です、お疲れさまでした。

http://localhost:3000/virus/11520

尚、チュートリアルの実施後のソースコードは[こちら](https://github.com/togogenome/togogenome/tree/tutorial-add-report_page)、[変更差分](https://github.com/togogenome/togogenome/compare/master...tutorial-add-report_page) です。