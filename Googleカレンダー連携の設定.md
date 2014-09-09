## Googleカレンダー連携の設定

### 1 GoogleカレンダーAPIの認証情報をセットする

![Google Developers Console](https://console.developers.google.com/)から`client_secret.json`を取得し、

`src/kawaz/config/gcal/client_secrets.json`に保存する。

(Create New Client ID > Installed Application > Other)

### 2 アクセストークンを取得する

```
python manage.py login_to_google_calendar_api
```

を実行する。認証用ページのURLが出てくるので、ブラウザでアクセスし、数字を入力する。

無事に完了すると、`src/kawaz/config/gcal/credentials.json`にアクセストークンが保存される


### 3 `GCAL_CALENDAR_ID`をセットする

`local_settings.py`の`GCAL_CALENDAR_ID`に同期用のGoogleカレンダーIDをセットする。

```
GCAL_CALENDAR_ID = (
    # 本番用カレンダーID
    "yourid@group.calendar.google.com"
)
```
