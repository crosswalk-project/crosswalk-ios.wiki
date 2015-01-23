The embedding mode enables the application developers to embed the Crosswalk runtime in their own iOS applications. They can use it as a WKWebView instance, to load web pages or the whole web application; meanwhile utilize the Crosswalk extension and Cordova plugin supports provided by the Crosswalk runtime.

## Creating an application with embedding mode
You may refer to the implementation in AppShell, which is a standalone application with a single view controller that wraps a Crosswalk extended WKWebView as its main view.

## Embedding API
The concept of Crosswalk iOS embedding API design is to bring the least intrusion to the application developers, they can use the Crosswalk embedding framework just as using the WKWebView itself. So we extends the WKWebView a little bit and the interface we introduced are as follows:

### WKWebView
We extended the WKWebView class with one public property and one public function:
```swift
public var extensionThread: NSThread
```
`extensionThread` is intended to provide a running thread for the extension instance. If it is set to nil, the extension instance will run in main thread.

```swift
public func loadExtension(object: AnyObject, namespace: String, thread: NSThread? = nil)
```
`loadExtension` is to load the extension instance object in the Crosswalk runtime, and inject the instance object under `namespace` in the Javascript world.

### XWalkExtensionFactory
This class is responsible for creating an extension instance with its name. The extension should be packed as a framework and placed into the `Frameworks` folder in the application.
```swift
public class func createExtension(name: String) -> AnyObject?
```
```swift
public class func createExtension(name: String, initializer: Selector, arguments: [AnyObject]) -> AnyObject?
```
```swift
public class func createExtension(name: String, initializer: Selector, varargs: AnyObject...) -> AnyObject?
```

### Extension
Please refers to [[Extensions]] for details.

### Cordova Plugin
Please refers to [[Cordova Plugin Support]] for details.