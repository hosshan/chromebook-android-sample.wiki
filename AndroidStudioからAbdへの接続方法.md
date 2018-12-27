AndroidStudioから、ローカルのChromeBookでのアプリ実行は、WiFi経由でのADBデバッグを行う。

必要なことは、

- ChromeOSの開発者モード化
- シェルでのファイアウォールの設定
- ChromeBookのIPアドレスの確認
- Android設定の開発者モード化
- ADBデバッグの許可
- adb-connectによる

## ChromeOSのファイアウォール設定

1. Chromeブラウザ上で、 **Ctrl+Alt+T** を押してChrome OS端末を起動する
1. 「 **shell** 」と入力して、bash コマンドシェルを開始する

```
crosh> shell
chronos@localhost / $
```

ADB デバッグの有効化

ADB デバッグを有効にするには、次のステップを実行します。

画面の右下部にあるクロック アイコンをクリックします。
[Settings] をクリックします。
[Android Apps] セクションで、[Manage your Android apps in Settings] という行にある [Settings] リンクをクリックします。これにより、Android アプリの設定が表示されます。
[About device] をクリックします。
[Build number] を 7 回クリックして、デベロッパー モードに移行します。
ウィンドウの左上部にある矢印をクリックして、メインの [Settings] 画面に戻ります。
新しい [Developer options] アイテムをクリックし、[ADB debugging] をアクティブにし、[OK] をクリックして、ADB デバッグを有効にします。

---

接続できない。

Wifiの問題？