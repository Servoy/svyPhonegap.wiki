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

### getStatus
Get status of scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

### show
Show the scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

### scan
Scan a QR code using phone camera

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

### destroy
Remove the QR Scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

### cancelScan
Hides the QR Scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

### hide
Hides the QR Scanner

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional

### enableLight
turns on flash of camera if available

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

### disableLight
turns off flash of camera

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional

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
