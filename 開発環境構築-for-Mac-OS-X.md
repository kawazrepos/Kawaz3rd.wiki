# 開発環境構築 for Mac OS X

## Xcodeのインストール

Xcodeの最新版を`Mac App Store`から導入してください

## Command Line Toolのインストール

```sh
$ xcode-select --install
```

ダイアログが出るのでインストールをクリックしましょう

## Homebrewのインストール

ソフトウェアのインストールにHomebrewの利用を推奨しています。
導入していない方は、下記のように導入してください。

```sh
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

また、Homebrewの拡張である`Homebrew Cask`が非常に秀逸なのでこれも紹介します。

Homebrew CaskはGUIアプリのインストールをHomebrewと同じインターフェイスで行えるようにするものです。
後ほど、これを使ってIDEなどを導入します。

```sh
$ brew tap phinze/cask # Install Homebrew Cask
$ brew install brew-cask 
```

## 依存ライブラリのインストール

Python製の画像処理ライブラリ`Pillow`を使うために必要な依存ライブラリを導入します。
全部Homebrewで入るので一発でOK

c.f. [Installation — Pillow v2.4.0 (PIL fork)](http://pillow.readthedocs.org/en/latest/installation.html#mac-os-x-installation)

```sh
$ brew install libtiff libjpeg webp little-cms2
```

## pyenv, pyenv-virtualenvのインストール

`Kawaz`では、Python環境の構築に`pyenv`の利用を強くオススメしています。

`Homebrew`で導入するのが楽でオススメです

```sh
$ brew install pyenv
$ brew install pyenv-virtualenv
$ echo 'if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi' >> ~/.bash_profile
$ source ~/.bash_profile
$ which pyenv
> /usr/local/bin/pyenv
```

## Python 3.3.5のインストール

`Kawaz3rd`は現時点でPython3.3.5での開発を前提にしております。

```sh
$ pyenv install 3.3.5
$ pyenv global 3.3.5
```

## リポジトリのclone

Githubからリポジトリをcloneしましょう。

```sh
$ cd ~/
$ git clone -b develop --recursive git@github.com:kawazrepos/Kawaz3rd.git
```

### TIPS : hubの導入

今後、Pull Requestを送ったり、簡単にcloneするために`hub`というgit拡張の導入を強くオススメしています

```sh
$ brew install hub
```

導入することで、cloneやPull Requestが楽に行えるようになります。特にこの辺はよく使うので便利です

```sh
$ git clone kawazrepos/Kawaz3rd # リポジトリをclone
$ git pull-request -b develop # 現在のブランチからdevelopへのPull Request作成
$ git pull-request -b develop -i <issue_number>  # 同上。さらにissueに紐付ける
```

## virtualenvの作成

`pyenv`を用いてvirtualenvを作成します。virtualenvを作成しておくと、ライブラリなどの環境がカプセル化でき、他の環境を汚さずにプロジェクトごとにライブラリを管理することができて便利です。

```sh
$ cd Kawaz3rd
$ python --version # バージョンが正しいか確認する
> Python 3.3.5
$ pyenv virtualenv kawaz
$ pyenv local kawaz
$ pyenv virtualenvs # virtualenvが適応されているか確認する
> * kawaz
```

こうすることで、リポジトリルートに`.python-version`が作成されます。これにより、このディレクトリ以下の階層では常に`kawaz`のvirtualenvが利用されます

## 依存ライブラリのインストール

Pythonのパッケージ管理ツールである`pip`を用いてインストールします。`pyenv`を利用すると最初から`pip`が利用できます。お便利ですね。

```sh
$ pip install -r config/requirements-django.txt
$ pip install -r config/requirements.txt
$ pip install -r config/requirements-test.txt
$ pyenv rehash
```

`django`は`tox`を使用する関係で、個別に導入する必要があります。何とかしたい。

## テストの実行

念のため、今から利用しようとしているKawazのバージョンが正しいかを確認するためにテストを実行します。

正常に環境が構築できていれば、テストが全て通るはずです。

```sh
$ python manage.py test kawaz
> Creating test database for alias 'default'...
> .................................................................................................................................................
> ----------------------------------------------------------------------
> Ran XXX tests in X.XXXs

> OK
> Destroying test database for alias 'default'...
```

## データベースの初期化

```sh
$ cd ~/Kawaz3rd
$ python manage.py init_database
```

これを実行すると、以下の操作をまとめて行ってくれます

- databaseの初期化
- fixtureの読み込み
- RecentActivityの取得

## 辞書のコンパイル

Kawazポータルは基本は英語になっていますが、日本語向けの辞書が用意されています。

以下のコマンドを実行すると辞書をコンパイルできます

```
$ python manage.py compilemessages
```

## LESS/CoffeeScriptの導入

`django-compress`でLESSやCoffeeScriptを使ったビルドを行うために導入が必要です。

以下のインストラクションを行ってください

https://github.com/kawazrepos/Kawaz3rd/wiki/%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88%E3%82%B5%E3%82%A4%E3%83%89%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83-for-Mac-OS-X

## 鍵の復号

Google CalendarやTwitter連携を使うためにAPIキーを復号する必要があります。

リポジトリには暗号化されたAPIキーが含まれていて、復号には復号用のパスワードが必要です。

復号用パスワードは、KeePassに入っているので、ゼーレに聞いてください。

```sh
$ brew install gpg
$ cd kawaz3rd
$ ./utils/decrypt-files $PASSWORD
```

複合後、`config/activities`などに`.json`ファイルが生成されていれば正常です。

## CaseInsensitive対応

`django-admindoc`というプラグイン、Mac OS X限定で、エラー吐いて死ぬという問題がある。

http://patrick.arminio.info/blog/2012/02/fix-valueerror-unknown-locale-utf8/

以下のコマンドを打ち込み、以下のようなエラーが出たら、お使いの環境では上手く動かないので、別途設定が必要。

```sh
$ python -c 'import locale; print(locale.getdefaultlocale());'
ValueError: unknown locale: UTF-8
```

上記のようなエラーが出た場合、`~/.bash_profile`などに以下のような設定を追記してください。

```sh
export LANG="ja_JP.UTF-8"
export LC_COLLATE="ja_JP.UTF-8"
export LC_CTYPE="ja_JP.UTF-8"
export LC_MESSAGES="ja_JP.UTF-8"
export LC_MONETARY="ja_JP.UTF-8"
export LC_NUMERIC="ja_JP.UTF-8"
export LC_TIME="ja_JP.UTF-8"
export LC_ALL=
```

## サーバーの起動

```sh
$ honcho start -f config/Procfile.dev
```

これを実行すると

- Kawaz3rdの起動(`python manage.py runserver`)
- LiveReloadの起動

が同時に実行されます。

これで正常にKawazが動き出します！

`http://localhost:8000`にアクセスするとKawazが表示されるはずです。

`honcho`はサーバーやデータベースと言ったサービスをまとめて起動することができるユーティリティです。

RubyのWeb開発をされている方は`foreman`をご存じかも知れませんが、それのPython実装になっています。

## PyCharmの導入

開発用のIDE(統合開発環境)として`PyCharm`の利用をオススメしています。

PyCharmには、完全無料で利用できるPyCharm Community Editionと、年額のサブスクリプションライセンスであるProffesionalが存在します。学生は年額$30ぐらいで購入できるので、Professional版の購入を推奨します。

先ほど紹介した`Homebrew Cask`を利用すれば、これもコマンド一発で導入できます。

```sh
$ brew cask install pycharm-ce # Community Edition
$ open "~/Application/PyCharm CE.app"
```

or

```sh
$ brew cask install pycharm
$ open ~/Application/PyCharm.app
```


## Adminページの利用

`http://localhost:8000/admin`でAdminページの利用ができます。

ID/passwordは、データベースの初期化時に設定したものを利用してください。

## デバッグ用のfixtureの導入

デバッグ用にテストデータが用意されています。

```sh
$ python manage.py loaddata debug
```

でfixtureを導入できます。

ただし、Fixtureを導入すると、初期化の時に作ったユーザーデータが上書きされ、テスト用のユーザーが作成されてしまいます。
そのため、作成したユーザーに変わって、fixtureのユーザーでログインしてデバッグしてください。
adminページに入るには、ユーザー名:system、パスワード:passwordでログインできます。

# 一度構築した開発環境を更新する

## developをpullする

最新版は develop ブランチに実装されています。

```sh
$ git checkout develop
$ git pull
```

これで最新版が入ります。

## 依存ライブラリを入れ直す

サーバーサイドエンジニアの気分により、必要なライブラリが変わる可能性があります。

その場合、下記を再実行してください。

```sh
$ pip install -r config/requirements.txt
```

## DBを作り直す

最新版ではスキーマが変更されている可能性があります。何かおかしかったらDBを作り直しましょう

```sh
$ rm db.sqlite3 # 元のDBを削除する
$ python manage.py migrate
$ python manage.py loaddata production
$ python manage.py loaddata debug
```

また、syncdb用のお便利スクリプトを作りました。

```sh
$ python manage.py init_database
Do you want to delete this file? [Y/other]
```

これを実行すると、既存のdb.sqlite3を削除し、新しくmigrateしてfixtureを読み込んでくれます。

## FAQ

### PyCharm上でvirtualenvを認識して名前解決したい

PyCharm > Preferences > Project Interpreter > Python Interpreterで、`~/.pyenv/versions/kawaz/bin/python`を指定すれば良いのですが、このままでは正常に動きません。

理由として、virtualenv環境以下のbinは、各バージョンのPythonへのsymlinkとなっており、これをそのまま読み込ませると、virtualenvs以下のライブラリをPyCharmが認識してくれないという問題が発生します。

非常にdirtyな解決策ですが、*実体をvirtualenv下にコピーする*ことで解決します。

```sh
$ cd `pyenv root`/versions # ~/.pyenv/versions
$ cp -f 3.3.3/bin/python kawaz/bin/python3.5
```