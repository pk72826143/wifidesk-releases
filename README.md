# WiFiDesk releases

Official signed Windows and Android release downloads and in-app update manifests. The Windows [16.8 build source](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-16.8/WiFiDesk-Windows-16.8-Source.zip) includes recovered UI code and uses the signed 16.7 distribution as a binary dependency. The original native core source is unavailable.

## Download

| Platform | Current version | Release |
| --- | --- | --- |
| Windows | 16.8 | [Signed update ZIP](https://github.com/pk72826143/wifidesk-releases/releases/tag/windows-16.8) |
| Android | 10.9 | [Standard and LibVLC APKs](https://github.com/pk72826143/wifidesk-releases/releases/tag/android-10.9) |

For a fresh Windows installation, use the existing [signed 15.5 installer](https://github.com/pk72826143/wifidesk-releases/releases/tag/windows-15.5), then check for updates. Windows 16.8 is an update ZIP for existing installations.

## In-app updates

Windows: **Settings → Check for updates**. Android: **More → Check for updates**. The first migration build is available through the previous WiFiDesk release feed; future checks prefer GitHub. Existing LibVLC users should install the signed full APK once to retain that edition. Each platform checks the version, SHA-256 and signed package.

Stable manifests: [Windows](releases.json), [Windows installer](windows-setup.json), [Android](android-2026.json). The release-specific asset URLs are version-pinned; do not use the generic latest-release link for automatic platform updates.

The source asset is separate from the in-app update. Private signing credentials are excluded.
