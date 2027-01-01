# Preparing a public release of Later

The private preview has a disposable signature and a separate package identifier. Keep the preview out of a public release. These are local notes. No step in the build uploads files.

1. Confirm the name, licensing choice and permanent package identifier before distribution. Choose an application ID under a namespace you control. Set it in the Gradle build and update the version code and name for the release. The direct SDK script targets only the preview.
2. Review storage, permissions, backup compatibility and error handling. Use synthetic data to run the test checklist on the Android versions you plan to support, including a small phone and a large font setting. Test restoring an encrypted backup onto a second device.
3. Create a publisher-controlled release keystore using Android Studio. Keep an offline backup of the key and passwords separate from the repository. Use the signed APK workflow for the release variant. Future updates to this package need compatible signing credentials.
4. Verify the final artifact with Android Build Tools. Replace the example filename with the signed release filename.

```sh
apksigner verify --verbose --print-certs Later-VERSION.apk
aapt2 dump badging Later-VERSION.apk
sha256sum Later-VERSION.apk > SHA256SUMS
```

5. When the owner decides to publish, review the source tree for private data. Exclude output, development credentials, sample exports, keystores and local settings. Publish the reviewed source including LICENSE, build instructions and tests. Tag the exact source used for the build.
6. On GitHub, draft a release for the tag. Attach the signed APK and SHA256SUMS. Include a short bilingual summary, minimum supported Android version, signing certificate fingerprint, backup instructions and known issues. Confirm that the downloadable source matches the APK. Check the assets and descriptions before choosing to publish.

References

- [Android app signing](https://developer.android.com/studio/publish/app-signing)
- [Android signing verification](https://developer.android.com/tools/apksigner)
- [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
- [GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)
