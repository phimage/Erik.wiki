<img src="https://raw.githubusercontent.com/phimage/Erik/master/logo.png">

## Create a simple unit test
[Writing Tests of Asynchronous Operations](https://developer.apple.com/library/watchos/documentation/DeveloperTools/Conceptual/testing_with_xcode/chapters/04-writing_tests.html)
```swift
func testSomething() {
    let url: NSURL = // ...
    let expectation = self.expectationWithDescription("description")
    Erik.visitURL(url) { (obj, err) -> Void in
        if let error = err {
           XCTFail("\(error)")
        }
        else if let document = obj {
           if /* check something into doc */ {
              expectation.fulfill()
           }
        }
    }
    self.waitForExpectationsWithTimeout(20, handler: { error in
        XCTAssertNil(error, "Oh, we got timeout")
    })
}          
```
## Advanced features

```swift
if let engine = Erik.sharedInstance.layoutEngine as? WebKitLayoutEngine {
    let webView: WKWebView = engine.webView
    // add WKUserScript
    // add WKScriptMessageHandler
    // set a WKNavigationDelegate
}
```

## Sample
[OAuthSwift](https://github.com/dongri/OAuthSwift/blob/master/OAuthSwiftTests/ServicesTests.swift) : fill connexion information, submit form then authrorize and finally handle callback redirection into WKNavigationDelegate