## Concept
The Extension is a way to extend the ability of the Crosswalk runtime. By creating an extension, you can introduce new objects or functions to the Javascript world, and implement those functionalities based on the native codes, written in either Objective-C or Swift. An Crosswalk Extension consist of:

* Native source codes (in Objective-C or Swift):
  * An extension class derived from XWalkExtension.
* JavaScript wrapper (Optional):
  * A JavaScript file which exposes the Java code to an app running on Crosswalk.

## How to write an extension
In this section we are trying to show you the way to implement an extension. Here are the steps:

### Create a Cocoa Touch Framework Project
1. Open Xcode, in "File" -> "New" -> "Project...", Create a "Cocoa Touch Framework" project.
2. Select the project you've created in Navigator panel, choose "File" -> "Save As Workspace..." to create a workspace for the project;
3. Added the "XWalkView" project into this workspace;
4. In the "General" tab of the project's configuration, add "XWalkView" into the "Linked Frameworks and Libraries" to make the extension project link with XWalkView.
5. Open the Info.plist of this extension project, add a new row named `XWalkExtensions` with type `Dictionary`. This section defines the mapping information between app JavaScript runtime and the native extension class. The key/value defines like this:

| Field | Type | Content | Example |
| ------------- | ------------- |:-------------:|:-----:|
| key | String | _The exposed namespace in JavaScript runtime_ | `"xwalk.sample.echo"` |
| value | String | _The native class name_ | `"EchoExtension"` |


### Write your own logic in extension


### Connect the extension with the JavaScript world

#### JavaScript to Native Mapping
* methodPrefix = "jsfunc_"
* getterPrefix = "jsprop_"
* setterPrefix = "setJsprop_"
* ctorPrefix = "initFromJavaScript:"

#### Native to Javascript callback
TODO

## Extension API

### XWalkExtension

### XWalkDelegate

### XWalkChannel

### XWalkReflection