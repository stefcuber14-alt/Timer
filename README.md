# QuickTimer

QuickTimer is an Android timer app built with Capacitor.

## Get the Android app

1. Open the **Actions** tab in this repository.
2. Select **Build QuickTimer Android APK**.
3. Open the latest successful run.
4. Download the **QuickTimer-Android** artifact.
5. Extract the ZIP and install the APK on your Android device.

The APK is built automatically whenever the app or build configuration changes on the main branch.

## Build locally

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
