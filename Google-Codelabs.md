## [ChromeOS Resizing](https://codelabs.developers.google.com/codelabs/chromeos-resizing/index.html?index=..%2F..index#0)

- Manage State
    - State(ViewModel)
        - ViewModelを使用したState管理。ViewModelとLiveDataを使用して簡単にデータ管理ができるという話。
    - State(SavedInstanceState)
        - ViewModelを使用できない場合、savedInstanceStateで処理してねという話。
        - 値の格納と、呼び出しの順番などいろいろと辛いことが多いのでできれば使いたくない。。。
- Adapt to different window size
    - MultipleLayouts
        - Phone in portrait (layout/activity_main.xml)
        - Phone in landscape (layout-land/activity_main.xml)
        - Tablet in portrait (layout-w600dp/activity_main.xml)
        - Tablet in landscape (layout-w800dp-land/activity_main.xml)
    - LayoutChange animation
        - [ConstraintLayoutStates](https://riggaroo.co.za/constraintlayout-constraintlayoutstates/)を使用したアニメーション
        - 使用可能なのは、ConstraintLayoutのv2.0から
        - ActivityのonConfigurationChangedを検知してゴリゴリやる必要ある
    - Popup Window
        - DisplayMetricsの話：
            - "Resources.getSystem().displayMetrics" だとダメ。resources.displayMetricsを使用する。（あとで調べる）
        - DialogとToastではどのような表示になるのか実験してみたた。それぞれ興味深い結果になったので、まとめる。

|      | リサイズ対応 | その他 |
|:-----|:----------:|:-----:|
| PupupWindow | ☓ | 表示後のサイズ変更は自分で行う必要がある |
| Toast | △ | 端末の画面を基準として、表示が行われる。固定サイズ |
| Dialog | ○ | 画面内に表示され、リサイズにもしっかりと追従する |

## [Optimized for ChromeOS](https://codelabs.developers.google.com/codelabs/optimized-for-chromeos/index.html?index=..%2F..index#0)

- **Handle keyboard input including**
    - Enter key
    - Arrow keys
    - Selected Item Highlight Color
        - selecter-listがうまくきかない。。。
    - Ctrl- Based Shortcuts
        - dispatchKeyShortcutEventを使用する
        - hasModifiersで同時押しを検知する。shit + ctrlなどは、or演算
    - Right Click
        - Activity, Fragment : registerForContextMenu
        - View : View.setOnContextClickListener
    - Tooltip
        - Show help when longpressed view.
- Drag and Drop
    - Mouse Hover Effect
    - Drop Support
    - Drag Support
        - アプリ内のドラッグアンドドロップサポートしかなかった。他のアプリへのDragのサポートはどうすればいいかを別途調べる
- Preserve state with Architecture Components
    - Lifecycleの話、画面リサイズ時の値保持の話
       - デバッグメニューでリサイズ設定をオンにしないと行けない話をここにいれる
    - ViewMode
    - LiveData

### 作成したもの

- [TODO] めんどくさいFocus指定をConstraintLayoutの指定から自動で行うFocusGroup： https://gist.github.com/Reyurnible/a93d6d1c563837e52b52300449d8b2d5