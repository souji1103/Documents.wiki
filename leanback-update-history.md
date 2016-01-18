# release notes
http://developer.android.com/intl/ja/tools/support-library/index.html

# 21 (2014/10)
leanback initial release

# 22 (2015/03)

## 22.0
* ListRowPresenter.set(get)RecycledPoolSize
  * キャッシュ量を設定できる？
* layout
* PlaybackOverlayFragment
  * play and pause media key events
* BrowseFragment と DetailsFragment に Enter と Return のトランジション
* ArrayObjectAdapter.replace
  * 比較して異なっていたら変更して notifyItemRangeChanged してくれる

## 22.1

* GuidedStepFragment, GuidanceStylist and GuidedActionsStylist

# 23 (2015/08)

## 23.0

http://developer.android.com/intl/ja/sdk/support_api_diff/23/changes.html

* App Recommendation Support library for TV
  * > com.android.support:recommendation:23.1.0
* v17 Preference Support library for TV
  * android.support.v17.preference
  * > com.android.support:preference-leanback-v17:23.1.0
* FullWidthDetailsOverviewRowPresenter / FullWidthDetailsOverviewRowPresenter.ViewHolder


## 23.1
* GuidedStepFragment
  * SupportLibrary 化
  * 既にあるコンテンツの上に表示
* SearchFragment 
  * Annotation
* VerticalGridFragment
  * staggered slide transition
