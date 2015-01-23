## Concept
The Extension is a way to extend the ability of the Crosswalk runtime. By creating an extension, you can introduce new objects or functions to the Javascript world, and implement those functionalities based on the native codes, written in either Objective-C or Swift. An Crosswalk Extension consist of:

* Native source codes (in Objective-C or Swift):
  * An extension class derived from XWalkExtension.
* JavaScript wrapper (Optional):
  * A JavaScript file which exposes the Java code to an app running on Crosswalk.
* Configuration:
  * A manifest.json file to wire up the JavaScript wrapper with the Java classes.

## How to write an extension
In this section we are trying to show you the way to implement an extension.

### Subclass XWalkExtension

### Javascript codes auto generation
* methodPrefix = "jsfunc_"
* getterPrefix = "jsprop_"
* setterPrefix = "setJsprop_"
* ctorPrefix = "initFromJavaScript:"

## Extension API

### XWalkExtension

### XWalkDelegate

### XWalkChannel

### XWalkReflection