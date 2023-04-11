## Opening a browser window
The simplest way to open a browser window is with `BrowserWindow.Open`.

Here's an example:
```c#
using NT.BrowserWindow;
// ...
void OpenInfo() {
   BrowserWindow.Open("https://github.com/githubcatw/BrowserWindow");
}
```

Calling `OpenInfo()` will open this repository in a web browser.

### Advanced settings
On some platforms there are extra platform-specific settings for browser windows - see the page on [platform-specific customization](https://github.com/githubcatw/BrowserWindow/wiki/Platform-specific-customization).

## Closing a browser window
On some platforms apps have to manually tell the OS to close browser a window; they aren't closed automatically, e.g. when opening an app's [deep link](https://docs.unity3d.com/Manual/deep-linking.html).

Since 1.2 (currently in beta in the `dev` branch) you can close a browser window with `BrowserWindow.Close();`

Note that this currently works on iOS only, as on Android deep links work fine.