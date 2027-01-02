# WiFiDesk releases

Official signed Windows and Android release downloads and in-app update manifests. The Windows [17.0 build source](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.0/WiFiDesk-Windows-17.0-Source.zip) includes recovered UI code and uses pinned signed 16.8 and 16.9 distributions for the native core and legacy renderer. The original native core source is unavailable.

## Download

| Platform | Current version | Release |
| --- | --- | --- |
| Windows | 17.0 | [Signed update ZIP](https://github.com/pk72826143/wifidesk-releases/releases/tag/windows-17.0) |
| Android | 10.9 | [Standard and LibVLC APKs](https://github.com/pk72826143/wifidesk-releases/releases/tag/android-10.9) |

For a fresh installation or startup recovery, use the [signed Windows 17.0 installer](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.0/WiFiDesk-Setup-17.0.exe). Close existing WiFiDesk windows before running setup. The update ZIP is also available for existing installations. Matching [installer source](https://github.com/pk72826143/wifidesk-releases/releases/download/windows-17.0/WiFiDesk-Windows-17.0-Installer-Source.zip) is attached to the release.

## In-app updates

Windows: **Settings → Check for updates**. Android: **More → Check for updates**. The first migration build is available through the previous WiFiDesk release feed; future checks prefer GitHub. Existing LibVLC users should install the signed full APK once to retain that edition. Each platform checks the version, SHA-256 and signed package.

Stable manifests: [Windows](releases.json), [Windows installer](windows-setup.json), [Android](android-2026.json). The release-specific asset URLs are version-pinned; do not use the generic latest-release link for automatic platform updates.

The source asset is separate from the in-app update. Private signing credentials are excluded.
