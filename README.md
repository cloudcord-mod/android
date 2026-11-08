<div align="center">

<img src="https://raw.githubusercontent.com/cloudcord-mod/release-hub/main/assets/cloudcord-logo.png" width="250" alt="CloudCord logo">

# CloudCord Android

**CloudCord Manager, the Discord patcher, and Android loader integration.**

[**Downloads**](https://getcloudcord.com/#download) · [**Release Hub**](https://github.com/cloudcord-mod/release-hub) · [**Builds**](https://github.com/cloudcord-mod/android/actions) · [**Status**](https://getcloudcord.com/status)

</div>

---

## Install

1. Download the [CloudCord Manager APK](https://getcloudcord.com/download/android).
2. Install and open Manager, then follow its prompts to patch and install Discord.
3. Open the patched app and look for **CloudCord** in Discord settings.

The Android download page lists the current public package and its release notes or scan information when available. If patching fails, include the Manager build, Discord version, Android version, and failing installer step in your [bug report](https://github.com/cloudcord-mod/release-hub/issues).

## What ships here

The [`android/`](android) directory contains the Manager app, Gradle project, patching code, and installer checks. The [build workflow](.github/workflows/build.yml) verifies a pinned shared runtime, builds the loader module, and runs Manager unit tests before uploading APK and test artifacts. Release Hub publishes the official downloads.

The shared Android and iOS JavaScript runtime lives in the [CloudCord iOS repository](https://github.com/cloudcord-mod/ios).

[Source and history before the repository split](https://github.com/cloudcord-mod/release-hub/commit/69bdb299aad1032b898a8d2904d9024b52721349).

## Credits and license

CloudCord is maintained by [Xohus](https://xohus.lol/). The Manager builds on work from Aliucord, Vendetta, and Raincord Manager. The Android workflow uses [KettuXposed](https://github.com/C0C0B01/KettuXposed). [Android OSL license](android/LICENSE) · [CloudCord license](https://github.com/cloudcord-mod/release-hub/blob/main/license)
