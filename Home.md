Welcome to the svyPhonegap wiki!
This wiki provides comprehensive documentation for using the svyPhonegap web-service, which is bridge to connect Servoy to Phonegap’s native plugins.

# Building Native Binary (Android/IOS)
Use Servoy's [Phonegap Build Generator](https://svymobile.servoy.com/solutions/phonegapUtils/index.html#main).  This application can help you fill out the template source required by [Phonegap Cloud Build](https://build.phonegap.com/apps).  It includes all of the plugins that Servoy currently supports.

If you need to generate certificates for the app store more information read this [phonegap guide](https://docs.google.com/document/d/e/2PACX-1vTVw6Q4RYwnZE9F4f_-kRxxhFX-yV0adL_wdHwADJMNLGwBa9fUQaEF2LWuW3xD_kW3sOowrQZEXbvY/pub?&embedded=true).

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

# Documentation on specific services or plugins
For the web services to function, we need to have also installed the particular phonegap plugins mentioned.

[Browser](https://github.com/Servoy/svyPhonegap/wiki/Browser) In-app browser related functions

[Camera](https://github.com/Servoy/svyPhonegap/wiki/Camera) Camera and media functions

[Location](https://github.com/Servoy/svyPhonegap/wiki/Location) Geolocation functionality

[Push Notifications](https://github.com/Servoy/svyPhonegap/wiki/Push-Notifications) Push Notification functionality
