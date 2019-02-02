ChromeOSでのAndroidStudioのインストール

AndroidStudioの起動

「 **./android-studio/bin/studio.sh** 」


## 端末のAndroidStudioからの接続

Linuxの `ターミナル` アプリを起動。

```
{username}@penguin adb kill-server
{username}@penguin connect_adb
```

`connect_adb` は、AndroidStudioのインストール時に.bashrcに、以下のように登録されている関数。

```
function connect_adb() {
    adb connect 100.115.92.2:5555
}
```