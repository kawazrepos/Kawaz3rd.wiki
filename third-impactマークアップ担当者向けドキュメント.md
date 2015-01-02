# third-impactマークアップ担当者向けドキュメント

## 環境構築

基本的にはここのページで完結しますので、まずは環境構築を済ませましょう。

[開発環境構築 for Mac OS X](https://github.com/kawazrepos/Kawaz3rd/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89-for-Mac-OS-X)

MacOSでの開発という前提で進めています。Windows向けの環境は整ってないので、Macを持ってない方はVagrant+Virtualboxで仮想環境を作るか、もしくは[Macを買いましょう。](http://store.apple.com/jp/mac)

また、作業にはgitを使用しますので、使ったことない人は覚えてください。

[サルでもわかるgit入門](http://www.backlog.jp/git-guide/)


```
1.GithubのWikiに一通り目を通す
https://github.com/kawazrepos/Kawaz3rd/wiki

2. LESSを書けるようにしておく
Getting started | Less.js

3. bootstrapを書けるようにしておく
CSSとか[Bootstrap](http://getbootstrap.com/css/)

4. すでに書かれているLESSやHTMLを見ておく
Kawaz3rd/src/kawaz/statics at develop · kawazrepos/Kawaz3rd

Kawaz3rd/src/kawaz/templates at develop · kawazrepos/Kawaz3rd

5. Jinja2の書き方を何となく学んでおく
Django テンプレート言語 — Django 1.4 documentation

```


## 作業の流れ

環境構築が終わったら、このような流れで作業を行います

1. エディタ（Sublime textやVimなどお好みで）でhtmlやlessを編集する

2. 編集した内容をリポジトリにpushし、作業が終わっているならPullRequestを送る

3. コードレビューしてもらい、LGTMならmerge、ダメなら修正して再度pushする

一般的に「issue駆動開発」と呼ばれるものです。

[GitHub Organization: Issues+Pull Requestでチケット駆動開発する手順 - Qiita](http://qiita.com/suin/items/8f1d42976dc350b953ea)


### 1. エディタ（Sublime textやVimなどお好みで）でhtmlやlessを編集する

ここにhtmlファイルが入っています
```
Kawaz3rd/src/kawaz/templates
```

lessファイルはここ
```
Kawaz3rd/src/kawaz/statics/less
```

その他画像やjsの入ってるディレクトリも近い階層にあるので、なんとなく見て覚えておきましょう。

htmlはもちろん生のhtmlではなく、Pythonで書かれたテンプレートエンジン「Jinja2」の書式で書かれています。


### 2.編集した内容をリポジトリにpushし、作業が終わっているならPullRequestを送る

ここらへんは通常のissue駆動開発と同じです


### 3.コードレビューしてもらい、LGTMならmerge、ダメなら修正して再度pushする

「コードレビューで突っ込まれる時にありがちなこと」後述します



## Jinja2

Jinja2は結構マイナーなものなので、とりあえず「テンプレートエンジン」というものを知らない方は、「テンプレートエンジンとはなんぞや」というところを調べてみましょう。（下記リンクはPHPのものですが）

[Smartyでテンプレートエンジンの威力を知る](http://www.atmarkit.co.jp/ait/articles/0710/09/news135.html)

### 各種構文

見て覚えましょう

![dont think feel](https://raw.github.com/wiki/kawazrepos/Kawaz3rd/src/statics/img/developer-wiki/feel.jpg)

[Jinja2日本語ドキュメント](https://ymotongpoo.appspot.com/jinja2_ja/index.html)


### blockの概念

[Jinja2日本語ドキュメント - ベーステンプレート](http://ymotongpoo.appspot.com/jinja2_ja/templates.html#id10)

Jinja2には「block」という概念があり、これを継承させながらテンプレートを組んでいます。



## bootstrapで必ず覚えておかなければならない概念

### Bootstrapのカラム

[Bootstrapの公式ドキュメント](http://getbootstrap.com/css/#grid)

[Webデザイン初心者でもできる、Bootstrapの使い方超入門](http://www.atmarkit.co.jp/ait/articles/1403/19/news034.html)


## lessについて

[LESS CSSを徹底解説](http://csspro.digitalskill.jp/%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB/css/less-css%E3%82%92%E5%BE%B9%E5%BA%95%E8%A7%A3%E8%AA%AC/)

lessのコンパイルはファイル保存時に行ってくれるよう環境構築済みなので、lessファイルを編集するだけでOK。

## 大まかなファイル構成


## コーディング規約

### インデント

幅は半角スペース二つ×2

インデント下げの位置は揃える

![インデント](https://raw.github.com/wiki/kawazrepos/Kawaz3rd/src/statics/img/developer-wiki/indent.png)

### プロパティや波括弧の間にはスペースを入れる

例

```
h1 {
  padding: 8px;
  border-left: 2px solid @text-color;
  background: @gray-lighter;
  font-size: 24px;
  margin-top: 30px;
}
```

### クラスの命名には、アンダーバーではなくハイフンを使う
```
<span class="event-place">{{ event.place }}</span>
```

共通のプロパティがない、ユニークな要素にもidではなくなるべくクラスを使います



## 作業時にありがちなこと

[困ったときのQ&A](https://github.com/kawazrepos/Kawaz3rd/wiki/%E5%9B%B0%E3%81%A3%E3%81%9F%E3%81%A8%E3%81%8D%E3%81%AEQ&A)


## コードレビューで突っ込まれる時にありがちなこと

- インデント幅が違う
- 命名規則（クラスの命名など）
- 共通のプロパティでlessの関数を使わない


### ページ構成の全容がわからん

[進捗表兼ディレクトリ構造のドキュメント](https://docs.google.com/spreadsheets/d/1eLpOAZ59UCCzW6BdC5Pq3BQDUj7pz_ghx2ehirnesCI/edit?usp=sharing)


## ローカライズファイルについて

third-impactでは、DOM間の文章は日本語でそのまま書くのでは無く、一旦英語で書いてそれを日本語でローカライズ化させる、という方式です
（一部面倒になって日本語で書いてしまっている箇所もありますが……）

テンプレートファイル上の該当箇所


![ソースの該当箇所](https://raw.github.com/wiki/kawazrepos/Kawaz3rd/src/statics/img/developer-wiki/localize_html.png)

実際の表示

![実際の表示](https://raw.github.com/wiki/kawazrepos/Kawaz3rd/src/statics/img/developer-wiki/localize_design.png)


やり方についてはこちらを参照してください

[国際化の方法](https://github.com/kawazrepos/Kawaz3rd/wiki/%E5%9B%BD%E9%9A%9B%E5%8C%96%E3%81%AE%E6%96%B9%E6%B3%95)

ローカライズファイルはコンフリクトしやすいので、いじる際は他の作業者とpushするタイミングを注意するようにしましょう

