## 主な手順

- ChromeOSの開発者モード化
- ファイアウォールの設定
- GooglePlayの利用規約に同意
- Android設定の開発者モード化
- ADBデバッグの許可
- （↑までは、[ChromeOSでのアプリデバッグ方法](https://github.com/Reyurnible/chromebook-android-sample/wiki/ChromeOS%E3%81%A7%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E6%96%B9%E6%B3%95)を参照）
- Linuxの有効化
- AndroidStudioのインストール
- 端末のAndroidStudioからの接続

## Linuxの有効化

## AndroidStudioのインストール 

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