# Packages

* 先ず押さえるは app と widget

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
  * "fastlane" navigation (左カラム) の各1行と、右カラムの各ヘッダ(各行)が 1対1 対応する
* DetailsFramgent
  * 一番上のレイヤーに表示する"概要(overview)"、ユーザの操作による幾つかのアクション、追加/関連アイテム、などから構成される
  * DetailsOverviewRow などの overview を表示する Row を慣例的に ObjectAdapter の最初の要素に渡す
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
* 用意されている concrete class は以下の3つ
  * ArrayObjectAdapter
  * SparseArrayObjectAdapter
  * CursorObjectAdapter

### Presenter
* View を生成し、データをbindする
* 既存の Android の Adapter に近い

### PresenterSelector
* ObjectAdapter から取得した Object に対応する Presenter を決定する
* 一般に使われるのは以下の2つ
  * SinglePresenterSelector
  * ClassPresenterSelector
* PresenterSelector を継承した自作 Selector を作る例
  * ObjectAdapter が持っているデータモデルは全て同じ型だが、特定の field の値を見て View を出し分ける場合
    * 型は同じであるので ClassPresenterSelector では対応出来ない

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