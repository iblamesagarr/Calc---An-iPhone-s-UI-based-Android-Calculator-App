# iPhone-style Android Calculator

A small native Android calculator built with Kotlin and Jetpack Compose, with a layout inspired by the iPhone calculator.

## Features

- Addition, subtraction, multiplication, and division
- Sign toggle and percentage
- Clear and decimal input
- Responsive display for longer expressions

## Build

Open the project in Android Studio, allow Gradle sync to finish, then run the `app` configuration on an Android device or emulator. The project uses Android SDK 36 and supports Android 7.0 (API 24) and newer.

To build a debug APK from the project root:

```bash
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`.