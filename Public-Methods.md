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
3. [init(UserDetails userDetails, AppViralitySessionInitListener appViralitySessionInitListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#3-init)
4. [recordImpressionsClicks(String campaignId, boolean isImpression, boolean isClick)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#4-recordimpressionsclicks)
5. [submitReferralCode(String referralCode, SubmitReferralCodeListener submitReferralCodeListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#5-submitreferralcode)
6. [updateAppUserInfo(UserDetails userDetails, UpdateUserInfoListener updateUserInfoListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#6-updateappuserinfo)
7. [saveConversionEvent(String event, String transactionValue, String transactionUnit, String campaignId, Constants.GrowthHackType growthHackType, ConversionEventListener conversionEventListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#7-saveconversionevent)

1. getInstance
----------------------
```java
static AppVirality getInstance(Context context)
```

Returns the <i>AppVirality</i> class singleton, instantiating it if not already instantiated. Include this method in the very first screen of your app so that the SDK would be ready to use by the time your app transits to the main screen.

<H4>Parameters</H4>

* <b>context</b> - Context. The context to instantiate the class.

<H4>Returns</H4>

* <i>AppVirality</i>. AppVirality class singleton.

2. checkAttribution
----------------------
```java
void checkAttribution(CheckAttributionListener checkAttributionListener)
```

Calls "/checkforattribution" API to check the attribution status for a user and returns the response in the callback. This method can be used to check if the user is an existing user, referred user, etc.

<H4>Parameters</H4>

* <b>checkAttributionListener</b> - <i>CheckAttributionListener</i>. CheckAttributionListener  instance to get the user and referrer data in the  callback after API execution.

3. init
----------------------
```java
void init(UserDetails userDetails, AppViralitySessionInitListener appViralitySessionInitListener)
```

Initializes the SDK. Calls the initialization APIs to get the user and referrer data. First create a <i>UserDetails</i> class instance and set the user data using its setter methods, then pass that instance in this method. Use this method in the very first screen of your app so that all required data would be ready by the time your app transits to the main/home screen.

<H4>Parameters</H4>

* <b>userDetails</b> - <i>UserDetails</i>. UserDetails instance carrying the user data to be used for initialization.
* <b>appViralitySessionInitListener</b> - <i>AppViralitySessionInitListener</i>. AppViralitySessionInitListener instance if you want to get the callback after API execution ; else null.

4. recordImpressionsClicks
----------------------
```java
void recordImpressionsClicks(String campaignId, boolean isImpression, boolean isClick)
```

Records impressions or clicks for a campaign. For ex, if a user launches the Word of Mouth campaign its an impression, if he/she clicks on social network to refer its a click.

<H4>Parameters</H4>

* <b>campaignId</b> - <i>String</i>. Campaign Id for which to record the impression or click.
* <b>isImpression</b> - <i>boolean</i>. True, if recording an impression ; else False.
* <b>isClick</b> - <i>boolean</i>. True, if recording a click ; else False.

5. submitReferralCode
----------------------
```java
void submitReferralCode(String referralCode, SubmitReferralCodeListener submitReferralCodeListener)
```

Submits the referrer's referral code to attribute a user, upon successful execution the user will be attributed to the referrer whose referral code is passed in this method.

<H4>Parameters</H4>

* <b>referralCode</b> - <i>String</i>. Referral code of the referrer.
* <b>submitReferralCodeListener</b> - <i>SubmitReferralCodeListener</i>. SubmitReferralCodeListener instance if you want to get the callback after API execution ; else null.

6. updateAppUserInfo
----------------------
```java
void updateAppUserInfo(UserDetails userDetails, UpdateUserInfoListener updateUserInfoListener)
```

This method is used to update various user related data like username, address, push token, etc. First create a <i>UserDetails</i> class instance and set the user data you want to update using its setter methods, then pass that instance in this method.

<H4>Parameters</H4>

* <b>userDetails</b> - <i>UserDetails</i>. UserDetails instance carrying the user data to be updated.
* <b>updateUserInfoListener</b> - <i>UpdateUserInfoListener</i>. UpdateUserInfoListener instance if you want to get the callback after API execution ; else null.

7. saveConversionEvent
----------------------
```java
void saveConversionEvent(String event, String transactionValue, String transactionUnit, String campaignId, Constants.GrowthHackType growthHackType, ConversionEventListener conversionEventListener)
```

This method is used to record conversion events. Standard conversion events include <i>install</i>, <i>signup</i> and <i>transaction</i>, apart from these you can also record any custom event for which you may want to reward the user. Recording conversion events are very critical for rewarding a user, reward for an event shall only be given after it gets recorded.

<H4>Parameters</H4>

* <b>event</b> - <i>String</i>. Name of the event to be recorded.
* <b>transactionValue</b> - <i>String</i>. Transaction amount for the event if applicable ; else null.
* <b>transactionUnit</b> - <i>String</i>. Transaction unit for the event if applicable ; else null.
* <b>campaignId</b> - <i>String</i>. Campaign Id for which to record the event, required only if multiple campaigns exists for a growth hack else can be null.
* <b>growthHackType</b> - <i>enum</i>. Type of growth hack for which recording event. Ex, Constants.GrowthHackType.Word_of_Mouth, Constants.GrowthHackType.Loyalty_Program, etc.
* <b>conversionEventListener</b> - <i>ConversionEventListener</i>. ConversionEventListener instance if you want to get the callback after API execution ; else null.

8. getCampaignTerms
----------------------
```java
void getCampaignTerms(String campaignId, CampaignTermsListener campaignTermsListener)
```

Used to get the terms and conditions for a campaign. It calls the "/campaignterms" API and passes back the fetched terms and conditions in the callback.

<H4>Parameters</H4>

* <b>campaignId</b> - <i>String</i>. Campaign Id for which to fetch the terms and conditions.
* <b>campaignTermsListener</b> - <i>CampaignTermsListener</i>. CampaignTermsListener instance to get the campaign's terms and conditions in the callback.

9. customizeReferralCode
----------------------
```java
void customizeReferralCode(String referralCode, CustomizeRefCodeListener customizeRefCodeListener)
```

Requests the "/customizereferralcode" API to customize the referral code for a user. Use <b>customizeRefCodeListener</b> to know if the referral code got changed and update it in the campaign details in your app. 

<H4>Parameters</H4>

* <b>referralCode</b> - <i>String</i>. New referral code.
* <b>customizeRefCodeListener</b> - <i>CustomizeRefCodeListener</i>. CustomizeRefCodeListener instance to get the callback after API execution, and to know if the referral code got changed or not.

10. getUserRewardDetail
----------------------
```java
void getUserRewardDetail(String campaignId, UserBalanceListener userBalanceListener)
```

Used to get the reward data for a user. It calls the "/getuserbalance" API to fetch the user balance and passes it back in the callback. 

<H4>Parameters</H4>

* <b>campaignId</b> - <i>String</i>. Campaign Id for which to get the reward data.
* <b>userBalanceListener</b> - <i>UserBalanceListener</i>. UserBalanceListener instance to get the reward data in the callback.

11. getUserCoupons
----------------------
```java
void getUserCoupons(UserCouponsListener userCouponsListener)
```

This method is used to get the coupons for a user. It calls the "/getusercoupons" API to fetch the user coupons data and passes it back in the callback. 

<H4>Parameters</H4>

* <b>userCouponsListener</b> - <i>UserCouponsListener</i>. UserCouponsListener instance to get the user coupons data in the callback.

12. getCouponPools
----------------------
```java
void getCouponPools(String campaignId, CouponPoolsListener couponPoolsListener)
```

This method is used to get the coupons pools from which the user could redeem coupons. It calls the "/getcouponpools" API to fetch the coupon pools data and passes it back in the callback. 

<H4>Parameters</H4>

* <b>campaignId</b> - <i>String</i>. Campaign Id for which to get the coupon pools data. Required, if want to get the coupon pools data for some particular campaign ; else null to get all coupon pools data for an app.
* <b>couponPoolsListener</b> - <i>CouponPoolsListener</i>. CouponPoolsListener instance to get the coupon pools data in the callback.

13. redeemFromPool
----------------------
```java
void redeemFromPool(String poolId, CouponRedeemListener couponRedeemListener)
```

This method is used to redeem a coupon from some coupon pool. It calls the "/redeemrewards" API to redeem the coupon. 

<H4>Parameters</H4>

* <b>poolId</b> - <i>String</i>. Coupon pool Id from which to redeem the coupon.
* <b>couponRedeemListener</b> - <i>CouponRedeemListener</i>. CouponRedeemListener instance if you want to get the callback after API execution ; else null.

14. getFriends
----------------------
```java
void getFriends(GetFriendsListener getFriendsListener)
```

This method is used to get the user's friends. It calls the "/getfriendslist" API to fetch the friends data and passes it back in the callback. 

<H4>Parameters</H4>

* <b>getFriendsListener</b> - <i>GetFriendsListener</i>. GetFriendsListener instance to get the friends data in the callback.

15. recordProductAttribution
----------------------
```java
void recordProductAttribution(String clickId, ProductAttributionListener productAttributionListener)
```

This method is used to record the attribution for a shared product. It calls the "/recordproductattribution" API to attribute share to the user who shared the product.

<H4>Parameters</H4>

* <b>clickId</b> - <i>String</i>. Click Id from intent extras when someone clicks on the shared product deep link.
* <b>productAttributionListener</b> - <i>ProductAttributionListener</i>. ProductAttributionListener instance to get the API response in the callback.

16. getReferrerDetails
----------------------
```java
void getReferrerDetails(ReferrerDetailsReadyListener referrerDetailsReadyListener)
```

This method is used to get the referrer and user details from the SDK. If the details are already available with the SDK it will pass them back in the callback ; else will be passed after SDK gets the details from some API response.

<H4>Parameters</H4>

* <b>referrerDetailsReadyListener</b> - <i>ReferrerDetailsReadyListener</i>. ReferrerDetailsReadyListener instance to get the referrer details in the callback.

17. getCampaigns
----------------------
```java
void getCampaigns(Constants.GrowthHackType growthHackType, CampaignDetailsListener campaignDetailsListener)
```

This method is used to get the active campaign details. If the details are already available with the SDK it will pass them back in the callback ; else will be passed after fetching from the server. When in Test Mode, each call to this method will invoke a call to "/getcampaign" API to refresh campaign details whereas in Live Mode it refreshes the campaign details if the details were last fetched more than half hour before.

<H4>Parameters</H4>

* <b>growthHackType</b> - <i>enum</i>. Type of growth hack for which to get campaign details. Ex, Constants.GrowthHackType.Word_of_Mouth, Constants.GrowthHackType.Loyalty_Program, etc. Required, if you want to get campaign details for some particular growth hack type ; else null to get all active campaign details.
* <b>campaignDetailsListener</b> - <i>CampaignDetailsListener</i>. CampaignDetailsListener instance to get the campaign details in the callback.

18. checkUserTargeting
----------------------
```java
boolean checkUserTargeting(CampaignDetail campaignDetail, boolean isMiniNotification)
```

This method is used to check the user targeting conditions as set on dashboard. Use this method to check if the user targeting conditions satisfy before showing popup or notification prompting user to launch growth hack.

<H4>Parameters</H4>

* <b>campaignDetail</b> - <i>CampaignDetail</i>. Campaign details for the campaign for which you want to show the launch popup or notification.
* <b>isMiniNotification</b> - <i>boolean</i>. True if you want to show mini notification ; else False for popup.

<H4>Returns</H4>

* <i>boolean</i>. True, if the user targeting conditions satisfy ; else False.

19. saveRemindLater
----------------------
```java
void saveRemindLater(CampaignDetail campaignDetail)
```

It just records a click on "Remind Later" option from some popup to launch the growth hack. It is particularly needed to meet the user targeting conditions like when to show the popup again if user chooses to remind later.

<H4>Parameters</H4>

* <b>campaignDetail</b> - <i>CampaignDetail</i>. Campaign details for the campaign for which the user chose to remind later.