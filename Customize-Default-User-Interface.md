Even if you are using the AppVirality's default UI, you can still customize it as per your choice. There are many properties like campaign image, background color, text color etc, which you can set from the AppVirality dashboard, in addition to that you can further customize it using the custom style attributes in the AppViralityUI project.

You must either use <i>AppViralityTheme</i> as the theme for <i>GrowthHackActivity</i> while declaring it as an activity in you manifest or create a new style extending <i>AppViralityTheme</i> as its parent, modifying the style attributes values as per your requirements and then use this theme for the <i>GrowthHackActivity</i>. Both use cases are as follows:

<b>AndroidManifest.xml</b>
```java
<activity
    android:name="com.appvirality.appviralityui.activities.GrowthHackActivity"
    android:theme="@style/AppViralityTheme" />
```

OR

<b>AndroidManifest.xml</b>
```java
<activity
    android:name="com.appvirality.appviralityui.activities.GrowthHackActivity"
    android:theme="@style/AVTheme" />
```

<b>styles.xml</b>
```java
<style name="AVTheme" parent="AppViralityTheme">
    <!--<item name="colorPrimary">@color/colorPrimary</item>
    <item name="av_show_toolbar">yes</item>
    <item name="av_toolbar_text_color">@android:color/white</item>
    <item name="av_toolbar_title">@string/gh_toolbar_title</item>
    <item name="av_toolbar_terms">@string/gh_toolbar_terms</item>
    <item name="tabBackground">@android:color/white</item>
    <item name="tabIndicatorColor">#303d4e</item>
    <item name="tabIndicatorHeight">2dp</item>
    <item name="tabSelectedTextColor">@android:color/black</item>
    <item name="tabTextColor">#303d4e</item>
    <item name="av_earnings_bar_color">#939ca5</item>
    <item name="av_show_coupon_pools_bar">no</item>
    <item name="av_show_custom_ref_code_bar">no</item>
    <item name="av_show_friends_bar">no</item>
    <item name="av_show_coupons_bar">no</item>-->
</style>
```

<i>AppViralityTheme</i> Style Attributes
------------------------

1. <b>colorPrimary</b> - Hex color code. To set the color of toolbar.
2. <b>av_show_toolbar</b> - yes/no. To set the visibility of toolbar.
