You can show a personalized welcome screen to the new users(friends) who install the app using someone's referral, displaying them the referrer's name, image, some welcome message describing the reward on install or signup and claim options (such as SignUp or Email Gating etc). By default AppVirality generates a compelling welcome message, based on your campaign configuration settings on Dashboard. You can change this default welcome message any time in your AppVirality dashboard(i.e Left side menu > App Details > Campaign Options Menu > Landing Pages > text box under the label "Configure In-App Welcome Message").

<p align="center">
  <img src="http://proxy.ge.tt/thumbnail/8nj28ud2/0/user-99OBsz0agmUNMhn5MToLUIugwZZUVFOF68KRf-/0x675.png?ofn=Screenshot_2016-08-31-14-49-16.png"/>
</p>

To show a welcome screen use the following code blocks in your main activity.

In the <i>onCreate</i> method of your main activity, check if the user is not an existing user to display the welcome screen

```java
import com.appvirality.AppVirality;
import com.appvirality.appviralityui.activities.WelcomeScreenActivity;
...

private static final int REG_SCREEN_REQ_CODE = 100;
AppVirality appVirality = AppVirality.getInstance(this);
if(!appVirality.isExistingUser()) {
     showWelcomeScreen();
}
```

Get referrer details from the SDK, if the conditions in the following code block are true save install event and display welcome screen

```java
private void showWelcomeScreen() {
appVirality.getReferrerDetails(new AppVirality.ReferrerDetailsReadyListener() {
       @Override
       public void onReferrerDetailsReady(JSONObject referrerDetails) {
           // check if the user has referrer and is not an existing user
           if (referrerDetails != null && appVirality.isReferredUser() && !appVirality.isExistingUser()) {
                if (!referrerDetails.optString("friend_reward_event").equalsIgnoreCase("Install")) {
                     appVirality.saveConversionEvent("Install", null, null, null, Constants.GrowthHackType.Word_of_Mouth, new AppVirality.ConversionEventListener() {
                         @Override
                         public void onResponse(boolean isSuccess, String message, String errorMsg) {
                             // isSuccess would be True if conversion event is successful, else would be False
                         }
                    });
                }
                // Replace WelcomeScreenActivity with your own welcome screen if you are not using AppViralityUI
                Intent intent = new Intent(MainActivity.this, WelcomeScreenActivity.class);
                intent.putExtra("referrer_details", referrerDetails.toString());
                startActivityForResult(intent, REG_SCREEN_REQ_CODE);
                // Set the user as existing user after displaying the welcome screen, to
                // avoid welcome screen getting displayed on subsequent launches
                appVirality.setExistingUser();
           }
      }
});
}
```

In case the reward is on signup, show the registration or signup screen as the welcome screen closes

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
     super.onActivityResult(requestCode, resultCode, data);
     if (requestCode == REG_SCREEN_REQ_CODE && resultCode == RESULT_OK) {
           showRegisterScreen();
     }
}
```

```
private void showRegisterScreen() {
     // Replace RegistrationActivity with your app's registration activity
     startActivity(new Intent(MainActivity.this, RegistrationActivity.class));
}
```

<b>Tip: </b>You can easily customize the welcome screen using <i>WelcomScreenActivity.java</i> class and <i>activity_welcome_screen.xml</i> layout file in the UI project.