Welcome to the svyPhonegap wiki!
This wiki provides comprehensive documentation for using the svyPhonegap web-service, which is bridge to connect Servoy to Phonegap’s native plugins.

# Building Native Binary (Android/IOS)
Use Servoy's [Phonegap Build Generator](https://svymobile.servoy.com/solutions/phonegapUtils/index.html#main) (currently in beta status).  This application can help you fill out the template source required by [Phonegap Cloud Build](https://build.phonegap.com/apps).  It includes all of the plugins that Servoy currently supports.

# Getting Started with API

Import the [**phonegap.servoy**](https://github.com/Servoy/svyPhonegap/releases) solution and add it as a module to your main solution. Then install the svyPhonegap Web package service package.
For the onSolutionOpen event initialize the phonegap scope as shown below:
```
function onSolutionOpen(arg, queryParams) {
//initialize phonegap module
scopes.phonegap.onSolutionOpen(arg,queryParams);

}	

```
You can import svyPhonegap web service and phonegap module through source (GIT) or web package manager to use in your Servoy solution.  OR just import the phonegap.servoy within the IDE.

# Working Example Solution
To see a Servoy solution that utilizes this web service check out [svyMobile](https://github.com/Servoy/svyMobile/).

# Documentaion on specific services or plugins
For the web services to function, we need to have also installed the particular phonegap plugins mentioned.

[Browser](https://github.com/Servoy/svyPhonegap/wiki/Browser) In-app browser related functions

[Camera](https://github.com/Servoy/svyPhonegap/wiki/Camera) Camera and media functions

[Location](https://github.com/Servoy/svyPhonegap/wiki/Location) Geolocation functionality

[Push Notifications](https://github.com/Servoy/svyPhonegap/wiki/Push-Notifications) Push Notification functionality
