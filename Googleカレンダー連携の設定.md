## Googleカレンダー連携の設定

### 1 GoogleカレンダーAPIの認証情報をセットする

[Google Developers Console](https://console.developers.google.com/)から`client_secret.json`を取得し、

`src/kawaz/config/gcal/client_secrets.json`に保存する。

(Create New Client ID > Installed Application > Other)

アカウントはwebmaster@kawaz.org

### 2 アクセストークンを取得する

```
python manage.py login_to_google_calendar_api
```

を実行する。認証用ページのURLが出てくるので、ブラウザでアクセスし、数字を入力する。

無事に完了すると、`src/kawaz/config/gcal/credentials.json`にアクセストークンが保存される

### 3 認証情報を暗号化してコミットする

```sh
$ utils/encrypt-files <PASSWORD>
```

`PASSWORD`はseeleメンバーに聞くこと。
これで暗号化される。これで生成されたファイルをコミットする。

### 4 `GCAL_CALENDAR_ID`をセットする

`local_settings.py`の`GCAL_CALENDAR_ID`に同期用のGoogleカレンダーIDをセットする。

```
GCAL_CALENDAR_ID = (
    # 本番用カレンダーID
    "yourid@group.calendar.google.com"
)
```