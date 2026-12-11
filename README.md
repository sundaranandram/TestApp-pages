# TestApp

Android app for trying a Google Play release. Package name: `com.anandram.sundar.testapp`.

Each profile stores a typed name, a selfie, and a short recording of that name. Everything stays in the app's private storage. The app has no internet permission.

## Build a Play bundle

Requirements: JDK 17 and Android SDK 36 (this machine's SDK is already set in `local.properties`).

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
./gradlew :app:bundleRelease
```

Upload this file:

`app/build/outputs/bundle/release/app-release.aab`

The upload key is `upload-keystore.jks`. Passwords and the alias `upload` are in `keystore.properties`. Both files are gitignored. Keep a copy of the keystore. Play App Signing uses it as the upload key, and you will need the same key for later updates.

A debug build for a phone:

```bash
./gradlew :app:installDebug
```

## Store listing

| Asset | Path |
| --- | --- |
| App name | TestApp |
| Icon, 512×512 | `store-listing/icon-512.png` |
| Feature graphic, 1024×500 | `store-listing/feature-graphic.png` |
| Privacy policy page | `store-listing/privacy-policy.html` |

Short description (80 characters max):

Save profile photos and play a recording of each name.

Full description:

TestApp stores profiles on your device. Each profile has a name, a selfie, and a short recording of how the name is pronounced. Play the recording from the profile list. Long-press a profile to select profiles and delete them.

Photos and recordings stay on your phone. TestApp does not use the internet.

Paste this URL into Play Console as the privacy policy:

https://sundaranandram.github.io/TestApp-pages/privacy-policy.html

The same policy is available in the app from the info button on the profile list. This README is public at https://sundaranandram.github.io/TestApp-pages/readme.html. The app source stays in the private TestApp repository. The public site is a separate repository, [TestApp-pages](https://github.com/sundaranandram/TestApp-pages), and it contains only this README and the privacy policy.

Declare the app as not designed for children. Play may also ask for a short video showing the camera and microphone in use.

## Data safety form

The app collects data and does not share it. Collection is optional, because the empty profile list works with no data. Purpose for every type: App functionality.

| Data type | Collected | Shared |
| --- | --- | --- |
| Personal info → Name | Yes | No |
| Photos and videos → Photos | Yes | No |
| Audio → Voice or sound recordings | Yes | No |

- Encrypted in transit: Yes. The app does not transmit user data.
- Users can request deletion: Yes. Deletion is the in-app Delete action. Uninstalling the app removes the rest.
- No advertising, analytics, or account data.

Sensitive permission declarations:

- `android.permission.CAMERA` — taking the profile selfie.
- `android.permission.RECORD_AUDIO` — recording the spoken name while the create screen is open.

Target SDK is 36, which is the Play requirement for updates after August 31, 2026. `versionCode` is 1 and `versionName` is 1.0.0. Raise `versionCode` before every later upload. If you turn on Play deobfuscation, upload `app/build/outputs/mapping/release/mapping.txt` with that release.
