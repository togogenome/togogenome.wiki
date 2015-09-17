## レポートページに出すスタンザを管理する

レポートページに出すスタンザは[[YAML|http://www.yaml.org/]]形式の設定ファイル config/stanza.yml で管理します。

このファイルは開発環境によって設定が異なることから Gitの管理下には入れておりません。
そのため git clone した後、雛形である [[config/stanza.yml.sample|https://github.com/togogenome/togogenome/blob/develop/config/stanza.yml.sample]] を参考に用意する必要があります。

stanza.yml に記載した情報をアプリケーション内で扱うために [[SettingsLogic|https://github.com/binarylogic/settingslogic]] を用いており、
ルート階層 `defaults` にベースとなる内容を記述し、その差分を Rails の各環境(`development` 、`test` 、`production`) ごとに書いていきます。

[[config/stanza.yml.sample|https://github.com/togogenome/togogenome/blob/develop/config/stanza.yml.sample]] を元に説明します。

まず、`defaults` には `providers` というキーのみを持ち、その直下には `togostanza` と `nanostanza` の2つのプロバイダーの名前があります。もし、他にもプロバイダーを追記したい場合は、これらと同じ階層に加えてください。

また、それぞれのプロバイダーは `url` キーと各レポートページ (Geneレポートページ `genes`、 Organism レポートのページ `organisms`、 Environment レポートのページの `environments`、Phenotype レポートページの `phenotypes`) のキーがあり、
今後新しくレポートページを追加する場合も、この階層に追記することで既存のレポートページと同様に扱えます。

`url` には、プロバイダーのURLを記述します。config/stanza.yml.sample では ローカルの開発環境を差す `'http://localhost:9292/stanza'` と記載されていますが、本番用の TogoStanza を利用する場合は、ここを `'http://togostanza.org/stanza'` と変更することで利用できます。

レポートページには、`id`, `name` のペアでスタンザのIDと表示名を記し、そのペアを配列を並べて表示するスタンザ一覧を示します。

例えば、`url` を `'http://togostanza.org/stanza'` と設定し、
`id` に `'protein_names'` を指定すると、 利用するスタンザのURIが `'http://togostanza.org/stanza/protein_names'` となり
`name` に `'Protein names'` と記述するとレポートページで表示するスタンザのタイトルになります。

上記指定により該当スタンザは、レポートページ上で以下のような HTML に変換されます。

```html
<section id='protein_names'>
  <div class='page-header'>
    <h2>Protein names</h2>
  </div>
  <div data-stanza='http://togostanza.org/stanza/protein_names' data-stanza-gene-id='<gene_id>' data-stanza-tax-id='<tax_id>' ></div>
</section>
```

レポートページに Stanza プロバイダーにデプロイ済みの新しいスタンザを追加したい場合は、
一覧の出したい箇所に `id`, `name` のペアで追加して下さい。

以下の場合は、Gene レポートページの protein_namesスタンザ と genome_jbrowseスタンザ の間に new_stanzaスタンザ (タイトル 'New Stanza')が表示されます。


```yaml
defaults: &defaults
  providers:
    togostanza:
      url: http://localhost:9292/stanza
      genes:
        -
          id:   protein_names
          name: Protein names

        # Adding
        -
          id:   new_stanza
          name: New Stanza
        #

        -
          id:   genome_jbrowse
          name: Genomic context

        ...(snip)...

        -
          id:   protein_cross_references
          name: Protein cross references


      organisms:
        -
          id:   organism_names
          name: Organism name

        ...(snip)...
```

上記により追加されるスタンザのHTML

```html
<section id='new_stanza'>
  <div class='page-header'>
    <h2>New Stanza</h2>
  </div>
  <div data-stanza='http://togostanza.org/stanza/new_stanza' data-stanza-gene-id='<gene_id>' data-stanza-tax-id='<tax_id>' ></div>
</section>
```