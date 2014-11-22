## No such table XXXXと出る

データベースのスキーマが足りてない

```
$ python manage.py init_database
```

## No module named XXXと出る

必要なモジュールが足りてない

```sh
$ pip install -r config/requirements.txt
```

## ↑をやっても上手く行かない

とりあえず打っておいて損はないから試す

```sh
$ pip install -r config/requirements-production.txt
$ pip install -r config/requirements-test.txt
```

## GCAL_EVENT_MODELがないと言われる

```sh
django.core.exceptions.ImproperlyConfigured: GCAL_EVENT_MODEL is required to be specified
```

エラーがわかりにくいが、gpgによる鍵の復号が必要

https://github.com/kawazrepos/Kawaz3rd/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89-for-Mac-OS-X#%E9%8D%B5%E3%81%AE%E5%BE%A9%E5%8F%B7

## migrationやサーバー起動時に`unknown locale: UTF-8`とか言われる

参照

https://github.com/kawazrepos/Kawaz3rd/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89-for-Mac-OS-X#caseinsensitive%E5%AF%BE%E5%BF%9C

## 上記に該当しないけど何かおかしい

とりあえずsubmodule更新だ

```sh
$ git submodule init
$ git submodule update
```
