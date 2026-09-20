## Android
For now, pre-built installation binary is only available for Android. Download
the latest APK for your device from the [releases page](https://github.com/izxxr/khaata/releases)

> **Don't know which one to download?** Download the APK ending with `*-arm64-v8a.apk` as it is compatible with most
> modern Android devices.
>
> If the installation process shows incompatibility message, download the other APK ending with `*-arm64-v7a.apk`
>
> For running the app on Android emulators, download the APK ending with `*-x86_64.apk`

## Manual Build for iOS/Windows/Linux/MacOS
For manually building binary for your platform, proceed with the following steps:

1. Download and install Flutter - refer to [official guide](https://docs.flutter.dev/learn/pathway/quick-install) for this step.

2. Clone this repository via Git:

   ```
   $ git clone https://github.com/izxxr/khaata.git
   ```

3. In the cloned repository, run the flutter build command:

   ```
   $ flutter build <platform> --release
   ```

   Replace `<platform>` with your platform:

   - `apk` for Android
   - `ios` for iOS (requires MacOS with Xcode)
   - `macos` for MacOS (requires MacOS)
   - `linux` for Linux (requires Linux)
   - `windows` for Windows (requires Windows)

   The built binary will be located under the `build/` directory
   at the path shown in `build` command's final output.
