AndroidStudioから、ローカルのChromeBookでのアプリ実行は、WiFi経由でのADBデバッグを行う。

必要なことは、

- ChromeOSの開発者モード化
- ファイアウォールの設定
- Android設定の開発者モード化
- ADBデバッグの許可
- 端末のAndroidStudioからの接続
- 他PCのAndroidStudioからの接続
    - ChromeBookのIPアドレスの確認
    - AndroidStudioでの確認

## ChromeOSの開発者モード化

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

## 他PCのAndroidStudioからの接続

別のPCから、ChromebookにUSB接続してAndroidStudioでデバイス確認を行うと `100.115.92.2:5555` が表示されるがそれは外部PCからは接続できないので注意。

### ChromebookのIPを確認する

ChromeOS情報のchronosユーザーのターミナル（`ctrl+alt+T` + shell）上で、「 **ip -4 a** 」と入力。

```
chronos@localhost / $ ip -4 a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: arcbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    inet 100.115.92.1/30 brd 100.115.92.3 scope global arcbr0
       valid_lft forever preferred_lft forever
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    inet 192.168.128.100/24 brd 192.168.128.255 scope global wlan0
       valid_lft forever preferred_lft forever
6: vmtap0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UNKNOWN group default qlen 1000
    inet 100.115.92.5/30 brd 100.115.92.7 scope global vmtap0
       valid_lft forever preferred_lft forever
```

一番下の、vmtap0のIPの**5555**番ポートで別のPCから `adb connect` できる。

```
$adb connect 192.168.0.32:5555
```

あとは、いつも通り起動確認のダイアログがでるのでOKをクリックする。

