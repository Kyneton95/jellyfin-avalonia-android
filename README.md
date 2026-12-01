# Jellyfin Avalonia — Android builds

Unofficial, self-built Android APKs of [crobibero/jellyfin-client-avalonia](https://github.com/crobibero/jellyfin-client-avalonia), the experimental Jellyfin client written in C# with Avalonia. Not affiliated with Jellyfin or the upstream author.

One APK covers phones, tablets, Android TV and Fire TV (the manifest declares the leanback launcher and a TV banner), as long as the device is **arm64-v8a**.

## Install

1. On the Android device, open the [Releases](../../releases) page and download the `.apk`.
2. Allow "install unknown apps" for the browser or file manager when prompted.
3. Open the downloaded file and install.

Or over adb:

```sh
adb install -r jellyfin-avalonia-<version>-android-arm64.apk
```

**Requirements:** Android 7.0 (API 24) or newer, arm64-v8a CPU (Samsung S24+, most phones from ~2018 on, Fire TV Stick 4K / Cube). Intel/x86 emulators and 32-bit-only devices are not supported by these builds.

## What is in the build

| | |
|---|---|
| Upstream commit | `b05d0d82dd63b4d94eda08df4b2432424cabf4ae` (2026-11-25) |
| Source changes | none — built from upstream as-is |
| SDK | .NET 10.0.403, `net10.0-android`, JDK 21, Android SDK API 36 |
| minSdk / targetSdk | 24 / 36 |
| Player | libVLC 3.7.0-beta (natives bundled), MediaCodec capability detection |
| Version name | 0.1.0 |

Build command (from `src/`):

```sh
dotnet publish Jellyfin.Avalonia.Android -c Release -f net10.0-android \
  -r android-arm64 -p:RuntimeIdentifiers=android-arm64 \
  -p:JavaSdkDirectory=$HOME/jdk21 -p:AndroidSdkDirectory=$HOME/android-sdk \
  -p:Version=0.1.0
```

`-p:RuntimeIdentifiers=android-arm64` is required: the `VideoLAN.LibVLC.Android` package's targets key off the plural `$(RuntimeIdentifiers)`, so a plain `-r android-arm64` build silently omits the 41 MB `libvlc.so` and the app cannot play anything.

## Signing

APKs here are signed with a self-signed key (SHA-256 `3e77c5f8580aeaa815b5c1222277daef6d61aa30c6488a9b90ce6d80b1ac2901`), **not** a Play Store key and not an upstream key. Because Android requires a matching signature for updates, install future releases from this repo without uninstalling — a build signed with a different key will be rejected.

## License

Upstream is GPL-3.0; these builds are unmodified redistributions of it. Source: <https://github.com/crobibero/jellyfin-client-avalonia/tree/b05d0d82dd63b4d94eda08df4b2432424cabf4ae>.

## Caveats

- Upstream describes the client as experimental and pre-release; bugs are expected.
- Known missing features (upstream, not packaging): Live TV/DVR, SyncPlay, trickplay scrub previews, offline downloads, lyrics, outbound casting.
- Releases from this repo are built on demand, not on a schedule.
