# 公式にAndroid開発サポート後のやりかた（推奨）

ChromeOSを開発者モードにし、セキュリティなどのリスクを追わなくてもAndroidStudioのインストールなどの開発環境の構築ができるようになりました。
詳しくは、下記の公式ページを参照

https://developer.android.com/topic/arc/development-environment?hl=ja

# 公式にAndroid開発サポートをする前のやり方

## 主な手順

- ChromeOSの開発者モード化
- GooglePlayの利用規約に同意
- Android設定の開発者モード化
- ADBデバッグの許可
- （↑までは、[ChromeOSでのアプリデバッグ方法](https://github.com/Reyurnible/chromebook-android-sample/wiki/ChromeOS%E3%81%A7%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E6%96%B9%E6%B3%95)を参照）
- Linuxの有効化
- AndroidStudioのインストール
- ファイアウォールの設定
- 端末のAndroidStudioからの接続

## Linuxの有効化

参考サイト：https://developer.android.com/topic/arc/studio

## AndroidStudioのインストール 

ChromeOSでのAndroidStudioのインストール

AndroidStudioの起動

「 **./android-studio/bin/studio.sh** 」

## ファイアウォール設定

1. Chromeブラウザ上で、 **Ctrl+Alt+T** を押してChrome OS端末を起動する
1. 「 **shell** 」と入力して、bash コマンドシェルを開始する

```
crosh> shell
chronos@localhost / $
```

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