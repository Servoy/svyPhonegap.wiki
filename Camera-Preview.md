# API Documentation 

## Method Summary
### takePicture
Take a picture

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object | options | Options object example: {width:640, height:480, quality: 100} | Required
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

## Method Summary
### stopCamera
Turns off the camera preview

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

## Method Summary
### startCamera
Start the camera preview

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object | options | Options object | Required
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

## Method Summary
### setCameraOption
Start the camera preview

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object | property | property name | Required
Object | property | property value | Required
Function | successCallback | on success callback | Optional
Function | errorCallback | on error callback | Optional

All of the options object's parameters can be acquired from the [cordova-plugin-camera-preview](https://github.com/cordova-plugin-camera-preview/cordova-plugin-camera-preview) site.

# Example Usage
```javascript
var options = {
		x: 0,
		y: 0,
		width: controller.getFormWidth(),
		height: controller.getPartHeight(JSPart.BODY - 100),
		camera: 1, //use back camera
		toBack: true,
		tapPhoto: true,
		tapFocus: true,
		previewDrag: false,
		storeToFile: false,
		disableExifHeaderStripping: false
	};
// add some custom css to the body (as we will be using this to preview)
plugins.ngclientutils.addClassToDOMElement('body','camera-override');
plugins.svyphonegapCamerapreview.startCamera(options);


```