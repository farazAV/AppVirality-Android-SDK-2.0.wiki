Even if you are using the AppVirality's default UI, you can still customize it as per your choice. There are many properties like campaign image, background color, text color etc, which you can set from the AppVirality dashboard, in addition to that you can further customize it using the custom style attributes in the AppViralityUI project.

Customizing Growth Hack Screen
------------------------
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

<br></br>
<p align="center">
  <img src="http://b2.ge.tt/thumbnail/8O9xXsd2/0/user-99OBsz0agmUNMhn5MToLUIugwZZUVFOF68KRf-/0x675.png"/>
</p>

<p align="center">
  <img src="http://proxy.ge.tt/thumbnail/3p4Icsd2/0/user-99OBsz0agmUNMhn5MToLUIugwZZUVFOF68KRf-/0x675.png?ofn=screen-02-min_480.png"/>
</p>
</p>
<br></br>

You can use the following <i>AppViralityTheme</i> style attributes to customize the growth hack screen:

1. <b>colorPrimary</b> - <i>color</i>. To set the color of toolbar.
2. <b>av_show_toolbar</b> - <i>yes/no</i>. To set the visibility of toolbar.
3. <b>av_toolbar_title</b> - <i>String</i>. Title of the toolbar.
4. <b>av_toolbar_terms</b> - <i>String</i>. Terms and conditions title for toolbar.
5. <b>actionBarSize</b> - <i>int</i>. To set the height of toolbar.
6. <b>av_toolbar_text_color</b> - <i>color</i>. To set the color of toolbar text.
7. <b>tabBackground</b> - <i>color</i>. To set the tab background color.
8. <b>tabIndicatorColor</b> - <i>color</i>. To set the color of selected tab indicator line.
9. <b>tabIndicatorHeight</b> - <i>int</i>. To set the height of selected tab indicator line.
10. <b>tabSelectedTextColor</b> - <i>color</i>. To set the color of selected tab text.
11. <b>tabTextColor</b> - <i>color</i>. To set the tab text color.
12. <b>av_earnings_bar_color</b> - <i>color</i>. To set the color of expandable bars on Earnings screen.
13. <b>av_show_coupon_pools_bar</b> - <i>yes/no</i>. To set the visibility of coupon pools bar on Earnings screen.
14. <b>av_show_custom_ref_code_bar</b> - <i>yes/no</i>. To set the visibility of customize referral code bar on Earnings screen.
15. <b>av_show_friends_bar</b> - <i>yes/no</i>. To set the visibility of friends bar on Earnings screen.
16. <b>av_show_coupons_bar</b> - <i>yes/no</i>. To set the visibility of coupons bar on Earnings screen.

<b>NOTE:</b> You can further customize the growth hack screen using <i>GrowthHackActivity.java</i>, <i>ReferFragment.java</i>, <i>EarningsFragment.java</i> class files and <i>activity_growth_hack.xml</i>, <i>fragment_refer.xml</i>, <i>fragment_earnings.xml</i> layout files in the AppViralityUI project.

Customizing Welcome Screen
------------------------
You can easily customize the welcome screen using <i>WelcomScreenActivity.java</i> class and <i>activity_welcome_screen.xml</i> layout file in the AppViralityUI project.

<p align="center">
  <img src="http://proxy.ge.tt/thumbnail/8nj28ud2/0/user-99OBsz0agmUNMhn5MToLUIugwZZUVFOF68KRf-/0x675.png?ofn=Screenshot_2016-08-31-14-49-16.png"/>
</p>

Customizing Popup to launch growth hack
------------------------
To customize a Popup you need to modify the <i>CustomPopUp.java</i> class and <i>launch_popup</i> layout file in the AppViralityUI project.

<p align="center">
  <img src="http://b2.ge.tt/thumbnail/2aPBaud2/0/user-99OBsz0agmUNMhn5MToLUIugwZZUVFOF68KRf-/0x675.png"/>
</p>

Customizing Mini Notification to launch growth hack
------------------------
To customize a Mini Notification you need to modify the <i>CustomPopUp.java</i> class and <i>launch_mini_notification</i> layout file in the AppViralityUI project.

<p align="center">
  <img src="http://proxy.ge.tt/thumbnail/8kMdaud2/0/user-99OBsz0agmUNMhn5MToLUIugwZZUVFOF68KRf-/0x675.png?ofn=Screenshot_2016-08-31-17-52-04.png"/>
</p>