Welcome to the svyPhonegap wiki!
This wiki provides comprehensive documentation for using the svyPhonegap web-service, which is bridge to connect Servoy to Phonegap’s native plugins.

# Getting Started
Add dist/bridge.js and dist/index.js reference to your main index.html file within the phonegap app project directory.
```
<script type="text/javascript" src="js/index.js"></script>
<script type="text/javascript" src="js/bridge.js"></script>
```
Then initialize the bridge on load of iframe.
```
document.getElementById('iframe').addEventListener('load',
            function() {
                Bridge.init(this);               
            }
        )
```
Also initialize index.js app object to get access to pause/resume/back events.
```
 app.initialize();
```
Import svyPhonegap web service through source (GIT) or web package manager to use in your Servoy solution.

# Working Example Solution
To see a Servoy solution that utilizes this web service check out [svyMobile](https://github.com/Servoy/svyMobile/).

# Documentaion on specific services or plugins
For the web services to function, we need to have also installed the particular phonegap plugins mentioned.

[Browser](https://github.com/Servoy/svyPhonegap/wiki/Browser) In-app browser related functions

[Camera](https://github.com/Servoy/svyPhonegap/wiki/Camera) Camera and media functions

[Location](https://github.com/Servoy/svyPhonegap/wiki/Location) Geolocation functionality

[Push Notifications](https://github.com/Servoy/svyPhonegap/wiki/Push-Notifications) Push Notification functionality
