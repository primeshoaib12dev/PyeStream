# PyeStream rebrand report

## Applied
- App display name changed to PyeStream.
- Android namespace and application ID set to `com.shoaib.pystream`.
- Kotlin source and test packages moved from `com.example` to `com.shoaib.pystream`.
- Replaced the launcher artwork with a new violet/blue cinematic play-mark icon across launcher densities and adaptive icon resources.
- Updated app theme primary accents to violet and blue.
- Removed Telegram join dialog, settings entry, and app-open Telegram popup flow.
- Added an Official YouTube Channel entry pointing to Shoaib's supplied channel.
- Updated creator/app wording, download folder label, share text, notification text, and README.
- Preserved the upstream LICENSE file and third-party/provider names.
- Disabled polling of the upstream AnyFilm update manifest. Configure a PyeStream-owned update manifest before enabling in-app updates.

## Build status
- `./gradlew assembleDebug` was attempted.
- Build could not start because the Gradle wrapper distribution was not cached and this environment could not resolve `services.gradle.org` (network unavailable).
- Therefore no APK is claimed as built or tested. Build from Android Studio or a machine with network access and the Android SDK installed.
- Release signing is not configured in this archive; add your own `key.properties` and keystore securely before producing a release APK.

## Notes
- The package ID change means Android treats PyeStream as a separate app from the previous package ID. Existing installed AnyFilm data will not automatically migrate.
- Existing downloaded files in a previous `Movies/AnyFilm` folder are not deleted, but the app now uses `Movies/PyeStream`; manually move files if you want them in the new folder.
- The upstream MIT license and copyright notices are retained. Review upstream license obligations and provider terms before distributing or selling builds.
