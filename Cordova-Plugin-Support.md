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

In this section we'd like to show you a simple demo application with `org.apache.cordova.device` embedded to demonstrate the processes to create an application with Cordova Plugin support.

### Setup Workspace

#### Create Workspace
1. Make a directory called `cordova-device-demo` as the working directory for the demo apps.
  ```bash
  mkdir cordova-device-demo
  cd cordova-device-demo
  ```

2. Crate Workspace

  Open Xcode, create an empty workspace named `DeviceDemoWorkspace` in this directory.

  As we need to embed the libraries built by the sub-projects into the demo application, we have to setup the workspace's build location to be relative to the workspace.

  >In `File` -> `Workspace Settings...`, click `Advanced...` in `Build` tab to open the `Build Location` settings. Select `Custom` -> `Relative to Workspace`, and leave the default value as it is.

  >Now the Products directory path should be: `path/to/cordova-device-demo/Build/Products`.

#### Initiate crosswalk-ios
1. Clone & Initialisation

  As Cordova support depend on the Cordova upstream repo which is imported as a submodule, we need to initiate it after clone. 
  ```bash
  git clone git@github.com:crosswalk-project/crosswalk-ios.git
  cd crosswalk-ios; git submodule update --init --recursive; cd -;
  ```

#### Import Depending Projects
1. Add `XWalkView` and `Cordova` project into the workspace
  >In `File` -> `Add Files to "DeviceDemoWorkspace"...`, choose:

  >`crosswalk-ios/XWalkView/XWalkView.xcodeproj`

  >`crosswalk-ios/Cordova/Cordova.xcodeproj`

  > to add those two projects into the workspace.

2. Build `Cordova` on `iOS Device` to test if the configuration works.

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

## Demos

In [Demos/Cordova](https://github.com/crosswalk-project/crosswalk-ios/tree/master/Demos/Cordova), there're two demos to demonstrate the usage of Cordova plugin support. You may try them out to see how it works.