AndroidStudioから、ローカルのChromeBookでのアプリ実行は、WiFi経由でのADBデバッグを行う。

必要なことは、

- ChromeOSの開発者モード化
- ファイアウォールの設定
- Android設定の開発者モード化
- ADBデバッグの許可
- adb-connect
- AndroidStudioでの確認
- ChromeBookのIPアドレスの確認

## ファイアウォール設定

1. Chromeブラウザ上で、 **Ctrl+Alt+T** を押してChrome OS端末を起動する
1. 「 **shell** 」と入力して、bash コマンドシェルを開始する

```
crosh> shell
chronos@localhost / $
```

## Android設定の開発者モード化

ADB デバッグを有効にするには、次のステップを実行します。

1. 画面の右下部にあるクロック アイコンをクリックします。
1. [Settings] をクリックします。
1. [Android Apps] セクションで、[Manage your Android apps in Settings] という行にある [Settings] リンクをクリックします。これにより、Android アプリの設定が表示されます。
1. [About device] をクリックします。
1. [Build number] を 7 回クリックして、デベロッパー モードに移行します。
1. ウィンドウの左上部にある矢印をクリックして、メインの [Settings] 画面に戻ります。
1. 新しい [Developer options] アイテムをクリックし、[ADB debugging] をアクティブにし、[OK] をクリックして、ADB デバッグを有効にします。

## Adbコマンドでの接続確認

Linuxの `ターミナル` アプリを起動。



```
{username}@penguin adb kill-server
{username}@penguin adb connect 100.115.92.2:5555
```

ChromeBook端末内からのadb接続をしたい場合、インターネットから使用したい

---

接続できない。

Wifiの問題？