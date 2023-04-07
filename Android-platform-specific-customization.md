This page lists [platform specific customization options](https://github.com/githubcatw/BrowserWindow/wiki/Platform-specific-customization) for Android.

## `BWAndroidConfig.SetColor(Color)`
_Introduced in Browser Window 1.1._

Sets the color of a browser window's toolbar (usually the place where the page's title or URL is shown).

Accepts a Unity [Color](https://docs.unity3d.com/ScriptReference/Color.html).
### Example
To make the custom tab red:
```c#
// Assuming androidConfig is a BWAndroidConfig
androidConfig.SetColor(Color.red);
```
To set the same color as the main camera's background (useful in UI apps):
```c#
var cam = Camera.main;
if (cam != null) {
    androidConfig.SetColor(cam.backgroundColor);
}
```

A more complete example can be found in the sample scene: [`OpenColored()`](https://github.com/githubcatw/BrowserWindow/blob/develop/Samples%7E/BWSample/Scripts/BrowserWindowSample.cs#L38)

## `BWAndroidConfig.DisableSharing()`
_Introduced in Browser Window 1.2._

Disables the sharing feature of a browser window.
### Example
```c#
// Assuming androidConfig is a BWAndroidConfig
androidConfig.DisableSharing();
```