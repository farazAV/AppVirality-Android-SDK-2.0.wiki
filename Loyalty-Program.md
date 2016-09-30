<b>Loyalty Program</b> when used as a growth hack program, can be used to ensure that your existing potential customers don’t leave you.

It is a rewards program under which you can give some reward to the customers who frequently make purchases. This could lead to strengthening the brand loyalty.

You can offer points, coupons, cash back, discounts, or any other reward as the loyalty incentives to your customers.

Prerequisites 
---------------
* Before starting to implement the Loyalty Program, ensure that you have integrated the AppVirality SDK, till [Step 4 - Initializing the AppVirality SDK](https://github.com/farazAV/AppVirality-Android-SDK-2.0#step-4---initializing-the-appvirality-sdk),  as mentioned in the Integration Steps.
* Ensure that your have used the AppVirality SDK 2.0 for integration. Loyalty growth hack is not available in older versions.
* You have created a <b>Loyalty Program</b> campaign using the AppVirality Dashboard and have configured the reward rules for the same.

Implementing Loyalty Program 
---------------
Its very simple to implement a <b>Loyalty Program</b> growth hack in your app. Set up the below mentioned code block as the trigger, to inform AppVirality of your intent to reward a particular user. This is simply a conversion Event with the Growth Hack type being “Loyalty_Program“.

```java  
import com.appvirality.AppVirality;
...

appVirality.saveConversionEvent(event, transactionValue, transactionUnit, campaignId, Constants.GrowthHackType.Loyalty_Program, new AppVirality.ConversionEventListener() {
    @Override
    public void onResponse(boolean isSuccess, String message, String errorMsg) {
        // isSuccess would be true if user got any reward for the event
    }
});
```

<u><b>Parameters</u>:</b>

a) <b>event</b> - <i>String</i>. Event Name. i.e. standard events: <i>install</i>, <i>signup</i>, <i>transaction</i>, or some other custom event  
b) <b>transactionValue</b> - <i>String</i>. Amount of transaction done by user, or NULL if not applicable  
c) <b>transactionUnit</b> - <i>String</i>. Unit for the transaction done by user, or NULL if not applicable  
d) <b>campaignId</b> - <i>String</i>. Campaign ID, if there are multiple campaigns for the growth hack for which recording the event ; else NULL  
e) <b>growthHackType</b> - <i>enum</i>. Type of growth hack for which you want to register event.
<b>Constants.GrowthHackType.Loyalty_Program</b> in this case  
f) <b>conversionEventListener</b> - <i>[ConversionEventListener](https://github.com/farazAV/AppVirality-Android-SDK-2.0/wiki/Callbacks-or-Listeners-or-Interfaces#6-conversioneventlistener)</i>. Callback interface if you want to get a callback after API execution ; else NULL  

How to execute the Loyalty Program inside app ecosystem? 
---------------
Whenever you identify a loyal customer and would like to reward him/her under any of your active <b>Loyalty Program</b> campaign, the above code block shall execute upon the reward rules configured by you on the AppVirality Dashboard.
Rewarding a customer under any active Loyalty Program campaign needs the reward event to be recorded.

Hence, it is recommended you set up a process to select/identify users who seem to be loyal, i.e. make purchases regularly, etc. and mark them up with an identifier, say a Boolean user property <b>Loyal</b>.

That way upon each conversion event, you can execute above code block only when Loyal is TRUE. Thus you will ensure that only your loyal customers are being rewarded and not everyone.

Additionally, you will need to set up a dedicated campaign for Loyalty program in your AppVirality Dashboard. Your campaign rules will dictate the rewards for your Loyal users.

Navigate to: Dashboard >> Create Campaign >> Loyalty Program >> Set up your campaign here

![Alt text](https://avdocsstorage.blob.core.windows.net/developerdocs/2016/09/Loyalty-Campaign.png)