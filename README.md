# Yosemite

Yosemite is a free, minimal Android home screen forked from [Victoria Launcher](https://github.com/adelmonte/victoria-launcher). It keeps Victoria's list-based navigation and adds one layout fix: the app list now follows the same side padding setting as the home screen. This is an independent, modified build and is not an official Victoria Launcher release.

## Screenshots from my phone

### Home screen

![Yosemite home screen with KWGT clock](docs/screenshots/home.png)

### App list

![Yosemite app list with matching left padding](docs/screenshots/app-list.png)

The screenshots show my personal wallpaper, icon pack, and KWGT widget. Those items are not bundled with the launcher.

## What changed

Victoria Launcher 0.98.0 uses a fixed left inset for app list rows. On my phone, the home screen side padding is 52 dp, so app list icons and labels moved left when I opened the full list. Yosemite passes the home screen's side padding setting into the app list and applies it to app and folder rows, section headings, the settings row, and web search. The icon and label positions now stay aligned between the two views.

The Android app is named Yosemite and has a Y icon. Its package ID remains `dev.victorialauncher.padded` so the version already installed on my phone can update without losing its settings and KWGT widget. It can coexist with the original Victoria Launcher.

## Build and install

Use JDK 17 and Android SDK platform 35. Set `ANDROID_HOME` to your Android SDK directory, then run:

```sh
./gradlew :app:assembleDebug
```

Install `app/build/outputs/apk/debug/app-debug.apk`, then select Yosemite under Android Settings > Apps > Default apps > Home app. A debug build from a different computer will have a different signing key and cannot update an existing installation without uninstalling it first.

The home screen shown above uses a separately configured KWGT widget. Yosemite does not include the widget in its APK. A [shareable version of the clock](extras/kwgt/README.md) is available as a separate KWGT preset with an openly licensed font.

## Credits and license

Yosemite is based on Victoria Launcher by [adelmonte](https://github.com/adelmonte/victoria-launcher), starting from version 0.98.0. The upstream Git history and source notices are preserved. Changes for this fork were made on December 1, 2026.

This project remains licensed under [GPL-3.0-or-later](LICENSE).
