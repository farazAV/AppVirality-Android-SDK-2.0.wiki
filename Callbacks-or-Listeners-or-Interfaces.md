AppVirality provides various interfaces with its SDK that can be used to receive a callback upon successful execution or in case of some error while executing the API. You can use these callbacks to track the execution of the API, check if the API call is successful or not, receive API response data or some other data depending on the API, get error message in case the API call gets failed.

Below is a full list of interfaces provided by the AppVirality SDK, you can check them out to know their use case and the data returned in the callback.

INDEX
----------------------

1. [CheckAttributionListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#1-checkattributionlistener)
2. [AppViralitySessionInitListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#2-appviralitysessioninitlistener)
3. [ReferrerDetailsReadyListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#3-referrerdetailsreadylistener)
4. [CampaignDetailsListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#4-campaigndetailslistener)
5. [UpdateUserInfoListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#5-updateuserinfolistener)
6. [ConversionEventListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#6-conversioneventlistener)
7. [SubmitReferralCodeListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#7-submitreferralcodelistener)
8. [CampaignTermsListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#8-campaigntermslistener)
9. [CustomizeRefCodeListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#9-customizerefcodelistener)
10. [UserBalanceListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#10-userbalancelistener)
11. [UserCouponsListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#11-usercouponslistener)
12. [CouponPoolsListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#12-couponpoolslistener)
13. [CouponRedeemListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#13-couponredeemlistener)
14. [GetFriendsListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#14-getfriendslistener)
15. [ProductAttributionListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#15-productattributionlistener)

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

4. CampaignDetailsListener
----------------------

Callback interface for getting the campaign details. This interface is used to receive a callback when the campaign details will be ready, returning the campaign details with the callback.

<H4>Public Methods</H4>

```java
void onGetCampaignDetails(ArrayList<CampaignDetail> campaignDetails, boolean refreshImages, String errorMsg);
```
Callback method, called when the campaign details will be ready with the SDK. This will only be called if you have requested for the callback, passing a valid <i>CampaignDetailsListener</i> instance while invoking the SDK method to get the campaign details.

<H4>Parameters</H4>

* <b>campaignDetails</b> - ArrayList<CampaignDetail>.Array list of CampaignDetail class objects, which contains various campaign related data like campaignId, campaignTitle, etc
* <b>refreshImages</b> - boolean. True, if Word of Mouth campaign details are changed ; else False
<b>NOTE: </b>You must download all the Word of Mouth campaign images whenever you get this as <i>True</i>, as it would be provided only once on campaign details change
* <b>errorMsg</b> - String. Error message, if the API call to fetch campaigns gets failed ; else NULL

5. UpdateUserInfoListener
----------------------

Callback interface for when the "/updateappuserinfo" API finishes execution. This interface is used to receive a callback while updating the user info.

<H4>Public Methods</H4>

```java
void onResponse(boolean isSuccess, String errorMsg);
```
Callback method, when the "/updateappuserinfo" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>UpdateUserInfoListener</i> instance while invoking the SDK method to update the user info.

<H4>Parameters</H4>

* <b>isSuccess</b> - boolean. True, if the user info updated successfully ; else False
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

6. ConversionEventListener
----------------------

Callback interface for when the "/saveconversionevent" API finishes execution. This interface is used to receive a callback while saving a conversion event.

<H4>Public Methods</H4>

```java
void onResponse(boolean isSuccess, String message, String errorMsg);
```
Callback method, when the "/saveconversionevent" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>ConversionEventListener</i> instance while invoking the SDK method to save a conversion event.

<H4>Parameters</H4>

* <b>isSuccess</b> - boolean. True, if the conversion event is saved successfully ; else False
* <b>message</b> - String. Message to display if API call is successful
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

7. SubmitReferralCodeListener
----------------------

Callback interface for when the "/setreferrercode" API finishes execution. This interface is used to receive a callback while submitting a referral code.

<H4>Public Methods</H4>

```java
void onResponse(boolean isSuccess, String errorMsg);
```
Callback method, when the "/setreferrercode" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>SubmitReferralCodeListener</i> instance while invoking the SDK method to apply referral code for a user.

<H4>Parameters</H4>

* <b>isSuccess</b> - boolean. True, if the referral code applied successfully ; else False
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

8. CampaignTermsListener
----------------------

Callback interface for when the "/campaignterms" API finishes execution. This interface is used to receive a callback while fetching the terms for a campaign.

<H4>Public Methods</H4>

```java
void onGetCampaignTerms(String terms, String errorMsg);
```
Callback method, when the "/setreferrercode" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>CampaignTermsListener</i> instance while invoking the SDK method to fetch terms for a campaign.

<H4>Parameters</H4>

* <b>terms</b> - String. Campaign terms, if terms are set on dashboard ; else NULL
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

9. CustomizeRefCodeListener
----------------------

Callback interface for when the "/customizereferralcode" API finishes execution. This interface is used to receive a callback while customizing the user's referral code.

<H4>Public Methods</H4>

```java
void onCustomRefCodeSet(boolean isSet, String errorMsg);
```
Callback method, when the "/customizereferralcode" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>CampaignTermsListener</i> instance while invoking the SDK method to customize the referral code for a user.

<H4>Parameters</H4>

* <b>isSet</b> - boolean. True, if referral code is customized successfully; else False
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

10. UserBalanceListener
----------------------

Callback interface for when the "/getuserbalance" API finishes execution. This interface is used to receive a callback while fetching the reward balance for a user.

<H4>Public Methods</H4>

```java
void onGetRewardDetails(JSONObject responseData, String errorMsg);
```
Callback method, when the "/getuserbalance" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>UserBalanceListener</i> instance while invoking the SDK method to fetch the reward balance for a user.

<H4>Parameters</H4>

* <b>responseData</b> - JSONObject. Contains all rewards related data for a user i.e. claimed, pending, etc.; amount, coupon code, gross amount earned, etc.
```json
{
  "userBalance": {
    "total": 33.0,
    "claimed": 0.0,
    "pending": 33.0,
    "growthHacks": [{
      "ghName": "Word_of_Mouth",
      "total": 30.0,
      "claimed": 0.0,
      "pending": 30.0,
      "campaigns": [{
        "campaignId": 431,
        "campaignName": "Faraz Referral Test",
        "total": 30.0,
        "claimed": 0.0,
        "pending": 30.0,
        "ghName": "Word_of_Mouth",
        "rewardUnit": "coins"
      }]
    }, {
      "ghName": "Loyalty_Program",
      "total": 3.0,
      "claimed": 0.0,
      "pending": 3.0,
      "campaigns": [{
        "campaignId": 453,
        "campaignName": "LoyaltyTestCampaign",
        "total": 3.0,
        "claimed": 0.0,
        "pending": 3.0,
        "ghName": "Loyalty_Program",
        "rewardUnit": "$"
      }]
    }]
  },
  "success": true,
  "statusCode": 0,
  "Message": ""
}
```
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

11. UserCouponsListener
----------------------

Callback interface for when the "/getusercoupons" API finishes execution. This interface is used to receive a callback while fetching the coupons for a user.

<H4>Public Methods</H4>

```java
void onGetCoupons(boolean isSuccess, JSONArray userCoupons, String errorMsg);
```
Callback method, when the "/getusercoupons" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>UserCouponsListener</i> instance while invoking the SDK method to fetch the coupons for a user.

<H4>Parameters</H4>

* <b>isSuccess</b> - boolean. True, if API call gets executed successfully; else NULL
* <b>userCoupons</b> - JSONArray. Array of user coupons data
```json
"coupons": [{
    "couponCode": "Install123",
    "couponExpiry": "24-Jul-2016",
    "couponValue": "5",
    "couponUnit": "coins",
    "campaignID": "431",
    "campaignName": "Faraz Referral Test",
    "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
    "details": "Install Coupon Pool Dummy Test for Long description.",
    "name": "InstallCouponPool"
  }, {
    "couponCode": "Signup123",
    "couponExpiry": "24-Jul-2016",
    "couponValue": "7",
    "couponUnit": "coins",
    "campaignID": "431",
    "campaignName": "Faraz Referral Test",
    "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
    "details": "SignUp Coupon Pool",
    "name": "SignUpCouponPool"
  }]
```
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

12. CouponPoolsListener
----------------------

Callback interface for when the "/getcouponpools" API finishes execution. This interface is used to receive a callback while fetching the coupon pools for a campaign, from which the user could redeem a coupon.

<H4>Public Methods</H4>

```java
void onGetCouponPools(JSONObject responseData, String errorMsg);
```
Callback method, when the "/getcouponpools" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>CouponPoolsListener</i> instance while invoking the SDK method to fetch the coupon pools for a campaign, from which the user could redeem a coupon.

<H4>Parameters</H4>

* <b>responseData</b> - JSONObject. Contains all coupon pool related data for a campaign including coupon pool details
```json
{
  "campaigns": [{
    "campaignId": "431",
    "campaignName": "Faraz Referral Test",
    "growthhack": "Word_of_Mouth",
    "pools": [{
      "poolId": "141",
      "name": "SignUpCouponPool",
      "details": "SignUp Coupon Pool",
      "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
      "value": "7"
    }, {
      "poolId": "142",
      "name": "InstallCouponPool",
      "details": "Install Coupon Pool Dummy Test for Long description.",
      "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
      "value": "5"
    }, {
      "poolId": "143",
      "name": "TransactionCouponPool",
      "details": "Transaction Coupon Pool",
      "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
      "value": "3"
    }]
  }, {
    "campaignId": "453",
    "campaignName": "LoyaltyTestCampaign",
    "growthhack": "Loyalty_Program",
    "pools": [{
      "poolId": "160",
      "name": "InstallCouponPool",
      "details": "Install Coupon Pool Dummy Test for Long description.",
      "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
      "value": "5"
    }, {
      "poolId": "161",
      "name": "TransactionCouponPool",
      "details": "Transaction Coupon Pool",
      "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
      "value": "3"
    }, {
      "poolId": "162",
      "name": "SignUpCouponPool",
      "details": "SignUp Coupon Pool",
      "image": "https://paytm.com/blog/wp-content/uploads/2014/11/logo.png",
      "value": "7"
    }]
  }],
  "success": true,
  "statusCode": 0,
  "Message": ""
}
```
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

13. CouponRedeemListener
----------------------

Callback interface for when the "/redeemrewards" API finishes execution. This interface is used to receive a callback while redeeming a coupon from some coupon pool.

<H4>Public Methods</H4>

```java
void onResponse(boolean isRedeemed, String errorMsg);
```
Callback method, when the "/redeemrewards" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>CouponRedeemListener</i> instance while invoking the SDK method to redeem a coupon from some coupon pool.

<H4>Parameters</H4>

* <b>isRedeemed</b> - boolean. True, if the coupon redeemed successfully ; else false
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

14. GetFriendsListener
----------------------

Callback interface for when the "/getfriendslist" API finishes execution. This interface is used to receive a callback while fetching the list of friends for a user.

<H4>Public Methods</H4>

```java
void onGetFriends(JSONObject responseData, String errorMsg);
```
Callback method, when the "/getfriendslist" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>GetFriendsListener</i> instance while invoking the SDK method to fetch the list of friends for a user.

<H4>Parameters</H4>

* <b>responseData</b> - JSONObject. Contains data related to the Friends Info for your Growth Campaign
```json
{
  "friends": [{
    "appUserId": 235567,
    "emailId": "",
    "name": "",
    "profileImage": "",
    "regDate": "15-Jul-2016"
  }, {
    "appUserId": 235566,
    "emailId": "",
    "name": "test235566name",
    "profileImage": "",
    "regDate": "15-Jul-2016"
  }, {
    "appUserId": 235565,
    "emailId": "",
    "name": "test235565name",
    "profileImage": "",
    "regDate": "15-Jul-2016"
  }],
  "success": true,
  "statusCode": 0,
  "Message": ""
}
```
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL

15. ProductAttributionListener
----------------------

Callback interface for when the "/recordproductattribution" API finishes execution. This interface is used to receive a callback while recording attribution for a shared product.

<H4>Public Methods</H4>

```java
void onResponse(JSONObject responseData, String errorMsg);
```
Callback method, when the "/recordproductattribution" API finishes execution. This will only be called if you have requested for the callback, passing a valid <i>ProductAttributionListener</i> instance while invoking the SDK method to record the attribution for a product shared by someone with the user.

<H4>Parameters</H4>

* <b>responseData</b> - JSONObject. Contains product related data
```json
{
	"productCode": "SKUNIK3",
	"extraInfo": null,
	"success": true
}
```
* <b>errorMsg</b> - String. Error message, if the API call gets failed ; else NULL