Even if you are using the AppVirality's default UI, you can still customize it as per your choice. There are many properties like campaign image, background color, text color etc, which you can set from the AppVirality dashboard, in addition to that you can further customize it using the custom style attributes in the AppViralityUI project.

You must either use <i>AppViralityTheme</i> as the theme for <i>GrowthHackActivity</i> while declaring it as an activity in you manifest or create a new style extending <i>AppViralityTheme</i> as its parent, modifying the style attributes values as per your requirements and then use this theme for the <i>GrowthHackActivity</i>.

<b>AndroidManifest.xml</b>
```java
<activity
    android:name="com.appvirality.appviralityui.activities.GrowthHackActivity"
    android:theme="@style/AppViralityTheme" />
```

                                                        <b>OR</b>

<b>AndroidManifest.xml</b>
```java
<activity
    android:name="com.appvirality.appviralityui.activities.GrowthHackActivity"
    android:theme="@style/AppViralityTheme" />
```

