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
8. [getCampaignTerms(String campaignId, CampaignTermsListener campaignTermsListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#8-getcampaignterms)
9. [customizeReferralCode(String referralCode, CustomizeRefCodeListener customizeRefCodeListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#9-customizereferralcode)
10. [getUserRewardDetail(String campaignId, UserBalanceListener userBalanceListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#10-getuserrewarddetail)
11. [getUserCoupons(UserCouponsListener userCouponsListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#11-getusercoupons)
12. [getCouponPools(String campaignId, CouponPoolsListener couponPoolsListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#12-getcouponpools)
13. [redeemFromPool(String poolId, CouponRedeemListener couponRedeemListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#13-redeemfrompool)
14. [getFriends(GetFriendsListener getFriendsListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#14-getfriends)
15. [recordProductAttribution(String clickId, ProductAttributionListener productAttributionListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#15-recordproductattribution)
16. [getReferrerDetails(ReferrerDetailsReadyListener referrerDetailsReadyListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#16-getreferrerdetails)
17. [getCampaigns(Constants.GrowthHackType growthHackType, CampaignDetailsListener campaignDetailsListener)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#17-getcampaigns)
18. [checkUserTargeting(CampaignDetail campaignDetail, boolean isMiniNotification)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#18-checkusertargeting)
19. [saveRemindLater(CampaignDetail campaignDetail)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#19-saveremindlater)
20. [isReferredUser()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#20-isreferreduser)
21. [isExistingUser()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#21-isexistinguser)
22. [setExistingUser()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#22-setexistinguser)
23. [getReferrerRefCode()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#23-getreferrerrefcode)
24. [getAttributionSetting()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#24-getattributionsetting)
25. [isAttributionConfirmed()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#25-isattributionconfirmed)
26. [popUpShown(String campaignId)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#26-popupshown)
27. [copiedToClipboard(CampaignDetail campaignDetail)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#27-copiedtoclipboard)
28. [invokeInvite(CampaignDetail campaignDetail, String packageName, ComponentName componentName, boolean isRewardExists, String productCode)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#28-invokeinvite)
29. [logout()](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#29-logout)
30. [setReferrerKey(Context context, String referrer)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#30-setreferrerkey)
31. [hasProductSharingReward(String sku, String category, int price)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#31-hasproductsharingreward)
32. [getProductSharingRewardMsg(String sku, String category, int price)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#32-getproductsharingrewardmsg)
33. [getCampaignDetail(Constants.GrowthHackType growthHackType, ArrayList<CampaignDetail> campaignDetails)](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Public-Methods#33-getcampaigndetail)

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

This callback is used to check the attribution status for a user, it returns the user and referrer data in the callback. This method can be used to check if the user is an existing user, referred user, etc.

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

* <b>campaignDetail</b> - <i>CampaignDetail</i>. Details of the campaign for which the launch popup or notification.
* <b>isMiniNotification</b> - <i>boolean</i>. True if you want to show mini notification ; else False for popup.

<H4>Returns</H4>

* <i>boolean</i>. True, if the user targeting conditions satisfy ; else False.

19. saveRemindLater
----------------------
```java
void saveRemindLater(CampaignDetail campaignDetail)
```

It just records a click on "Remind Later" option from some popup to launch the growth hack. It is particularly needed to meet the user targeting conditions, for ex. when to show the popup again if user chooses to remind later.

<H4>Parameters</H4>

* <b>campaignDetail</b> - <i>CampaignDetail</i>. Details of the campaign for which the user chose to remind later.

20. isReferredUser
----------------------
```java
boolean isReferredUser()
```

This method is used to know if the user is a referred user. It would be a referred user if the user has installed the app by clicking on some other user's referral link.

<H4>Returns</H4>

* <b>boolean</b> - True, if the user is a referred user ; else False.

21. isExistingUser
----------------------
```java
boolean isExistingUser()
```

This method is used to know if the user is an existing user. It would be an existing user if the user already existed before installing the app or if the app has just got updated.

<H4>Returns</H4>

* <b>boolean</b> - True, if the user is an existing user ; else False.

22. setExistingUser
----------------------
```java
void setExistingUser()
```

This method is used to mark a user as an existing user. Once you display welcome screen to the new user, mark that user as an existing user to avoid displaying welcome screen again and again.

23. getReferrerRefCode
----------------------
```java
String getReferrerRefCode()
```

This method is used to get the referrer's referral code. Referrer is the user on whose referral the user has installed the app. The referral code returned here shall be used to attribute the user to the referrer.

<H4>Returns</H4>

* <b>String</b> - Referral code of the referrer.

24. getAttributionSetting
----------------------
```java
String getAttributionSetting()
```

This method is used to get the type of attribution that your apps uses. This setting specifies how a new user shall be attributed to the referrer.

<H4>Returns</H4>

* <b>String</b> - Attribution setting for the app. Possible values are, 0 if the user can be attributed only via referral link, 1 if attribution can happen via referral link or referral code, 2 if attribution shall happen only via referral code. 

25. isAttributionConfirmed
----------------------
```java
boolean isAttributionConfirmed()
```

This method is used to check if the user has been attributed successfully to the referrer.

<H4>Returns</H4>

* <b>boolean</b> - True, if the user has been confirmed ; else False. 

26. popUpShown
----------------------
```java
void popUpShown(String campaignId)
```

Used to record whenever a popup or mini notification prompting to launch the growth hack is shown to the user. It is basically used by the SDK to meet the user targeting requirements, for ex. how many times to show the the popup, when to show again, etc. Use this method after displaying any such popup or mini notification to ensure that user targeting conditions work properly.

<H4>Parameters</H4>

* <b>campaignId</b> - <i>String</i>. Id of the campaign for which the popup or notification has been shown.

27. copiedToClipboard
----------------------
```java
void copiedToClipboard(CampaignDetail campaignDetail)
```

Used to record an invite event when a user copies his share link to share from outside the app.

<H4>Parameters</H4>

* <b>campaignDetail</b> - <i>CampaignDetail</i>. Details of the campaign whose share link is copied by the user.

28. invokeInvite
----------------------
```java
void invokeInvite(CampaignDetail campaignDetail, String packageName, ComponentName componentName, boolean isRewardExists, String productCode)
```

Used to record an invite event when a user invites someone to the growth hack campaign.

<H4>Parameters</H4>

* <b>campaignDetail</b> - <i>CampaignDetail</i>. Details of the campaign for which the user is inviting.
* <b>packageName</b> - <i>String</i>. Package name of the app chosen for inviting.
* <b>componentName</b> - <i>ComponentName</i>. Component name of the app chosen for inviting.
* <b>isRewardExists</b> - <i>boolean</i>. True, if reward exists for the campaign ; else False.
* <b>productCode</b> - <i>String</i>. Code of the product being shared if its a product sharing campaign ; else null.

29. logout
----------------------
```java
void logout()
```

Used to logout the current logged-in user. When invoked this method clears SDK data from the device, so that it can be used by some other user to login and participate in the growth hack campaigns. Use this method if your app supports login/logout feature so that multiple users with different email ids can use the same device.

30. setReferrerKey
----------------------
```java
static void setReferrerKey(Context context, String referrer)
```

This method is used to set the referrer information received in the INSTALL_REFERRER broadcast when a user will download the app from play store.

<H4>Parameters</H4>

* <b>context</b> - <i>Context</i>. Details of the campaign for which the user is inviting.
* <b>referrer</b> - <i>String</i>. Data received in <i>referrer</i> parameter in the INSTALL_REFERRER broadcast.

31. hasProductSharingReward
----------------------
```java
boolean hasProductSharingReward(String sku, String category, int price)
```

This method is used to check if reward exists on a product under product sharing campaign. Use this method to show/hide the product share option.

<H4>Parameters</H4>

* <b>sku</b> - <i>String</i>. SKU of the product.
* <b>category</b> - <i>String</i>. Category of the product.
* <b>price</b> - <i>int</i>. Price of the product.

<H4>Returns</H4>

* <b>boolean</b> - True, if product has reward under product sharing campaign ; else False. 

32. getProductSharingRewardMsg
----------------------
```java
String getProductSharingRewardMsg(String sku, String category, int price)
```

This method is used to get a reward message under product sharing campaign to be shown to the user for sharing the product. It checks what reward exists for referrer and friend on a product and returns a dynamic reward message for the same.

<H4>Parameters</H4>

* <b>sku</b> - <i>String</i>. SKU of the product.
* <b>category</b> - <i>String</i>. Category of the product.
* <b>price</b> - <i>int</i>. Price of the product.

<H4>Returns</H4>

* <b>String</b> - Reward message, if at least one of referrer and friend has reward on sharing the product; else null. 

33. getCampaignDetail
----------------------
```java
CampaignDetail getCampaignDetail(Constants.GrowthHackType growthHackType, ArrayList<CampaignDetail> campaignDetails)
```

This method is used to get campaign detail for a particular growth hack type from a list of campaign details.

<H4>Parameters</H4>

* <b>growthHackType</b> - <i>enum</i>. Type of growth hack whose campaign detail you want to get from the list. Ex, Constants.GrowthHackType.Word_of_Mouth, Constants.GrowthHackType.Loyalty_Program, etc.
* <b>campaignDetails</b> - <i>ArrayList&lt;CampaignDetail&gt;</i>. Array list of campaign details.

<H4>Returns</H4>

* <b>CampaignDetail</b> - Campaign Details for the requested growth hack type.