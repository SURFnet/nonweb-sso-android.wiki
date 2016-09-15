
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

Because the AppAuth SDK has the `support:customtabs` library as a dependency, it's method count is above 10 000. Luckily almost all of these comes from the `support-v4` library, which is already available in 99% of the apps, so if we don't count that, we get a method count under 1000, and an aar size around 100KB, which is fairly small.

The same is the case with nonweb-sso-android. Because we use the annotations library to make add some friendly checks to the code, the `support-v4` library is pulled in here as well. If we don't count that, we get a method count of 54 and an aar size of 8KB.

The size of both libraries is small enough to not be a problem when integrating any of the two.

### API

The AppAuth SDK gives you a lot of customizability, but you also need to use more code to integrate it.
In nonweb-sso-android, the integration can be done by one method call, and the app will use an activity from the library to handle the state changes and callbacks. AppAuth asks you to do this yourself by wiring the calls into your own activity, this way you have more control over what happens, but it takes more time and effort to get it up running.

An extra thing to note is that the AppAuth SDK has built in OpenID support. This means that it can also integrate with OpenID providers such as Facebook, Google, Twitter, allowing users to log in with their 3rd party accounts into your app.