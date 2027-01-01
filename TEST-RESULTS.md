# Later 0.2.0 preview checks

## Local build

- Compiled with JDK 21 targeting Java 17, Android SDK 35 and Build Tools 35.0.0 through the direct SDK script. The app uses Android's legacy activity-result and back-button callbacks, which produce deprecation notices.
- Checked APK zip alignment and contents. Android's apksigner verified APK signature schemes v2 and v3. This is a preview certificate.
- The packaged manifest reports the Later launcher, widget receiver, reminder job and private file provider. The only requested permissions are POST_NOTIFICATIONS and RECEIVE_BOOT_COMPLETED. The installed application does not request INTERNET.
- Preview APK SHA-256 `b7bcc8aa26fe090d2cf12d7b248d1d313353c40cd99f755081fde3fbcb7fd302`.
- Preview signing certificate SHA-256 `1f66956e43baa2ae8e46dc2aa14b5a388f8fc33a422b2e4613072816ac8eec11`.

## Automated checks with synthetic samples

- Java tests passed for authenticated encryption, fresh salts and nonces, Unicode content, wrong passwords and altered ciphertext. The portable backup test encrypted and restored a sample, checked two outputs differed and rejected a damaged file and incorrect passphrase.
- The bundled journal JavaScript passed tests for empty start, creation, editing, draft recovery, accents, deduplicating tags, searching by words, tags, weekdays and dates, date range selection, language changes, invalid import handling and merging a repeat import.
- A four-page US Letter PDF was generated and parsed successfully.
- Playwright exercised the actual bundled interface with a simulated Android bridge in Chromium at 320, 360, 390 and 430 CSS pixels. Tests covered forms in both languages, saving and resuming a draft, search filters, export and widget actions, reminder selection, canceling deletion and deleting a sample. No horizontal page overflow was detected on the checked screens. Browser tests check bridge calls only.

## Android checks

A software-only Android 15 emulator received the files, but its storage service was unavailable at installation. The Android system process then stopped during operating system startup. The app was not launched. A separate command-line check of Android Keystore could not run because the shell runtime lacked the app Keystore provider. These results leave Android installation, Keystore, real widget placement, notification delivery, and system file-picker and sharing behavior unverified. A separate instrumentation runner is included for a working disposable emulator.

The host password-mode test passed with the app's real vault and encryption classes and small filesystem stand-ins for Android Context and AtomicFile. It checked unlocking, verifying the current password, changing the password, reopening, preserving a saved entry and draft, rejecting the old password and deleting a draft. It did not exercise the device key.

## Repeat local tests

The application has no third-party runtime dependencies. These are developer tools used only by the tests.

- With Node.js 20 or later, run `node tests/test-journal.cjs`. Install `@napi-rs/canvas` in a separate development environment for the optional multipage PDF check.
- With Playwright and Chromium installed, run `node tests/mobile.cjs`. An optional CHROME_PATH environment variable points to an installed Chromium executable.
- To run the two host Java tests from the project root, set ANDROID_HOME and point JSON_JAR to a standalone org.json jar (tested with 20250107). On Linux or macOS use the commands below.

```sh
mkdir -p output/tests
CP="$JSON_JAR:$ANDROID_HOME/platforms/android-35/android.jar"
javac -encoding UTF-8 -cp "$CP" -d output/tests \
  app/src/main/java/org/later/journal/Crypto.java \
  app/src/main/java/org/later/journal/Vault.java \
  tests/TestCrypto.java tests/TestBackup.java
java -cp "output/tests:$CP" TestCrypto
java -cp "output/tests:$CP" org.later.journal.TestBackup
mkdir -p output/host
javac -encoding UTF-8 -cp "output/tests:$CP" -d output/host tests/host/*.java
java -cp "output/host:output/tests:$CP" org.later.journal.TestPasswords
```

- The Android integration runner requires an empty, disposable preview installation on a test emulator. It writes synthetic entries and changes reminder settings. Use the direct SDK build and compile the test runner with the same local key. The runner checks for an existing vault before proceeding. Keep this test APK out of any public release.

```sh
bash scripts/build-sdk.sh
bash scripts/build-device-tests.sh
adb -e install output/Later-0.2.0-test.apk
adb -e install -t output/DeviceTests.apk
adb -e shell am instrument -w -r org.later.journal.preview.test/org.later.journal.DeviceRunner
```

## Hands-on checks before relying on Later

- [ ] On physical phones, test the keyboard, screen rotation, small screens, large fonts, English and Spanish, and recent-apps privacy.
- [ ] Add the widget from the launcher. Verify placement, resizing, translated text, opening an entry and unlocking a protected journal.
- [ ] Check the password prompt after leaving the app, rejected credentials and changing or removing the password.
- [ ] Exercise permission allow and deny, reboot, quiet notification delivery, tapping the notification, saving a full backup and turning reminders off.
- [ ] Restore a small encrypted backup on a separate phone. Verify the content, accents, dates and tags. Test cancellation and readable exports with a trusted file manager.
- [ ] Exercise a large journal, low storage, interrupted saves, power loss and installation of an update using the same signing key.
- [ ] Independently review storage, platform privacy settings, encryption and file sharing before recommending the app for sensitive records.
