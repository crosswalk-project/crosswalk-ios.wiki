#Cordova Plugin Support

## Concept

Crosswalk for iOS provides the Cordova Plugins support by introducing the Cordova.framework based on the Crosswalk Extension. The `XWalkCordovaExtension` is responsible for managing the life cycle of the Cordova Plugins, simulates the environment that Cordova Plugin runs, and provides the functionalities that Cordova Plugin needs based on Crosswalk Extension framework. You can leverage the existing Cordova Plugins to extend Crosswalk's functionalities without changing any code of the plugins.

## Cordova Plugin API

We are going to support all the Cordova Plugin API in the comming future, the status of API availability is:

###  Supported
* [org.apache.cordova.device](https://github.com/apache/cordova-plugin-device)
* [org.apache.cordova.file](https://github.com/apache/cordova-plugin-file)
* [org.apache.cordova.splashscreen](https://github.com/apache/cordova-plugin-splashscreen)

### Under Development
* [org.apache.cordova.battery-status](https://github.com/apache/cordova-plugin-battery-status)
* [org.apache.cordova.camera](https://github.com/apache/cordova-plugin-camera)
* [org.apache.cordova.console](https://github.com/apache/cordova-plugin-console)
* [org.apache.cordova.contacts](https://github.com/apache/cordova-plugin-contacts)
* [org.apache.cordova.device-motion](https://github.com/apache/cordova-plugin-device-motion)
* [org.apache.cordova.device-orientation](https://github.com/apache/cordova-plugin-device-orientation)
* [org.apache.cordova.dialogs](https://github.com/apache/cordova-plugin-dialogs)
* [org.apache.cordova.file-transfer](https://github.com/apache/cordova-plugin-file-transfer)
* [org.apache.cordova.geolocation](https://github.com/apache/cordova-plugin-geolocation)
* [org.apache.cordova.globalization](https://github.com/apache/cordova-plugin-globalization)
* [org.apache.cordova.inappbrowser](https://github.com/apache/cordova-plugin-inappbrowser)
* [org.apache.cordova.media](https://github.com/apache/cordova-plugin-media)
* [org.apache.cordova.media-capture](https://github.com/apache/cordova-plugin-media-capture)
* [org.apache.cordova.network-information](https://github.com/apache/cordova-plugin-network-information)
* [org.apache.cordova.vibration](https://github.com/apache/cordova-plugin-vibration)
* [org.apache.cordova.statusbar](https://github.com/apache/cordova-plugin-statusbar)

It is warmly welcomed that you can contribute together with us to enable more Cordova Plugins for Crosswalk.

## Quickstart

In this section we'd like to show you a simple demo to build an applicaiton with Cordova Plugin support.

### Preparation
1. Clone the `crosswalk-ios` project.
2. Create an application called `DeviceDemo` and save it as workspace (`File -> Save As Workspace...`).
3. Import `XWalkView` and `Cordova` project into the workspace, link the `XWalkView.framework` and `Cordova.framework` and embed them into the app bundle.
4. For quick demo, replace `ViewController.swift`, `AppDelegate.swift` and `Main.storyboard` with the corresponding files in `crosswalk-ios/AppShell/AppShell`, which has setup a WKWebView instance for you.
5. Create the `www` directory to place your HTML5 resources, as well as an `index.html` as your entry page.

### Import Cordova Plugin
1. Clone [org.apache.cordova.device](https://github.com/apache/cordova-plugin-device), import `CDVDevice.h` and `CDVDevice.m` into your `DeviceDemo` target.
2. Create `plugins/org.apache.cordova.device` directory in `www`, and copy the whole `www` directory of `cordova-plugin-device` into it.
3. Create `cordova_plugins.js` file inside `www`, with the contents as follows:

```javascript
cordova.define('cordova/plugin_list', function(require, exports, module) {
module.exports = [
    {
        "file": "plugins/org.apache.cordova.device/www/device.js",
        "id": "org.apache.cordova.device.device",
        "clobbers": [
            "device"
        ]
    }
];
module.exports.metadata =
// TOP OF METADATA
{
    "org.apache.cordova.device": "0.2.12"
}
// BOTTOM OF METADATA
});
```
Then add it into the `DeviceDemo` project.

4. Create a `manifest.plist` and add it to `DeviceDemo` target, then add:
  * `start_url` with String type and `index.html` as value.
  * `xwalk_extensions` with Array type, and add:
    * `xwalk.cordova` as an entry.
  * `cordova_plugins` with Array type and add an item of Dictionary type within it. In the dictionary type add:
    * `class` for key and `CDVDevice` for value;
    * `name` for key and `Device` for value;

### Create Your Application
1. Write your own web applications. You can access the `Device` object in your javascript context.
