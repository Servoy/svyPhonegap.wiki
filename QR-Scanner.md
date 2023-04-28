Required Phonegap plugins
------------------
cordova-plugin-qrscanner

# API Documentation 

## Method Summary
### prepare
Prepare the scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

## Method Summary
### getStatus
Get status of scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

## Method Summary
### show
Show the scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

## Method Summary
### scan
Scan a QR code using phone camera

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

## Method Summary
### destroy
Remove the QR Scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

## Method Summary
### cancelScan
Hides the QR Scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

## Method Summary
### hide
Hides the QR Scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

## Method Summary
### enableLight
turns on flash of camera if available

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

## Method Summary
### disableLight
turns off flash of camera

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

## Method Summary
### useCamera
set which camera to use

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Number   | camera          |Select a camera to use (back/front) | Required
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

# Example Usage
```javascript
//first prepare the scanner 
plugins.svyphonegapQrscanner.prepare()

//call to scan a code
plugins.svyphonegapQrscanner.scan(scanSuccess,scanFail)

function scanSuccess(result){
       application.output(result)
}

function scanFail(err){
       application.output('error : ' + err)
}
```
