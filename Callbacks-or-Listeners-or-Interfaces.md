AppVirality provides various interfaces with its SDK that can be used to receive a callback upon successful execution or in case of some error while executing the API. You can use these callbacks to track the execution of the API, check if the API call is successful or not, receive API response data or some other data depending on the API, get error message in case the API call gets failed.

Below is a full list of interfaces provided by the AppVirality SDK, you can check them out to know their use case and the data returned in the callback.

1. CheckAttributionListener
----------------------

Callback interface for when the "/checkforattribution" API finishes execution. This interface is used to receive a callback while checking the attribution status for the user.

<H4>Public Methods</H4>

void onResponse(JSONObject responseData, String errorMsg);