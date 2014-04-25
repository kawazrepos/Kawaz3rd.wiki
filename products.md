# Product

*Product*は完成作品を管理するアプリケーションである。

Projectとは基本的に独立しているが、Projectと紐付けることも可能である。

このアプリは、Kawaz2ndにおいても企画段階は存在したが「もう面倒だから良いじゃん」みたいな誤った判断によりエターナったアプリである。

今思えば、外部にKawaz作品を知らしめるために非常に重要なアプリケーションだったと言っても過言ではない。


# Kawaz2ndによる問題点

- 初めて来た人がまずどこにゲームがあるかわからない
- 完成済みのプロジェクトと、未完成のプロジェクトが混在していてわかりにくい
- プロジェクトページのデザインがごちゃごちゃしている
- プラットフォーム別の絞り込みがしにくい

などの問題点が多い。そのため、Kawaz3rdではトップページに大きくProductを表示し、来訪者に見せられるようにしたい。

逆に言えば、Product以外のコンテンツは目立たなくても良い。（ブログ、イベント、プロジェクト）

# フィールドの仕様（企画）

型はDjangoのFieldモデルに対応。備考がない場合は必須

## products.product

プロダクトモデルである。

|フィールド名| 型 | 概要 | 備考 |
|------------------|--------|-----------------------------------|--------|
| title               | Char | 作品タイトル                   |          |
| slug              | Slug  | 作品ID                             |          |
| advertisement_image | ImageField | Kawazポータルトップに来るイメージ画像。スクリーンショットとは別（後述） | |
| trailer           | URL   | トレーラー用URL。YouTubeのURLを入力しておくとトレーラーが埋め込まれる。Google Playなどに近い |未指定可能 |
| description | Markup | 概要。作品紹介 | |
| platforms      | ManyToMany(Platform) | 対象プラットフォーム | 事前にNervが用意した物から複数選択可能 |
| categories     | ManyToMany(Category) | ゲームのカテゴリ | 事前にNervが用意した物から複数選択可能 |
| project          | ForeignKey     | 元のプロジェクト | 未指定可能 |
| created_at    | datetime          | 作成日                   | 自動指定    |
| update_at      | datetime         | 更新日                   | 自動指定   |
| administrators | ManyToMany(Persona) | 管理者 | 基本的にお客さんからは誰が作ったかはどうでもいい情報なので、内部メンバーにしか見えない |

## products.package

ゲームのバイナリやURLを格納するモデルである。モデル名微妙かも？

|フィールド名| 型 | 概要 | 備考 |
|------------------|--------|-----------------------------------|--------|
|  label              | Char | パッケージ名                   |          |
|  platform       | ForeignKey(Platform) | 対象プラットフォーム | 未指定可能 |
|  file                | FileField | ファイル | URLが指定されていれば未指定可能 |
| url                  | URL        | アップロードページへのURL | ファイルが指定されていれば未指定可能 |
| version           | Char       | バージョン名                          | 空白文字可能 |
| product          | ForeignKey(Product) | プロダクト |   |
| download         | PositiveInteger     | ダウンロード数 |                           |

GithubのReleaseのイメージに近いかも

Productに複数のパッケージが紐付くイメージ。

例えば、Windows版、Mac版などはfileとしてアップロードし、iPhoneやAndroidはStoreへのリンクを貼ると言ったことが可能。
複数バージョンの配布も可能。

## products.platform

|フィールド名| 型 | 概要 | 備考 |
|------------------|--------|-----------------------------------|--------|
|  label              | Char | プラットフォーム名                   |          |
|  icon               | ImageField | Platformのfavicon |       |

Nervが追加可能。例えば「Mac」、「Windows」、「iPad」などと大まかな分類。これにより、ユーザーが絞り込み可能。さらに細かい動作環境については、プロダクトのdescriptionでまかなって貰う。

## products.screenshot

|フィールド名| 型 | 概要 | 備考 |
|------------------|--------|-----------------------------------|--------|
|  image              | ImageField | スクリーンショット |       |
|  product               | ForeignKey(Product) | Product |       |

ゲームのスクリーンショット。各プロダクトに複数枚登録可能にして、カルーセルなどでまとめて閲覧できるようにする。App Storeの下の方のイメージに近い

## products.category

ジャンルを管理するモデル

|フィールド名| 型 | 概要 | 備考 |
|------------------|--------|-----------------------------------|--------|
|  label              | Char | ジャンル名                   |          |
|  description               | CharField | ジャンルの説明 |       |

基本的にProjectのカテゴリと同様。というか、これを作らずにProjectのカテゴリと共用してしまってもいい感じがする。

# 要議論

あくまでアイディア。たぶん乗らないのが多い

## トップページへの表示順

2ndのランダム表示は最悪だった。また配布形態が異なるため、人気順などで自動的にソートさせるのも難しい。

### 案1

各productにdisplay_mode的なフィールドを持たせて、運営が好きに並び替えられるようにする。

例えばこんな感じ

|value | description |
|------|-------------|
|advertisement | advertisement_imageがトップ上部のカルーセル内に表示される |
|pickup        | advertisement_imageがトップページにグリッド上に表示される |
|text          | ゲーム名のリンク + 小さなadvertisement_imageがトップページに表示される                 |
|normal        | トップページには表示されずに、See More内にadvertisement_imageが表示される |

名前は適当。Nerv権限で自由に表示を変えられるようにしたい。

## Press情報の扱い by @meyco

- Pressなどの掲載情報を扱えるようにしたい？

or

- Descriptionに勝手に書いて貰うようにする


前者のメリットとしては「掲載ページまとめ」ページを作るのが非常に楽になる。例えばURLを入力すると勝手にタイトル取ってきてリンク貼るとか･･････。

## カテゴリの扱い

前述の通り。Projectのモノを使い回せるようにすべき？複数選択可能にしたい。

## AppStore / Google Play専用のsyntax

URL入力したら自動的にbadgeをembedして欲しい感じある･･････

## i18n

例えば『Wave Weaver』などは、日本語英語両対応してリリースしているので、productだけでもその辺のローカライズ機構があると嬉しい感じある。（あとでよい）