# WiFiDesk releases

## Download

| Platform | Current version | Direct download | Release notes |
| --- | --- | --- | --- |
| Windows | **17.3** | [Download installer (.exe)](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.3/WiFiDesk-Setup-17.3.exe) · [Update ZIP](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.3/WiFiDesk-Windows-17.3-Update.zip) | [Windows 17.3](https://github.com/pk72826143/wifidesk-releases/releases/tag/windows-17.3) |
| Android | **11.2** | [Download APK](https://github.com/pk72826143/wifidesk-releases/releases/download/android-11.2/WiFiDesk-Sync-11.2.apk) · [LibVLC APK](https://github.com/pk72826143/wifidesk-releases/releases/download/android-11.2/WiFiDesk-Sync-11.2-LibVLC.apk) | [Android 11.2](https://github.com/pk72826143/wifidesk-releases/releases/tag/android-11.2) |

For a fresh Windows installation or startup recovery, close WiFiDesk and run the EXE installer. The update ZIP is for existing installations.

On Android, choose the standard APK unless you use the LibVLC edition. To keep LibVLC, download the LibVLC APK.

## Source files

[Windows 17.3 build source](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.3/WiFiDesk-Windows-17.3-Source.zip) · [Windows installer source](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.3/WiFiDesk-Windows-17.3-Installer-Source.zip) · [Android 11.2 recovered source](https://github.com/pk72826143/wifidesk-releases/releases/download/android-11.2/WiFiDesk-Android-11.2-Recovered-Source.zip)

The Windows build uses recovered UI code. The original native core source is unavailable.

## In-app updates

Windows: **Settings → Check for updates**. Android: **More → Check for updates**. The first migration build is available through the previous WiFiDesk release feed; future checks prefer GitHub. Existing LibVLC users should install the signed full APK once to retain that edition. Each platform checks the version, SHA-256 and signed package.

Stable manifests: [Windows](releases.json), [Windows installer](windows-setup.json), [Android](android-2026.json). The release-specific asset URLs are version-pinned; do not use the generic latest-release link for automatic platform updates.

The source asset is separate from the in-app update. Private signing credentials are excluded.
