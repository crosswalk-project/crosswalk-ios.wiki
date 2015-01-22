The embedding mode enables the application developers to embed the Crosswalk runtime in their own iOS applications. They can use it as a WKWebView instance, to load web pages or the whole web application; meanwhile utilize the Crosswalk extension and Cordova plugin supports provided by the Crosswalk runtime.

## Creating an application with embedding mode

## Embedding API

### WKWebView
```swift
public var extensionThread: NSThread
```
```swift
public func loadExtension(object: AnyObject, namespace: String, thread: NSThread? = nil)
```

### Extension
Please refers to [[Extensions]] for details.

### Cordova Plugin
Please refers to [[Cordova Plugin Support]] for details.