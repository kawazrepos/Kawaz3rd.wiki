# Kawaz Hubot

## できること

* hubotデフォルトタスク全部
* dev、stgのデプロイ
* MAGIによるバックアップ（使い方）

## 使い方

### 前提

Kawaz Slackの #third-dogma チャンネルでhubotにコマンドを送ることで利用可能

### デプロイ

```
kawaztan portal staging auto_deploy
```

```
kawaztan portal develop auto_deploy
```

### MAGI(調整中 まだ使えません)

```
kawaztan redmine production magi
```
```
kawaztan gitlab production magi
```
```
kawaztan portal production magi
```


## 作るときの資料とか

* https://github.com/aleszoulek/hubot-fabric
* http://blog.fumiz.me/2012/08/05/hubot-irc-bot-script/
* http://www.absolute-keitarou.net/blog/?p=1355