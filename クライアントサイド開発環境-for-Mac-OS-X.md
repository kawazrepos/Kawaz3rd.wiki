# 開発環境構築

この記事は以下の記事の終了を前提としています

[開発環境構築 for Mac OS X · kawazrepos/third-impact Wiki](https://github.com/kawazrepos/third-impact/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89-for-Mac-OS-X)

## nodebrewのインストール

クライアントサイド開発のためにnodebrewを導入します。

これはnodeという、CUIでJavaScriptを実行するものを簡単に導入することができるユーティリティです。

```sh
$ curl -L git.io/nodebrew | perl - setup
```

## nodeのインストール

今入れたnodebrewを使ってnodeを入れてみましょう。
`v0.10.28`は2014/5現在のstableなバージョンです。

```sh
$ nodebrew install-binary v0.10.28
$ nodebrew use v0.10.28
```

## 依存パッケージのインストール

npm(node package manager)というnode製のライブラリを簡単に導入するツールを使って依存パッケージを導入します。

```sh
$ cd ~/third-impact
$ npm install
```

これで必要なものが導入されたはずです！

# クライアントサイドの開発ユーティリティ

## gulp

`gulp`はファイルの変更を監視し、変更された時点で何らかの操作をしてくれるツールです。

実行するには、以下のコマンド入力します。

```sh
$ npm start
```

third-impactでは以下の用途に用いています。`gulp`が実行されている間、以下の効果が現れます。

### CoffeeScript

`src/kawaz/statics/coffee`内のファイルが変更されると、自動的にCoffeeScriptをJavaScriptにコンパイルし、`src/kawaz/statics/js`内に保存します。


### LESS

`src/kawaz/statics/less`内のファイルが変更されると、自動的にLESSをCSSにコンパイルし、`src/kawaz/statics/css`内に保存します。

### LiveReload

LiveReloadは、あるファイルが更新されたときに、自動的にブラウザを更新してくれる神ブラウザ拡張です。

これを入れておくと、JS(Coffee), CSS(LESS), HTMLが更新されたときに、何も押さなくても自動的にページを再描画してくれます。めっちゃ便利。

#### LiveReloadの導入

Google Chromeの拡張として提供されているため、ブラウザにインストールしてください。

[Chrome Web Store - LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei?hl=en)


ブラウザの右上にアイコンが増えるので、`localhost:8000/`でクリックして、有効な状態にしてください。

その後、`gulp`を走らせ、該当のファイルを更新すると、即座にブラウザがリロードされます。

さらに、CSSが更新された場合は、ページ自体は更新されずにCSSだけを再読込してくれる頭の良さなので、シームレスに変更結果を確認できます。