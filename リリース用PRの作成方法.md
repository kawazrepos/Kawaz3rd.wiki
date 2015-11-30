リリース用Pull Requestは[git-pr-release](https://github.com/motemen/git-pr-release)というgemを用いて作成しています。

# インストール

```sh
$ [sudo] gem install git-pr-release
```

# 初期設定

https://github.com/settings/tokens 

ここからトークンを取得して設定

```
$ git config --global pr-release.token <yourtoken>
```

# リリースPRの作成方法

Kawaz3rdのrootで`git-pr-release`を実行するとdevelop->masterのPRが自動作成される

# テンプレートの変更

以下のファイルを変更

https://github.com/kawazrepos/Kawaz3rd/blob/develop/utils/pr-release-template.html.erb