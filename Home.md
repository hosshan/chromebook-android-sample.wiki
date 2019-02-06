Chromebook向けのAndroidアプリの開発と、ChromebookでのAndroidアプリの開発についてまとています。
それぞれ、主にCodelabsや参考サイトをまとめた内容となります。

## Index

* 01_ChromeOSのアプリデバッグ方法
* 02_ChromeOS上でのAndroidアプリの開発
* 03_Google Codelabs
* 04_ウィンドウ・レイアウトサポート
* 05_入力サポート

# ChromeOSとは

Linuxをベースに、Googleが開発しているOSで、ラップトップ（Chromebook）やデスクトップ（Chromebox）向けに提供されている。

## 簡単な歴史：

- 2009年：Google Chrome OSのオープンソース版である「Chromium OS」（クロミウム・オーエス）のソースコードを公開
- 2016年 Google I/O：Androidアプリのサポートを発表
- 2018年 Google I/O：Linuxのサポートを発表（現在も、beta状態）

## AndroidからみたChromebookの特徴

![AndroidからみたChromebookの特徴](https://github.com/Reyurnible/chromebook-android-sample/blob/master/images/android_specific_chrome.png)

## ChromeOSとAndroidの差分について

ChromeOS -> Androidアプリに合わせている部分

![ChromeOS->Android](https://github.com/Reyurnible/chromebook-android-sample/blob/master/images/chromeos_to_android.png)

Androidアプリ -> ChromeOSに合わせている部分

![Android->ChromeOS](https://github.com/Reyurnible/chromebook-android-sample/blob/master/images/android_to_chromeos.png)

以下のページで、ChromeOS独自の対応について説明

* 04_ウィンドウ・レイアウトサポート
* 05_入力サポート

## ChromeOSでのAndroidアプリのデバッグについて

![デバッグ全体像](https://github.com/Reyurnible/chromebook-android-sample/blob/master/images/debug_all.png)

以下で説明

- 01_ChromeOSのアプリデバッグ方法
- 02_ChromeOS上でのAndroidアプリの開発