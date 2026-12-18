# WhoAmI

Android app for trying a Google Play release. The Play listing name is WhoAmI. The package name stays `com.anandram.sundar.testapp`.

Each profile stores a typed name, a photo, a short recording of that name, and optional notes. A photo can come from the front camera, the back camera, or the gallery, and it can be cropped or rotated later. Notes can be written, recorded, or both, including after the profile has been saved. Identify compares a new camera photo or a short recording with the saved profiles and shows the closest match. Everything stays in the app's private storage. The app has no internet permission.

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
| App name | WhoAmI |
| Icon, 512×512 | `store-listing/icon-512.png` |
| Feature graphic, 1024×500 | `store-listing/feature-graphic.png` |
| Privacy policy page | `store-listing/privacy-policy.html` |

Short description (80 characters max):

Save profiles and identify a person from a photo or voice.

Full description:

WhoAmI stores profiles on your device. Each profile has a name, a photo, and a short recording of how the name is pronounced. The photo can come from the front camera, the back camera, or the gallery. Open a profile to crop or rotate the photo, replace it, and add written or recorded notes.

Play the name recording from the profile list. Long-press a profile to select profiles and delete them. Identify takes a new photo or a short recording and matches it with the profiles saved on the phone.

Photos, recordings, and notes stay on your phone. Identify compares a new photo or recording with saved profiles on the device. WhoAmI does not use the internet.

Paste this URL into Play Console as the privacy policy:

https://sundaranandram.github.io/TestApp-pages/privacy-policy.html

The same policy is available in the app from the info button on the profile list. This README is public at https://sundaranandram.github.io/TestApp-pages/readme.html. The app source stays in the private TestApp repository. The public site is a separate repository, [TestApp-pages](https://github.com/sundaranandram/TestApp-pages), and it contains only this README and the privacy policy.

Declare the app as not designed for children. Play may also ask for a short video showing the camera and microphone in use, including taking a profile photo and recording a name.

## Data safety form

The app collects data and does not share it. Collection is optional, because the empty profile list works with no data. Purpose for every type: App functionality.

| Data type | Collected | Shared |
| --- | --- | --- |
| Personal info → Name | Yes | No |
| Photos and videos → Photos | Yes | No |
| Audio → Voice or sound recordings | Yes | No |
| Other user-generated content → Other user-generated content | Yes | No |

Photos include camera captures and photos chosen from the gallery. Voice recordings include the spoken name, voice notes, and the short clip used by Identify. Written notes are other user-generated content.

- Encrypted in transit: Yes. The app does not transmit user data.
- Users can request deletion: Yes. Deletion is the in-app Delete action for profiles and notes. Uninstalling the app removes the rest.
- No advertising, analytics, or account data.
- Identify uses a new photo or short recording only to compare it with saved profiles. That capture is not saved as a new profile.

Sensitive permission declarations:

- `android.permission.CAMERA` — taking or replacing a profile photo, and capturing a photo for Identify.
- `android.permission.RECORD_AUDIO` — recording the spoken name, a voice note, or a short clip for Identify, and only while that screen is open.

The gallery uses the system photo picker. The app does not request broad photo-library access.

Target SDK is 36, which is the Play requirement for updates after August 31, 2026. `versionCode` is 2 and `versionName` is 1.1.0. Raise `versionCode` before every later upload. If you turn on Play deobfuscation, upload `app/build/outputs/mapping/release/mapping.txt` with that release.

Identify runs entirely on the phone. The app still has no internet permission, and the models are packaged in the app.

The bundled models are YuNet (MIT), AuraFace-v1 (Apache License 2.0, trained by fal on commercially usable data), and a LibriSpeech speaker encoder (Apache License 2.0 weights; LibriSpeech is CC BY 4.0). The runtimes are ONNX Runtime (MIT) and LiteRT (Apache License 2.0). None of these licenses limits the app to research or non-commercial use. Attribution and license texts are in `licenses/` and are packaged in the app. The earlier MobileFaceNet and VoxCeleb speaker models are not included, because those training sets carry research or non-commercial limits.
