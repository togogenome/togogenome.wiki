## レポートページに出すスタンザを管理する

レポートページに出すスタンザは[YAML](http://www.yaml.org/)形式の設定ファイル config/stanza.yml で管理します。

このファイルは開発環境によって設定が異なることから Gitの管理下には入れておりません。
そのため git clone した後、雛形である [config/stanza.yml.sample](https://github.com/togogenome/togogenome/blob/develop/config/stanza.yml.sample)を参考に用意する必要があります。

stanza.yml に記載した情報をアプリケーション内で扱うために [SettingsLogic](https://github.com/binarylogic/settingslogic) を用いており、
ルート階層 `defaults` にベースとなる内容を記述し、その差分を Rails の各環境(`development` 、`test` 、`production`) ごとに書いていきます。

[config/stanza.yml.sample](https://github.com/togogenome/togogenome/blob/develop/config/stanza.yml.sample) を元に説明します。

まず、`defaults` には `providers` というキーのみを持ち、その直下には 各レポートページ (Geneレポートページである `genes`、 Organism レポートページの `organisms`、 Environment レポートページの `environments`、Phenotype レポートページの `phenotypes`) になります。

それぞれのレポートページでは、そのレポートページ内で表示したいナノスタンザのリストを `nanostanza` 以下にスタンザの `uri` と 1〜4のいずれかの整数でサイズを指定する `span` の組み合わせを配列で、
スタンザのリストを `togostanza` 以下にスタンザの `uri` と表示名となる `name` の組み合わせを配列で記述しています。

stanza.yml の構造の説明としては以上になりますが、以下に具体的なユースケースとして、「[スタンザプロバイダーを変更する](#スタンザプロバイダーを変更する)」、「[レポートページに新しいスタンザを追加する](#レポートページに新しいスタンザを追加する)」を記載しておりますので、ご参照下さい。

### スタンザプロバイダーを変更する

開発時にローカルで togostanza をポート番号9292などで起動している場合、Geneレポート`genes` の スタンザ `togostanza` の 1つ目の `name` を `'Protein name(dev)'`、`uri` を `'http://togostanza.org/stanza/protein_names'` から `'http://localhost:9292/stanza/protein_names'` に変更してサービスを再起動すると、HTML としては以下のものがレポートページの1つ目のスタンザとして展開されます。


```html
<section id='protein_names'>
  <div class='page-header'>
    <h2>Protein names(dev)</h2>
  </div>
  <div data-stanza='http://localhost:9292/stanza/protein_names' data-stanza-gene-id='<gene_id>' data-stanza-tax-id='<tax_id>' ></div>
</section>
```

スタンザは `uri` で一意になるため、複数のスタンザプロバイダーを1つのレポートページで扱うことも可能です。


### レポートページに新しいスタンザを追加する

レポートページに新しいスタンザを追加したい場合は、
一覧の出したい箇所に `uri`, `name` のペア (ナノスタンザの場合は `uri`, `span` のペア) を追加して下さい。

以下の場合は、Gene レポートページの protein_namesスタンザ と genome_jbrowseスタンザ の間に new_stanzaスタンザ (タイトル ``'New Stanza'``)が表示されます。


```yaml
defaults: &defaults
  genes:
    nanostanza:

      ...(snip)...

    togostanza:
      -
        uri: http://togostanza.org/stanza/protein_names
        name: Protein names

      # Adding 'new_stanza'
      -
        uri: http://togostanza.org/stanza/new_stanza
        name: New Stanza

      -
        uri: http://togostanza.org/stanza/genome_jbrowse
        name: Genomic context

      ...(snip)...

```

上記のスタンザリストのHTMLは以下になります。

```html

...(snip)...

<section id='protein_names'>
  <div class='page-header'>
    <h2>Protein names</h2>
  </div>
  <div data-stanza='http://togostanza.org/stanza/protein_names' data-stanza-gene-id='<gene_id>' data-stanza-tax-id='<tax_id>' ></div>
</section>

<section id='new_stanza'>
  <div class='page-header'>
    <h2>New Stanza</h2>
  </div>
  <div data-stanza='http://togostanza.org/stanza/new_stanza' data-stanza-gene-id='<gene_id>' data-stanza-tax-id='<tax_id>' ></div>
</section>

<section id='genome_jbrowse'>
  <div class='page-header'>
    <h2>Genomic context</h2>
  </div>
  <div data-stanza='http://togostanza.org/stanza/genome_jbrowse' data-stanza-gene-id='<gene_id>' data-stanza-tax-id='<tax_id>' ></div>
</section>

...(snip)...

```


このように記載した順に、HTML 上でもスタンザが並びますので、表示順序を入れ変えたい場合は配列の順序を変更するだけで実現されます。
