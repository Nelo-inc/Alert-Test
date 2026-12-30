# Alert Test

Android project for **local testing of Cell Broadcast / CMAS / ETWS alert UI**. It is a test utility, not an official emergency-alert application and it does not transmit real carrier Cell Broadcast messages.

## Build

1. Open this repository in Android Studio.
2. Allow Android Studio to install the required Android Gradle Plugin / Gradle and SDK components.
3. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**, or run `./gradlew assembleDebug`.
4. The debug APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

The project currently uses the original Gradle 6.1.1 / Android Gradle Plugin 4.0.1 setup. Newer Android Studio versions may recommend upgrading these build tools.

## Display over other apps

The launcher screen contains an opt-in switch. Enabling it opens Android's system permission page for **Display over other apps**. Granting that permission allows test-alert windows to be shown above other apps. Disable the switch or revoke the permission in Android Settings to turn this off.

Every generated alert is clearly marked **[TEST ALERT]** and **TEST ONLY — NOT A REAL EMERGENCY ALERT**. Use only on your own device for testing; do not use it to imitate a real public warning or alarm other people.
