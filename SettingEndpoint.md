## 利用するサービスのエンドポイントを設定する

TogoGenome は、表示するデータの検索にRDFストアと全文検索エンジン(Solr)をもちいます。

YAML形式の設定ファイル `config/endpoint.yml` を編集し、
`rdfstore` に RDFストアのURL、`fulltextsearch` に SolrのURLを
設定することでそれぞれのサービスを利用できます。

```yaml
defaults: &defaults
  rdfstore: 'http://dev.togogenome.org/sparql-test'
  fulltextsearch: 'http://example.com/test'

development:
  <<: *defaults

test:
  <<: *defaults

production:
  <<: *defaults
```

上記の例では、RDFストアを `'http://dev.togogenome.org/sparql-test'`、全文検索エンジン(Solr) を `'http://example.com/test'` に設定しています。