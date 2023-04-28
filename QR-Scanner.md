Required Phonegap plugins
------------------
cordova-plugin-qrscanner

# API Documentation 

## Method Summary
### scan
Scan a QR code using phone camera

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | callbackSuccess | on success callback | Optional
Function | callbackError | on error callback | Optional


# Example Usage
```javascript
plugins.svyphonegapQrscanner.scan(scanSuccess,scanFail)

function scanSuccess(result){
       application.output(result)
}

function scanFail(err){
       application.output('error : ' + err)
}
```
