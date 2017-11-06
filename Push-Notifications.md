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
Subscribe to a topic and get notifications
All devices are subscribed automatically to 'all' and 'ios' or 'android' topic respectively.
Topic String must match the following regular expression: "[a-zA-Z0-9-_.~%]{1,900}".

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional
String | Topic | Topic to subscribe | Required

### unubscribeFromTopic
unSubscribe from a topic and no longer receive notifications.
All devices are subscribed automatically to 'all' and 'ios' or 'android' topic respectively.
Topic String must match the following regular expression: "[a-zA-Z0-9-_.~%]{1,900}".

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional
String | Topic | Topic to unsubscribe from | Required

### onNotification
Define the behavior receiving a notification.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | onNotificationCallback | when notification is received | Optional
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

### sendNotification
Send a notification to devices that are subscribed to a particular topic.
An Server key is required from Google Firebase Cloud Messaging Service.  You can get one [here](https://firebase.google.com/).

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
//Subscribe to a topic and initialize tokens
function onShow(firstShow, event) {
	plugins.svyBlockUI.stop();
	//initialize and generate notification token
	plugins.svyphonegapPush.getToken(updateToken, error);
	plugins.svyphonegapPush.onTokenRefresh(updateToken, error)
	//subscribe to notifications where topic = svyMobile
	plugins.svyphonegapPush.subscribeToTopic(success, error, 'svyMobile')
	//when receiving a notification display a message if UI is visible.
	plugins.svyphonegapPush.onNotification(showMessage, success, error)
	return _super.onShow(firstShow, event)
}

function updateToken(t) {
	token = t;
}

function showMessage(data) {
	if (data.wasTapped) {
		plugins.dialogs.showInfoDialog('INFO', 'Notification received while UI closed.')
	} else {
		plugins.dialogs.showInfoDialog('INFO', 'Notification received while UI visible.')
	}
}

```
