AndroidStudioから、ローカルのChromeBookでのアプリ実行は、WiFi経由でのADBデバッグを行う。

必要なことは、

- ChromeOSの開発者モード化
- Android設定の開発者モード化
- シェルでのファイアウォールの設定
- ADBデバッグの許可
- adb-connectによる

## AndroidStudioからAbdへの接続方法

1. Chromeブラウザ上で、 **Ctrl+Alt+T** を押してChrome OS端末を起動する
1. 「 **shell** 」と入力して、bash コマンドシェルを開始する

```
crosh> shell
chronos@localhost / $
```