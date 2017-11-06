Required Phonegap plugins
------------------
cordova-plugin-fcm

# API Documentation 

## Method Summary
### onTokenRefresh
Get a callback every time a token is generated, including the initial generation.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

### getToken
Generate a token

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

### subscribeToTopic
*Subscribe to a topic and get notifications
*All devices are subscribed automatically to 'all' and 'ios' or 'android' topic respectively.
*Must match the following regular expression: "[a-zA-Z0-9-_.~%]{1,900}".

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional
String | Topic | Topic to subscribe | Required

### unubscribeFromTopic
*unSubscribe from a topic and no longer receive notifications
*All devices are subscribed automatically to 'all' and 'ios' or 'android' topic respectively.
*Must match the following regular expression: "[a-zA-Z0-9-_.~%]{1,900}".

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional
String | Topic | Topic to unsubscribe from | Required

### onNotification
*Define the behavior receiving a notification

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | onNotificationCallback | when notification is received | Optional
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

### sendNotification
*Send a notification to devices that are subscribed to a particular topic
*an Authkey is required from Google Firebase Cloud Messaging Service

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
String | authKey | FCM server key | Required
String | title | Notification Title | Required
String | body | Notification Body | Required
String | topic | send to subscribed notification topic | Optional
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional



# Example Usage
```javascript
//watch when location changes.


```
