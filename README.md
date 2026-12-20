# GSX Launcher releases

Release builds of GSX Launcher (`sa.gsx.launcher`), an Android home screen for a car head unit.
This repository holds only release assets, never source code.

Each release is tagged `v<versionName>-<versionCode>` and has two assets:

- `gsx-launcher-<versionCode>.apk`
- `gsx-launcher-<versionCode>.apk.sha256`

The launcher's built-in updater reads the latest release from here. It installs an APK only after the
checksum, package name, version and signing certificate all match.
