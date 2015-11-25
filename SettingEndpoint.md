## 利用するサービスのエンドポイントを設定する

TogoGenome は、表示するデータの検索にRDFストアと全文検索エンジン(Solr)をもちいます。

これらのエンドポイントは[[YAML|http://www.yaml.org/]]形式の設定ファイル config/endpoint.yml で管理します。

このファイルは環境によって設定が異なることから Gitの管理下には入れておりません。
そのため git clone した後、雛形である [[config/endpoint.yml.sample|https://github.com/togogenome/togogenome/blob/master/config/endpoint.yml.sample]] を参考に用意する必要があります。

この stanza.yml に記載した情報をアプリケーション内で扱うために [[SettingsLogic|https://github.com/binarylogic/settingslogic]] を用いており、
ルート階層 `defaults` にベースとなる内容を記述し、その差分を Rails の各環境(`development` 、`test` 、`production`) ごとに書いていきます。

`sparqlendpoint` に SPARQLのエンドポイントURL、`fulltextsearch` に SolrのURLを
設定することでそれぞれのサービスを利用できます。

```yaml
defaults: &defaults
  sparqlendpoint: 'http://dev.togogenome.org/sparql-test'
  fulltextsearch: 'http://example.com/test'

development:
  <<: *defaults

test:
  <<: *defaults

production:
  <<: *defaults
```

上記の例では、SPARQLエンドポイントを `'http://dev.togogenome.org/sparql-test'`、全文検索エンジン(Solr) を `'http://example.com/test'` に設定しています。