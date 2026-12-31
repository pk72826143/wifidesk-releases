# WiFiDesk releases

Official signed Windows and Android release downloads and in-app update manifests. This is a release-only repository, not the application source.

## Download

| Platform | Current version | Release |
| --- | --- | --- |
| Windows | 16.0 | [Signed update ZIP](https://github.com/pk72826143/wifidesk-releases/releases/tag/windows-16.0) |
| Android | 10.9 | [Standard and LibVLC APKs](https://github.com/pk72826143/wifidesk-releases/releases/tag/android-10.9) |

For a fresh Windows installation, use the existing [signed 15.5 installer](https://github.com/pk72826143/wifidesk-releases/releases/tag/windows-15.5), then check for updates. Windows 16.0 is an update ZIP for existing installations.

## In-app updates

Windows: **Settings → Check for updates**. Android: **More → Check for updates**. The first migration build is available through the previous WiFiDesk release feed; future checks prefer GitHub. Existing LibVLC users should install the signed full APK once to retain that edition. Each platform checks the version, SHA-256 and signed package.

Stable manifests: [Windows](releases.json), [Windows installer](windows-setup.json), [Android](android-2026.json). The release-specific asset URLs are version-pinned; do not use the generic latest-release link for automatic platform updates.

Release archives and manifests do not include private signing credentials or private source code.
