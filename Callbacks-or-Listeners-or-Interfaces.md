AppVirality provides various interfaces with its SDK that can be used to receive a callback upon successful execution or in case of some error while executing the API. You can use these callbacks to track the execution of the API, check if the API call is successful or not, receive API response data or some other data depending on the API, get error message in case the API call gets failed.

Below is a full list of interfaces provided by the AppVirality SDK, you can check them out to know their use case and the data returned in the callback.

INDEX
----------------------

1. [CheckAttributionListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#1-checkattributionlistener)
2. [AppViralitySessionInitListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#2-appviralitysessioninitlistener)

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
	"userKey": "be42297e425641acbb9ee01d8ef817f8",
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
* <b>errorMsg</b> - String. Error message, if the initialization fails; else NULL