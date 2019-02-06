Chromebook向けのAndroidアプリの開発と、ChromebookでのAndroidアプリの開発についてまとています。
それぞれ、主にCodelabsや参考サイトをまとめた内容となります。

## Index

* [01_ChromeOSのアプリデバッグ方法](https://github.com/Reyurnible/chromebook-android-sample/wiki/01_ChromeOS%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E6%96%B9%E6%B3%95)
* [02_ChromeOS上でのAndroidアプリの開発](https://github.com/Reyurnible/chromebook-android-sample/wiki/02_ChromeOS%E4%B8%8A%E3%81%A7%E3%81%AEAndroid%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%96%8B%E7%99%BA)
* [03_Google Codelabs](https://github.com/Reyurnible/chromebook-android-sample/wiki/03_Google-Codelabs)
* [04_ウィンドウ・レイアウトサポート](https://github.com/Reyurnible/chromebook-android-sample/wiki/04_%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6%E3%83%BB%E3%83%AC%E3%82%A4%E3%82%A2%E3%82%A6%E3%83%88%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88)
* [05_入力サポート](https://github.com/Reyurnible/chromebook-android-sample/wiki/05_%E5%85%A5%E5%8A%9B%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88)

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