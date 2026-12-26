# PyeStream

<p align="center"><img src="assets/logo.png" alt="PyeStream logo" width="120"/></p>

<p align="center"><strong>PyeStream — Made by Shoaib</strong></p>

PyeStream is an Android media application built with Kotlin, Jetpack Compose and AndroidX Media3. The project includes movie and series discovery, provider integrations, live TV, music playback, downloads, watchlists, playback history and casting features. Availability depends on the configured third-party providers and their terms.

## Creator
- Developer: **Shoaib**
- Official YouTube: https://youtube.com/@primeshoaib12?si=4nCMET_pfrrcl0H4

## Technology
- Kotlin and Jetpack Compose / Material 3
- MVVM, Coroutines and Flow
- AndroidX Media3 ExoPlayer
- Retrofit and OkHttp
- Room Database
- Coil Compose
- Google Cast integration

## Build
Requirements: Android Studio with a compatible JDK and Android SDK installed.

```bash
./gradlew clean
./gradlew assembleDebug
./gradlew assembleRelease
```

Debug APK output: `app/build/outputs/apk/debug/PyeStream-debug.apk` (if the configured Android Gradle Plugin supports custom output names).

A release APK requires a valid signing configuration in `key.properties` and its keystore. Do not commit signing credentials.

## License and attribution
This repository retains the upstream MIT license and original copyright notices. PyeStream branding and modifications are maintained by Shoaib. Third-party libraries, providers, services, trademarks and content remain the property of their respective owners and are subject to their own terms. This app does not grant rights to third-party media or services; use only content and integrations you are authorized to access.
