# ZapWell iOS spike

> This repo is an early technical test. The finished app is **ZapWell**, an IPTV player for your own M3U and Xtream
> playlists on Android, Android TV, Fire TV, iPhone, iPad and Windows: **https://zapwell.app**
> ([Google Play](https://play.google.com/store/apps/details?id=net.webotion.zapwell) ·
> [App Store](https://apps.apple.com/app/id6835208860) ·
> [Microsoft Store](https://apps.microsoft.com/detail/9P8KP60LM98D)).

Technical test only: can a Kotlin + Compose Multiplatform screen with a native VLCKit player be built on a cloud Mac
and play IPTV-style streams (live MPEG-TS over http, HLS) on iPad and iPhone? No content, no playlists, no secrets.

- `shared/` Kotlin Compose screen (iOS targets), exported as `Shared.xcframework`.
- `iosApp/` Swift host app and the VLCKit player (`VlcPlayer.swift`).
- `project.yml` XcodeGen spec, `Podfile` for MobileVLCKit (LGPL 2.1).
- `.github/workflows/ios.yml` builds, runs on an iPad simulator (screenshots, video, status log) and makes an
  unsigned `.ipa` for sideloading.

Webotion Digital Solutions.
