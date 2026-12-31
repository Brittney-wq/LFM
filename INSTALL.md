# Install LFM on Android

LFM Public Beta 1.3.0 requires **Android 7.0 or later**.

1. Download [LFM-Public-1.3.0.apk](https://github.com/Brittney-wq/LFM/releases/download/v1.3.0/LFM-Public-1.3.0.apk) from the [v1.3.0 release](https://github.com/Brittney-wq/LFM/releases/tag/v1.3.0).
2. Open the APK on your Android device. If Android prompts you, allow installation from the app you used to open the APK, then tap **Install**.
3. Launch **LFM** and create your first routine. You can enable rest-timer notifications in **Settings → Timers**.

To install or update from a computer with Android SDK Platform-Tools and a connected Android device, run:

```sh
adb install -r LFM-Public-1.3.0.apk
```

Install future Public updates over the existing app to retain your local data. Uninstalling the app removes its local workouts and settings.

## Verify the APK

Compare the SHA-256 hash of the downloaded APK with [SHA256SUMS.txt](https://github.com/Brittney-wq/LFM/releases/download/v1.3.0/SHA256SUMS.txt) from the same release.

```powershell
Get-FileHash .\LFM-Public-1.3.0.apk -Algorithm SHA256
```

```sh
# Linux
sha256sum -c SHA256SUMS.txt
# macOS
shasum -a 256 -c SHA256SUMS.txt
```
