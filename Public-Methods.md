AppVirality provides a very simple and efficient approach for an application to communicate with our SDK. A whole set of public methods exists within the SDK using which you can easily access most of the growth hacks data, execute various SDK tasks, invoke from a large set of APIs, etc.

<i>AppVirality</i> is the main SDK class and point of interface for an application to communicate with the SDK. Most of the methods you will use will be from this class, so its very important to instantiate it before actually starting to use it. Though it can be instantiated from any class, but it is highly recommended to do so in the very first screen of your app, so that the SDK would be ready to use by the time your app transits to the main screen.

Use the following code to instantiate the <i>AppVirality</i> class:

```java
AppVirality appVirality = AppVirality.getInstance(this);
```

<b>NOTE: </b>As <i>AppVirality</i> class uses singleton format, you can use the same above code to retrieve the its instance throughout your app.

Below is a full list of public methods provided by the AppVirality SDK, you can check them out to know their use case, return type and input parameters:

INDEX
----------------------
1. [getInstance(Context context)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#1-getinstance)
2. [checkAttribution(CheckAttributionListener checkAttributionListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#2-checkattribution)

1. getInstance
----------------------
```java
static AppVirality getInstance(Context context)
```

Returns the <i>AppVirality</i> class singleton, instantiating it if not already instantiated.

<H4>Parameters</H4>

* <b>context</b> - Context. The context to instantiate the class.

2. checkAttribution
----------------------
```java
void checkAttribution(CheckAttributionListener checkAttributionListener)
```

Calls "/checkforattribution" API to check the attribution status for a user.

<H4>Parameters</H4>

* <b>checkAttributionListener</b> - <i>CheckAttributionListener</i>. CheckAttributionListener  instance to get callback upon API execution.

3. init
----------------------
```java
void init(UserDetails userDetails, AppViralitySessionInitListener appViralitySessionInitListener)
```

Initializes the SDK. Calls the initialization APIs to get the user and referrer data. Use this method in the very first screen of your app so that all required data would be ready by the time your app transits to the main/home screen.

<H4>Parameters</H4>

* <b>userDetails</b> - <i>UserDetails</i>. UserDetails instance carrying the user data to be used for initialization.
* <b>appViralitySessionInitListener</b> - <i>AppViralitySessionInitListener</i>. AppViralitySessionInitListener instance to get callback when initialization API finishes execution.

4. recordImpressionsClicks
----------------------
```java
void recordImpressionsClicks(String campaignId, boolean isImpression, boolean isClick)
```

Records impressions or clicks for a campaign. For ex, if a user launches the Word of Mouth campaign its an impression, if he/she clicks on social network to refer its a click.

<H4>Parameters</H4>

* <b>campaignId</b> - <i>String</i>. Id of the campaign for which to record the impression or click.
* <b>isImpression</b> - <i>boolean</i>. True, if recording an impression ; else False.
* <b>isClick</b> - <i>boolean</i>. True, if recording a click ; else False.

