AppVirality provides various interfaces with its SDK that can be used to receive a callback upon successful execution or in case of some error while executing the API. You can use these callbacks to track the execution of the API, check if the API call is successful or not, receive API response data or some other data depending on the API, get error message in case the API call gets failed.

Below is a full list of interfaces provided by the AppVirality SDK, you can check them out to know their use case and the data returned in the callback.

INDEX
----------------------

1. [CheckAttributionListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#1-checkattributionlistener)
2. [AppViralitySessionInitListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#2-appviralitysessioninitlistener)
3. [ReferrerDetailsReadyListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#3-referrerdetailsreadylistener)
4. [CampaignDetailsReadyListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#4-campaigndetailsreadylistener)

1. CheckAttributionListener
----------------------

Callback interface for when the "/checkforattribution" API finishes execution. This interface is used to receive a callback while checking the attribution status for the user.

<H4>Public Methods</H4>

```java
void onResponse(JSONObject responseData, String errorMsg);
```
Callback method, called when the "/checkforattribution" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>CheckAttributionListener</i> instance while checking the attribution status for a user.

<H4>Parameters</H4>

* <b>responseData</b> - JSONObject. User attribution data returned by the API, null if the call fails
```json
{
	"customUrl": "",
	"customDomain": "",
	"isExistingUser": true,
	"hasReferrer": false,
	"referrerCode": "",
	"referrerName": "",
	"profileImage": "",
	"rewardType": "",
	"friendReward": "",
	"friendRewardUnit": "",
	"friendRewardEvent": "",
	"friendIncentiveDesc": "",
	"welcomeMessage": "",
	"offerTitleColor": "",
	"campaignBGColor": "",
	"offerDescriptionColor": "",
	"attributionSetting": "1",
	"isReferrerConfirmed": false,
	"success": true,
	"statusCode": 0,
	"Message": ""
}
```
* <b>errorMsg</b> - String. Error message, if the API call gets failed; else NULL

2. AppViralitySessionInitListener
----------------------

Callback interface, for when the AppVirality SDK initialization API finishes execution. This interface is used to receive a callback while initializing the AppVirality SDK.

<H4>Public Methods</H4>

```java
void onInitFinished(boolean isInitialized, JSONObject responseData, String errorMsg);
```
Callback method, called when the AppVirality SDK initialization API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>AppViralitySessionInitListener</i> instance while initializing the SDK.  

The callback returns a bunch of details about the user, like:
* User Key (most important among all other details)
* Whether user has a Referrer
* Is an Existing User or not
* Reward type for the user

<H4>Parameters</H4>

* <b>isInitialized</b> - boolean. True, if the SDK gets initialized successfully; else False
* <b>responseData</b> - JSONObject. User attribution data returned by the API, null if the call fails
```json
{
  "userKey": "19bbcd95cf5d4bf6ade8eb42fe7ef262",
  "customUrl": "",
  "customDomain": "",
  "isExistingUser": false,
  "hasReferrer": true,
  "referrerCode": "avg-4",
  "referrerName": "peter.raj990%40gmail.com",
  "profileImage": "",
  "rewardType": "3",
  "friendReward": "12",
  "friendRewardUnit": "Points",
  "friendRewardEvent": "Install",
  "friendIncentiveDesc": "",
  "welcomeMessage":  "12+Points+from+peter.raj990%40gmail.com.+Create+an+account+and+claim+your+credit+on+DEVTESTAPP.",
  "offerTitleColor": "#ffffff", 
  "campaignBGColor": "#e45335",
  "offerDescriptionColor": "#ffffff",
  "attributionSetting": "1",
  "isReferrerConfirmed": true,
  "success": true,
  "statusCode": 0,
  "Message": ""
}
```
* <b>errorMsg</b> - String. Error message, if the initialization fails; else NULL

3. ReferrerDetailsReadyListener
----------------------

Callback interface for notifying when the referrer details are ready. This interface is used to receive a callback when the referrer details will be ready, returning the referrer details with the callback.

<H4>Public Methods</H4>

```java
void onReferrerDetailsReady(JSONObject referrerDetails);
```
Callback method, called when the referrer details will be ready with the SDK. This will only be called if you have requested for the callback, passing a valid <i>ReferrerDetailsReadyListener</i> instance while invoking the SDK method to get the referrer details.

<H4>Parameters</H4>

* <b>referrerDetails</b> - JSONObject. User attribution data returned by the API, null if the call fails
```json
{
"user_key":"a0316834884a4b1cb6aefcf77c9ffd18",
"referrer_name":"avt",          
"referral_code":"avt-19",
"friend_reward":"5",
"friend_reward_unit":"coins",
"referrer_image_url":"",
"reward_type":"3",  
"user_email":"",
"offer_title_color":"#008000",
"offer_desc_color":"#ffff00",
"campaign_bg_color":"#ffff00",
"is_reward_exists":true,
"friend_reward_event":"Install",
"welcome_message":"5 coins from avt. Create an account and claim your credit on AppViralityDemoApp.",
"attribution_setting":"1",
"attribution_confirmed":true
}
```

4. CampaignDetailsReadyListener
----------------------

Callback interface for getting the campaign details. This interface is used to receive a callback when the campaign details will be ready, returning the campaign details with the callback.

<H4>Public Methods</H4>

```java
void onCampaignDetailsReady(ArrayList<CampaignDetail> campaignDetails, boolean refreshImages, String errorMsg);
```
Callback method, called when the campaign details will be ready with the SDK. This will only be called if you have requested for the callback, passing a valid <i>CampaignDetailsReadyListener</i> instance while invoking the SDK method to get the campaign details.

<H4>Parameters</H4>

* <b>campaignDetails</b> - ArrayList<CampaignDetail>.Array list of CampaignDetail class objects, which contains various campaign related data like campaignId, campaignTitle, etc
* <b>refreshImages</b> - boolean. True, if Word of Mouth campaign details are changed ; else False
<b>NOTE: </b>You must download all the Word of Mouth campaign images whenever you get this as True, as it would be provided only once on campaign details change
* <b>errorMsg</b> - String. Error message, if the initialization fails; else NULL