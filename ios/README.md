# WristLink for iPhone

The iPhone half of WristLink. The watch app works without it (notifications, music controls, calls,
camera shutter all go through iOS's built-in Bluetooth services); this app adds what iOS doesn't
share with accessories on its own, such as Apple Health sync.

It is built on GitHub's Macs (see `.github/workflows/ios.yml`), so no Mac is needed. Each run leaves
an unsigned `WristLink.ipa` as a workflow artifact, built with the version `0.1.<run number>`.

## Install

The developer's own iPhone gets it through TestFlight, as an internal test only: the artifact is
signed and uploaded from their computer, so GitHub holds no signing key.

To run your own copy, sign the artifact with your own Apple ID using
[SideStore](https://sidestore.io), [AltStore](https://altstore.io) or
[Sideloadly](https://sideloadly.io). With a free Apple ID the app expires after 7 days and has to be
refreshed. Then open WristLink, allow Bluetooth and pick your watch from the list.

## How it talks to the watch

The iPhone is already connected to the watch for notifications. The app asks iOS for the devices it
is connected to and uses the watch's **WristLink Companion** GATT service
(`57a1e1c0-0001-4b8e-9a1f-6f4b10000000`) over that same connection, so the watch never has to
advertise and the app can run in the background (`bluetooth-central`).

## Building

The Xcode project is generated from `project.yml` with [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```sh
cd ios
xcodegen generate
open WristLink.xcodeproj
```
