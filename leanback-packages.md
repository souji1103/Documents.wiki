# Packages

* 主要なものは app と widget

![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00002.jpg)

## android.support.v17.leanback.app
* http://developer.android.com/intl/ja/reference/android/support/v17/leanback/app/package-summary.html
* 高レベルなUI要素
* 十数種類の Fragment と少しの Helper

![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00000.jpg)

### Fragment
* XXXSupportFragment と XXXFragment の両方用意されているが機能は同じ
  * android.app.Fragment 系列と android.support.v4.app.Fragment 系列の両方が用意されている 
* BrowseFragment
  * 一覧
  * "fastlane"navigation(左カラム) の各1行と、右カラムの各ヘッダ(各行)が 1対1 対応する
* DetailsFramgent
  * 一番上のレイヤーに表示する概要、ユーザが操作による幾つかのアクション、或いは追加/関連アイテムから構成される
  * DetailsOverviewRow などの概要を表示する Row を慣例的に ObjectAdapter の最初の要素に渡す
* PlaybackOverlayFragment
  * 再生制御
  * PlaybackControlGlue と一緒に使うのがおすすめ
* SearchFragment
* GuidedStepFragment

## android.support.v17.leanback.widget

* http://developer.android.com/intl/ja/reference/android/support/v17/leanback/widget/package-summary.html
* 低レベルなUI要素

### ObjectAdapter
* 各データモデルのIF
* データモデルから対応するPresenterを生成する

### Presenter
* View を生成し、データをbindする
* 既存の Android の Adapter クラスに近い

### PresenterSelector


### DataModel
* Row
* ListRow

### View
### Action









# MVP

https://commons.wikimedia.org/wiki/File:Model_View_Presenter_GUI_Design_Pattern.png

# Flow





# Documents

* https://medium.com/building-for-android-tv/latest