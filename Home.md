![logo](https://raw.githubusercontent.com/phimage/Erik/master/logo.png)

## Advanced features

```swift
if let engine = Erik.sharedInstance.layoutEngine as? WebKitLayoutEngine {
    let webView: WKWebView = engine.webView
    // add WKUserScript
    // add WKScriptMessageHandler
    // set a WKNavigationDelegate
}
```