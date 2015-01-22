The embedding mode enables the application developers to embed the Crosswalk runtime in their own iOS applications. They can use it as a WKWebView instance, to load web pages or the whole web application; meanwhile utilize the Crosswalk extension and Cordova plugin supports provided by the Crosswalk runtime.

## Creating an application with embedding mode

## Embedding API
The concept of Crosswalk iOS embedding API design is to bring the least intrusion to the application developers, they can use the Crosswalk embedding framework just as using the WKWebView itself. So we extends the WKWebView a little bit and the interface we introduced are as follows:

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