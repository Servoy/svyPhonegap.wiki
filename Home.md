Welcome to the svyPhonegap wiki!
This wiki provides comprehensive documentation for using the svyPhonegap web-service, which is bridge to connect Servoy to Phonegap’s native plugins.

# Getting Started

Import the [**phonegap.servoy**](https://github.com/Servoy/svyPhonegap/releases) solution and add it as a module to your main solution. The svyPhonegap service should be automatically imported with solution.
Within the onSolutionOpen event of your main solution initialize the phonegap scope as shown below:
```
function onSolutionOpen(arg, queryParams) {
//initialize phonegap module
scopes.phonegap.onSolutionOpen(arg,queryParams, onReadyCallback);

}	

function onReadyCallback(){
//device is ready, get information from a plugin
application.output(plugins.svyphonegapDevice.getDeviceInfo());
}

```
You can also add the phonegap module through source (GIT) then import as an existing project in your workspace.

# Working Example
To see a Servoy solution that utilizes this module check out [svyMobile](https://github.com/Servoy/svyMobile/).

# Building Native Binary (Android/IOS)
Use Servoy's [Cloud Control Center](https://admin.servoy-cloud.eu/). The service will help you fill out the configurations required and generate a native mobile binary.

![image](https://github.com/Servoy/svyMobile/assets/7150474/94e9c8b2-0996-4a9c-a484-f466521c812a)
![image](https://github.com/Servoy/svyMobile/assets/7150474/38314034-1886-4e95-9a71-7f1aee620aa6)
![image](https://github.com/Servoy/svyMobile/assets/7150474/6b3a354c-8bf6-40ac-ba37-26b2bc2df7cd)
![image](https://github.com/Servoy/svyMobile/assets/7150474/978a4de7-11d6-4657-998f-cd1a65535742)
![image](https://github.com/Servoy/svyMobile/assets/7150474/22cd3cfe-f61c-4389-9287-094771adacd2)  

If you need to generate certificates for the relevant app store(s) read this [guide](https://docs.google.com/document/d/e/2PACX-1vTVw6Q4RYwnZE9F4f_-kRxxhFX-yV0adL_wdHwADJMNLGwBa9fUQaEF2LWuW3xD_kW3sOowrQZEXbvY/pub?&embedded=true).

# Documentation on specific services or plugins
For the web services to function, we need to have also installed the particular phonegap plugins mentioned.

[Browser](https://github.com/Servoy/svyPhonegap/wiki/Browser) In-app browser related functions

[Camera](https://github.com/Servoy/svyPhonegap/wiki/Camera) Camera and media functions

[Location](https://github.com/Servoy/svyPhonegap/wiki/Location) Geolocation functionality

[Push Notifications](https://github.com/Servoy/svyPhonegap/wiki/Push-Notifications) Push Notification functionality
