# Dynamic Android

An iPhone-style Dynamic Island for Android, built for the Galaxy Z Fold 8.

New notifications grow out of the front camera as a small island, show the app, title and text for a few seconds, and then slip back into the camera. Tap the island to open the notification.

> **Early version.** The app is still changing, so behavior, settings and this guide may change between releases.

## Why

There are already a few apps that bring the Dynamic Island to Android, but they are full of ads. So I decided to build my own.

## Requirements

- Android 16 or later
- Tested on the Galaxy Z Fold 8 with One UI 9, on both the cover screen and the main screen

## Setup

### 1. Install the app

Download the latest `dynamic-android-vX.Y.Z.apk` from [Releases](https://github.com/rim95dev/dynamic-android/releases) on the phone and open it. If the phone asks, allow your browser or file manager to install unknown apps. Later versions install over it the same way and keep your settings.

If a copy built with a different signing key is installed, such as one you built yourself, uninstall it first. Android refuses to update an app whose signature has changed.

To build the app yourself instead, see [Development](#development).

#### If Play Protect blocks the install

Google Play Protect may stop the install with **App blocked to protect your device**. On many phones, including in Korea, it blocks apps installed from a browser, messaging app or file manager when they ask for notification access or accessibility, and this app needs both to work. Install it in one of these two ways instead, and install later versions the same way.

**Over USB with adb.** Play Protect does not check installs over adb this way, so it can stay on.

1. On the phone, open Settings → About phone → Software information and tap **Build number** seven times. Then open Settings → Developer options and turn on **USB debugging**.
2. On a computer, install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Connect the phone with a USB cable and allow USB debugging when the phone asks.
3. Run:

   ```sh
   adb install dynamic-android-vX.Y.Z.apk
   ```

On Samsung phones, Auto Blocker also blocks commands over USB. If adb cannot find the phone, turn off Settings → Security and privacy → Auto Blocker, and turn it back on after installing.

**With Play Protect turned off for a moment.** In the Play Store, tap your profile picture → **Play Protect** → the settings icon, and turn off **Scan apps with Play Protect**. Install the APK, then turn the setting back on right away.

### 2. Allow the two permissions

Open **Dynamic Android** and turn on both permissions from its first screen.

- **Accessibility service**: tap **Open settings**, find **Dynamic Island** under installed apps and turn it on. The app uses it only to draw the island above the status bar.
- **Notification access**: tap **Open settings** and turn on **Dynamic Island notifications**. The app uses it to read new notifications.

Apps installed from an APK file usually start with these switches greyed out, because Android keeps them locked until you allow restricted settings for the app:

1. Tap the greyed-out switch once and close the **Restricted setting** message. The option in the next step appears only after this.
2. Open Settings → Apps → **Dynamic Android**, tap ⋮ in the top right corner and choose **Allow restricted settings**. Confirm with your fingerprint or PIN.
3. Go back and turn on both switches.

If ⋮ does not show the option, you can allow it over adb instead:

```sh
adb shell appops set io.github.rim95dev.island ACCESS_RESTRICTED_SETTINGS allow
```

### 3. Turn off the system pop-ups

The island does not replace your phone's own notification pop-ups. Android does not let an app hide them, so **if you leave them on, every notification shows up twice**: once as the system pop-up and once in the island.

On Samsung phones, turn them off over adb:

```sh
# Turn off the standard pop-ups ("Detailed" style).
adb shell settings put global heads_up_notifications_enabled 0

# Switch away from the "Brief" style (edge lighting), which ignores the setting above.
adb shell settings put system edge_lighting 0
```

You need both. With only the first one, Samsung's brief pop-ups still appear.

To bring the pop-ups back:

```sh
adb shell settings put global heads_up_notifications_enabled 1
adb shell settings put system edge_lighting 1
```

Without adb, you can turn off pop-ups app by app in the phone's settings instead (Apps → the app → Notifications → Notification categories → turn off pop-ups). Menu names differ between One UI versions. Keep sound or vibration on for those apps, because the island skips silent notifications.

Once the pop-ups are off, notifications from apps you hide in the island settings only appear in the notification shade.

### 4. Let the island read verification codes

Since Android 15, the system marks notifications that carry a login or verification code as sensitive and hides their text from apps like this one. The island then shows **Sensitive notification content hidden** instead of the message, and cannot show or copy the code.

To let the island read them, run this once over adb:

```sh
adb shell appops set io.github.rim95dev.island RECEIVE_SENSITIVE_NOTIFICATIONS allow
```

If the text is still hidden, turn the app's notification access off and on again. The app has no internet permission, so the codes it reads never leave the phone.

To hide them from the app again, run the same command with `ignore` instead of `allow`. Uninstalling the app also resets it.

### 5. Line up the island with the camera

Open **Camera position → Adjust**. The screen turns white and shows dashed lines that cross at the island's center, with a ring for the island's circle. Change **Horizontal**, **Vertical** and **Circle size** until the lines cross at the center of the camera and the ring sits right around it.

Do this once per screen. On a foldable, do it once on the cover screen and once on the main screen. The position follows the screen when you rotate the phone, so you can line it up in any orientation. **Reset** goes back to the detected position.

## Settings

- **Language**: System default, English or Korean. You can also change it in the phone's settings under Apps → Dynamic Android → Language.
- **Camera position**
  - **Follow the camera**: the island grows out of the camera on whichever edge it is, in every orientation. The default.
  - **Top of the screen**: the island always opens from the top. When the camera is at the top it still grows out of it; when the phone is turned so the camera is on another edge, it opens from the top center.
  - **Adjust** sets the camera position and circle size for the screen you are on. The cover screen and the main screen each keep their own.
- **Animation**
  - **Style 1**: the island stretches and drops into a card in one motion.
  - **Style 2**: the island stretches into a pill, pauses, then drops into a card. The pause is adjustable from 0 to 300 ms.
  - **Test** shows a sample island right away, so you can try the style and camera position.
- **Verification codes**
  - **Show codes large**: when a notification carries a login or verification code, the island shows the code in large type instead of the message. On by default.
  - **Copy automatically**: the code is copied to the clipboard as soon as the island shows it. On by default.
  - Codes are looked for only in notifications with a code word such as 인증번호, OTP or verification code, so numbers in ordinary messages are left alone. Phone numbers, dates, times, amounts and masked card numbers are never taken as codes. If a code is missed, add a word from that message under **Extra code words**.
  - Codes are not shown or copied on the lock screen.
  - Since Android 15, the system hides the text of code notifications from apps like this one, so the island cannot find those codes until you let it read them. See [Setup step 4](#4-let-the-island-read-verification-codes).
- **Keyword filters**: pick an app and list keywords for it.
  - **Hide when it contains**: the app's notifications with any of the keywords stay out of the island.
  - **Show only when it contains**: only the app's notifications with one of the keywords appear in the island.
  - Keywords are looked up in the title, text and chat room name, ignoring case. Earlier messages of a conversation are not checked. An app hidden under **Notification apps** stays hidden whatever its keywords.
- **Notification apps**
  - **Show all apps**: every app appears in the island except the ones you check.
  - **Show no apps**: only the apps you check appear in the island.

## Rotation

With **Follow the camera**, the island always grows out of the camera, wherever rotating the phone puts it:

- **Camera at the top**: the island opens downwards, with the notification below the camera.
- **Camera on the left or right** (landscape, or a foldable's main screen held upright): the island stretches into the screen from the camera and opens up and down around it, with the notification beside the camera.
- **Camera at the bottom** (upside down): the island opens upwards, with the notification above the camera.

With **Top of the screen**, the island opens from the top in every orientation instead.

## What shows in the island

The island shows new notifications that would normally alert you, while the screen is on, including the lock screen. It skips:

- Ongoing notifications such as music, downloads, calls and alarms
- Group summaries
- Silent notifications and notifications blocked by Do Not Disturb
- Quiet updates to a notification that is already showing
- Notifications left out by a keyword filter

On the lock screen, the island shows only the app name and "New notification" unless the notification is marked as public. Notifications marked as secret are not shown there at all.

## Development

```sh
./gradlew testDebugUnitTest   # unit tests
./gradlew assembleDebug       # debug APK
./gradlew installDebug        # install on a phone connected with USB debugging on
```

You can also open the project in Android Studio and run it from there.

Android Studio's bundled JDK works for command-line builds:

```sh
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME="$HOME/Library/Android/sdk"
```

## Releasing

Pushing a tag such as `v0.1.0` runs the [release workflow](.github/workflows/release.yml). It runs the unit tests, builds a release APK shrunk with R8, signs it and attaches it to a GitHub release for that tag. The version name comes from the tag.

The signing key never goes into the repository. Set it up once:

1. Create a keystore on a machine you trust. `keytool` asks for a password; choose your own.

   ```sh
   keytool -genkeypair -v -keystore dynamic-android-release.jks -alias dynamic-android \
     -keyalg RSA -keysize 4096 -validity 36500
   ```

   Back up the keystore file and its password somewhere safe, such as a password manager. If you lose them, installed copies can no longer be updated and users have to uninstall first.

2. In the repository on GitHub, open **Settings → Secrets and variables → Actions** and add these repository secrets:

   | Secret | Value |
   | --- | --- |
   | `RELEASE_KEYSTORE_BASE64` | Output of `base64 -i dynamic-android-release.jks` |
   | `RELEASE_KEYSTORE_PASSWORD` | The keystore password |
   | `RELEASE_KEY_ALIAS` | `dynamic-android` |
   | `RELEASE_KEY_PASSWORD` | The key password. `keytool` uses the keystore password for it by default. |

3. Tag a commit and push the tag:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

The workflow stops with an error if any of the secrets is missing, so an unsigned APK is never published.

## License

[MIT](LICENSE)
