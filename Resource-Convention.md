HobbyLoop는 [Resource Convention](https://jeroenmols.com/blog/2016/03/07/resourcenaming/)을 최대한 지향하려고 노력합니다.

## Basic Principle
모든 리소스는 아래 컨벤션을 따릅니다. 
> ``<WHAT>_<WHERE>_<DESCRIPTION>_<SIZE>``
- WHAT : 해당 리소스가 무엇을 나타내는지를 작성합니다. `` ex) MainActivity -> activity ``
- WHERE : 앱에서 어느곳에 포함되는지 작성합니다. `` ex) MainActivity -> main, ArticleDetailFragment -> articledetail ``
- DESCRIPTION : 어떤 UI 요소인지 작성합니다. `` ex) title, profile, name ``
- SIZE (optional) : 정확한 리소스 사이즈를 작성합니다. `` ex) 24dp, small ``

![image](https://user-images.githubusercontent.com/34837583/224657224-f0cb67cc-970d-4a52-b936-235a91357b8f.png)

<br>

## Layouts
> ``<WHAT>_<WHERE>``

#### WHAT Prefix
|Prefix|Usage|
|:---|:---|
|``activity_``|activity에서 사용되는 layout|
|``fragment_``|fragment에서 사용되는 layout|
|``view_``|CustomView에서 사용되는 layout|
|``item_``|List/RecyclerView/GridView에서 하나의 아이템으로 사용되는 layout|
|``layout_``|include 태그가 포함되어 재사용되는 layout|

#### Examples
- ``activity_main`` : MainActivity에 포함된 layout
- ``fragment_articledetail`` : ArticleDetailFragment에 포함된 layout
- ``view_menu`` : MenuView라는 커스텀 뷰에 포함된 layout
- ``item_article`` : ArticleRecyclerView에 포함된 하나의 아이템은 나타내는 layout
- ``layout_actionbar_backbutton`` : 액션바를 재사용하여 포함되도록 만드는 layout

<br>

## Drawables
> ``<WHAT>_<WHERE>_<DESCRIPTION>_<SIZE>`` or ``<WHAT>_all_<DESCRIPTION>_<SIZE>``
- 여러 곳에서 공통적으로 사용 시에는 WHERE 부분에 all을 대입한다.
- Size은 선택적으로 추가하면 됩니다.

#### WHAT Prefix
|Prefix|Usage|
|:---|:---|
|``btn_``|버튼으로 쓰이는 이미지|
|``ic_``|버튼이 아닌 그 외의 뷰에 보여지는 이미지|
|``bg_``|뷰의 배경을 지정하는 이미지|
|``img_``|실제사진이거나 아이콘 형태가 아닌 일러스트 형태의 이미지|
|``div_``|divier로 활용되는 이미지|

#### Selector 
- View의 상태에 따라 Drawable이 변경되어야 할 경우의 Drawable 네이밍은 아래처럼 작성한다.

|상태|Suffix|
|:---|:---|
|Normal|``_normal``|
|Pressed|``_pressed``|
|Focused|``_focused``|
|Disabled|``_disabled``|
|Selected|``_selected``|

#### Examples
- ``btn_call_normal.png`` : 전화걸기 버튼 이미지
- ``btn_call_pressed.png`` : 전화걸기 버튼 클릭 시 이미지
- ``btn_call.xml`` : 전화걸기 버튼 이미지의 selector.xml
- ``img_articledetail_placeholder.png`` : ArticleDetailFragment의 이미지의 placeholder를 나타내는 이미지
- ``all_infoicon.png`` : 공통으로 사용되는 info icon drawable
- ``all_infoicon_large.png`` : 공통으로 사용되는 info icon이지만 large 버전 drawable
- ``all_infoicon_24dp.png`` : 공통으로 사용되는 info icon이지만 24dp 사이즈인 drawable

<br>

## IDs
> ``<WHAT>_<WHERE>_<DESCRIPTION>``
- WHAT은 XML 요소를 가리킵니다.
- 보통 Android View는 아래와 같은 축약된 형태를 사용한다.
- View가 대문자가 1개일 경우는 모두 소문자를 사용한다. ``ex) Switch -> switch``
- 대문자가 여러개일 경우에는 Snake Case를 사용합니다. ``ex) MyCustomView -> my_custom_view``

#### WHAT Prefix
|Prefix|Usage|
|:---|:---|
|``TextView``|tv_|
|``ImageView``|iv_|
|``CheckBox``|cb_|
|``RecyclerView``|rv_|
|``EditText``|et_|
|``ProgressBar``|pb_|
|``FrameLayout``|fl_|
|``NestedScrollView``|nsv_|
|``Switch``|switch_|
|``MyCustomView``|my_custom_view|

#### Examples
- ``tablayout_main`` : MainActivity에 있는 TabLayout의 id
- ``imageview_menu_profile`` : MenuView에 있는 profile을 나타내는 ImageView의 id
- ``textview_articledetail_title`` : ArticelDetailActivity에서 title을 나타내는 TextView의 id

<br>

## Strings
> ``<WHERE>_<DESCRIPTION>`` or ``all_<DESCRIPTION>``
- What은 문자열 리소스에서는 중요하지 않고 Where이 중요하다.

#### Examples
- ``articledetail_title`` : ArticleDetailFragment의 title을 나타내는 string
- ``feedback_explanation`` : FeedbackFragment에서 explanation을 나타내는 string
- ``feedback_namehint`` : FeedbackFragment에서 name의 hint를 나타내는 string
- ``all_done`` : 공통적으로 "Done"을 나타내는 string

<br>

## Dimensions
> ``<WHAT>_all_<DESCRIPTION>_<SIZE>`` or ``<WHAT>_<WHERE>_<DESCRIPTION>_<SIZE>``
- 앱에서 Dimension의 별개로 정의를 할 수도 있습니다.
- 여러 군데에서 공통적으로 사용되면 Where에는 all을 사용합니다.
- 재사용이 되는 경우가 아니라면 ``16dp``와 같이 명시적으로 작성합니다.

#### WHAT Prefix
|Prefix|Usage|
|:---|:---|
|``width_``|width 너비(dp)|
|``height_``|height 높이(dp)|
|``size_``|width와 height 같은 경우 size로 표기(dp)|
|``margin_``|margin 마진(dp)|
|``padding_``|padding 패딩(dp)|
|``elevation_``|elevation (dp)|
|``textsize_``|text 크기 (sp)|

#### Examples
- ``height_all_toolbar`` : Toolbar의 높이
- ``textsize_all_medium`` : 모든 Text의 중간 크기
- ``size_menu_icon`` : Menu에서 사용하는 Icon의 크기
- ``height_menu_profileimage`` : Menu에서 사용하는 Profile Image의 높이

<br>

## Theme/Style
- Theme는 ``theme.xml``, Style은 ``style.xml``에 추가합니다.
- 1번만 사용되는 경우에는 Style은 별도로 만들지 않습니다.
- 모든 Style은 parent를 갖습니다.

#### Naming
- style의 이름은 parent의 이름패턴과 맞춥니다.
```xml
<style name=”Widget.HobbyLoop.Button” parent=”@style/Widget.AppCompat.Button”>
...
</style>
```
- parnet에서 일부 내용만 수정하고자 하는 경우, parent 이름 뒤에 달라진 내용을 추가합니다.
```xml
<style name="Theme.HobbyLoop.Transparent" parent="Theme.HobbyLoop">
...
</style>
```
- Base Style과 Theme의 경우 앞에 ``Base``를 붙입니다.
```xml
<style name="Base.Theme" parent="..." />
<style name="Base.Theme.Transparent">...</style>
<style name="HobbyLoopTheme" parent="Base.Theme">...</style>
<style name="HobbyLoopTheme.Transparent" parent="Base.Theme.Transparent" />

<style name="Base.TextAppearance.HobbyLoop" parent="...">...</style>
<style name="Base.TextAppearance.HobbyLoop.Headline">...</style>
<style name="TextAppearance.HobbyLoop.Headline1" parent="Base.TextAppearance.HobbyLoop.Headline">...</style>
<style name="TextAppearance.HobbyLoop.Headline2" parent="Base.TextAppearance.HobbyLoop.Headline">...</style>
```