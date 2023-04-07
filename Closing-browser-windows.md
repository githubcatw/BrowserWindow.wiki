On some platforms apps have to manually tell the OS to close browser a window; they aren't closed automatically, e.g. when opening an app's [deep link](https://docs.unity3d.com/Manual/deep-linking.html).

Since 1.2 (currently in beta in the `dev` branch) you can close a browser window with `BrowserWindow.Close();`

Note that this currently works on iOS only, as on Android deep links work fine.