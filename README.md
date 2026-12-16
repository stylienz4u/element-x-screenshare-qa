# Element X Android: screen-sharing test build

An **unofficial** test build of [Element X Android](https://github.com/element-hq/element-x-android) `v26.12.1` with screen sharing turned on in calls. It is not made, endorsed or supported by Element.

**For testing only.** It is a debug build, signed with Android's debug key. Use test accounts, not real data. It installs next to the official app and appears as "Element X dbg".

## Download

Get the APK from the [Releases](../../releases) page:

- **arm64**: almost every phone. Try this one first.
- **universal**: only if the arm64 file won't install.

Android 7 or newer installs it. `SHA256SUMS.txt` lists the checksums.

## What was changed

All changes are in [`screen-sharing-on-v26.12.1.patch`](screen-sharing-on-v26.12.1.patch):

- Screen sharing is turned on in the native call library.
- The app declares the screen-capture permission and foreground service type that Android requires.
- Native calls are on by default, because the web-based calls can't share the screen on Android.
- Four unit tests cover the points above.

## Build it yourself

You need JDK 21 and the Android SDK.

```
git clone --branch v26.12.1 https://github.com/element-hq/element-x-android.git
cd element-x-android
git apply /path/to/screen-sharing-on-v26.12.1.patch
./gradlew :app:assembleFdroidDebug
```

## Licence

Element X Android is copyright Element Creations Ltd and its contributors, and is used here under the GNU Affero General Public License v3.0. The patch is released under the same licence. See [`LICENSE`](LICENSE). There is no warranty.
