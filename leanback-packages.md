# Packages

* 先ず押さえるは app と widget

![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00002.jpg)

## android.support.v17.leanback.app
* http://developer.android.com/intl/ja/reference/android/support/v17/leanback/app/package-summary.html
* 高レベルなUI要素
* 十数種類の Fragment と少しの Helper

![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00000.jpg)

### Fragment
* XXXFragment と XXXSupportFragment の両方が用意されているが同じもの
  * android.app.Fragment 系列と android.support.v4.app.Fragment 系列の違い 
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
![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00005.jpg)
* 各データモデルに対するIF
* concrete class の ArrayObjectAdapter を使う事が殆ど

### Presenter
![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00003.jpg)
* View を生成し、データをbindする
* 既存の Android の Adapter に近い

### PresenterSelector
![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00006.jpg)
* ObjectAdapter から取得した Object に対応する Presenter を決定する
* 一般に使われるのは以下の2つ
  * SinglePresenterSelector
  * ClassPresenterSelector
* PresenterSelector を継承した自作 Selector を作る例
  * ObjectAdapter が持っているデータモデルは全て同じ型だが、特定の field の値を見て View を出し分ける場合
    * 型は同じであるので ClassPresenterSelector では対応出来ない

### データモデル
![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00004.jpg)
* Row のサブクラスなど
* Presenter と 1対1 にするのが基本
  * ListRow → ListRowPresenter
    * 水平方向のアイテムのリストを表現するために、ObjectAdapter を必要とする

### View
* ViewGroup のサブクラスでコンテナとなるもの
  * ListRowView
* RecyclerView コンテナ内の実際にレンダリングしているView
  * HorizontalGridView

### Action
![](https://github.com/souji1103/Documents/wiki/images/androidtv/ss00007.jpg)
* プレイバックコントロールビューで使われる

# Flow

## Model-View-Presenter
* https://commons.wikimedia.org/wiki/File:Model_View_Presenter_GUI_Design_Pattern.png
* leanback の場合には Model と Presenter の間に ObjectAdapter が入る


## 


## ex

```java
public class MainFragment extends BrowseFragment {
private void buildRowsAdapter() {
    mRowsAdapter = new ArrayObjectAdapter(new ListRowPresenter());

    for (int i = 0; i < NUM_ROWS; ++i) {
        ArrayObjectAdapter listRowAdapter = new ArrayObjectAdapter(
                new StringPresenter());
        listRowAdapter.add("Media Item 1");
        listRowAdapter.add("Media Item 2");
        listRowAdapter.add("Media Item 3");
        HeaderItem header = new HeaderItem(i, "Category " + i, null);
        mRowsAdapter.add(new ListRow(header, listRowAdapter));
    }

    mBrowseFragment.setAdapter(mRowsAdapter);
}
}
```

### BrowseFragment.setAdapter に ObjectAdapter をセットするところがゴール

概要
```java
BrowserFragment.setAdapter(ObjectAdapter);
```

コード
```java
ArrayObjectAdapter rowsAdapter = new ArrayObjectAdapter(new SinglePresenterSelector(new ListRowPresenter()));
setAdapter(rowsAdapter);
```

* ObjectAdapter には各行に対応するデータモデルを add する必要があるので、ArrayObjectAdapter を使う
* 各行に対応するデータモデルから、水平方向にアイテムのリストを生成する必要があるため、データモデルには ListRow を使い、Presenter は ListRowPresenter を使う

概要
```java
rowsAdapter.add(ListRow-A);
rowsAdapter.add(ListRow-B);
```

コード
```java
for(){
    ArrayObjectAdapter listRowAdapter = new ArrayObjectAdapter(cardPresenter);
    rowsAdapter.add(listRowAdapter);
}
```

# Documents

* https://medium.com/building-for-android-tv/latest