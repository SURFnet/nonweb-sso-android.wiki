
### Methods of authorization
AppAuth SDK uses two methods to open the authorization page:
- It uses Custom Tabs, if they are available. Since it is shipped with Chrome (45 and higher), it should be available on almost all devices.
- If for any reason Custom Tabs are not available (Android version before Jelly Bean, or Chrome not updated / not installed), the SDK falls back to using the default browser.

In comparison, the nonweb-sso-android SDK uses only the browser for opening the page.
Custom tabs support could be added, which would make the flow more smooth and faster as well, but it is just as secure as using the default browser.

### Supported devices
I would like to note that the AppAuth SDK does only support devices running API level 16 and higher. As of now (Sept 2016), this covers 97% of all devices, so there might be users which could not install the app because of this limitation.
nonweb-sso-android works on all Android versions.

### App Links
AppAuth SDK also has support for [App Links](https://developer.android.com/training/app-links/index.html). This has been added in Android 6.0 (API level 23), which assigns your app to be opened for specific links. These link-app associations are verified by putting a specially formatted file hidden on that website. This ensures that the correct app will be opened.

App Links is a nice feature which solves the problem of callback interception, but due to the high API version, it is only available on 19% of all devices.

### Comparison of artifacts


