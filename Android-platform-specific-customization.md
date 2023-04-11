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

A more complete example can be found in the sample scene: [`OpenColored()`](https://github.com/githubcatw/BrowserWindow/blob/main/Samples%7E/BWSample/Scripts/BrowserWindowSample.cs#L38)

## `BWAndroidConfig.DisableSharing()`
_Introduced in Browser Window 1.2._

Disables the sharing feature of a browser window.
### Example
```c#
// Assuming androidConfig is a BWAndroidConfig
androidConfig.DisableSharing();
```

## `BWAndroidConfig.SetAnimations(BWAndroidAnimations, BWAndroidAnimations)`
_Introduced in Browser Window 1.2._

Sets the animations of a browser window. Accepts `BWAndroidAnimations` objects - the first is the start animation and the second is the exit animation.

### `BWAndroidAnimations` and how Android browser window animations work
`BWAndroidAnimations` is a class that holds the [animation resource](https://developer.android.com/guide/topics/resources/animation-resource) IDs for the entrance and exit animations.

When Android has to switch from your game to the browser window, it plays the _start_ animations - specifically the _entrance_ animation on the browser window and the _exit_ animation on the game window. Once the user is done with the browser window and closes it, Android plays the _exit_ animations - the _exit entrance_ animation on the game window and the _exit exit_ animation on the browser window.

By default you can use the 4 animations provided [by Android in `android.R.anim`](https://developer.android.com/reference/android/R.anim), which are already available in Browser Window as presets - `BWAndroidAnimations.Fade` (default) corresponds to `fade_in` and `fade_out`, while `BWAndroidAnimations.SlideLeft` corresponds to `slide_in_left` and `slide_out_right`.

### Example
To make the browser window appear by sliding in from the left and close with a fade:
```c#
// Assuming androidConfig is a BWAndroidConfig
androidConfig.SetAnimations(
    BWAndroidAnimations.SlideLeft,
    BWAndroidAnimations.Fade
);
```

To make a custom start animation which slides in the browser window and fades out the game window:
```c#
// Assuming androidConfig is a BWAndroidConfig
var startAnim = new BWAndroidAnimations(BWAndroidAnimations.R_SLIDE_IN_LEFT, BWAndroidAnimations.R_FADE_OUT);
androidConfig.SetAnimations(
    startAnim,
    BWAndroidAnimations.Fade
);
```

A more complete example can be found in the sample scene: [`OpenSlide()`](https://github.com/githubcatw/BrowserWindow/blob/dev/Samples~/BWSample/Scripts/BrowserWindowSample.cs#L57).

## `BWAndroidConfig.SetStartAnimation(BWAndroidAnimations)`
_Introduced in Browser Window 1.2._

Sets the start animation of a browser window. Accepts a `BWAndroidAnimations` object.

For more information about animations see [the documentation on BWAndroidAnimations](https://github.com/githubcatw/BrowserWindow/wiki/Android-platform-specific-customization#bwandroidanimations-and-how-android-browser-window-animations-work).

### Example
To make the browser window appear by sliding in from the left:
```c#
// Assuming androidConfig is a BWAndroidConfig
androidConfig.SetStartAnimation(BWAndroidAnimations.SlideLeft);
```

## `BWAndroidConfig.SetExitAnimation(BWAndroidAnimations)`
_Introduced in Browser Window 1.2._

Sets the exit animation of a browser window. Accepts a `BWAndroidAnimations` object.

For more information about animations see [the documentation on BWAndroidAnimations](https://github.com/githubcatw/BrowserWindow/wiki/Android-platform-specific-customization#bwandroidanimations-and-how-android-browser-window-animations-work).

### Example
To make the browser window close by sliding out:
```c#
// Assuming androidConfig is a BWAndroidConfig
androidConfig.SetExitAnimation(BWAndroidAnimations.SlideLeft);
```