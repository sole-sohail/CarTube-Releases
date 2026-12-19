<h1 align="center"><img src="docs/images/icon.png" width="44" align="center" alt=""> CarTube</h1>

<p align="center">
  A landscape YouTube player for Android head units, built on SmartTube.<br>
  Watch while parked, keep listening in the background, and control playback from the steering wheel.
</p>

<p align="center">
  <a href="https://github.com/sole-sohail/CarTube-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/sole-sohail/CarTube-Releases?label=Download%20APK&amp;color=d92326" alt="Download the latest APK"></a>
  <img src="https://img.shields.io/badge/Android-4.4%2B-27845b" alt="Android 4.4 and newer">
  <img src="https://img.shields.io/badge/ARM-32%20%7C%2064%20bit-424952" alt="32-bit and 64-bit ARM">
</p>

[![CarTube Home displayed on an illustrated dashboard against an alpine sunset](docs/images/dashboard.png)](docs/images/dashboard.png)

<p align="center">
  <strong><a href="https://github.com/sole-sohail/CarTube-Releases/releases/latest">Download the latest APK</a></strong>
  &nbsp; · &nbsp; <a href="#screenshots">Screenshots</a>
  &nbsp; · &nbsp; <a href="#controls">Controls</a>
  &nbsp; · &nbsp; <a href="LICENSE.txt">Terms of use</a>
</p>

## Screenshots

These ten screenshots were captured in CarTube on an Android phone. Select any image to see the original at 2340 × 1080. The banner above places the Home capture inside a dashboard illustration.

| Home | Search |
| :--- | :--- |
| [![Home with a featured drive and Continue Watching](docs/images/home.png)](docs/images/home.png) | [![Porsche 911 search suggestions and video results](docs/images/search.png)](docs/images/search.png) |
| **Full-screen player** | **Floating player and related videos** |
| [![Playback controls over a Porsche road trip in the Dolomites](docs/images/player.png)](docs/images/player.png) | [![Video playing in the lower left while browsing related videos](docs/images/mini-player.png)](docs/images/mini-player.png) |
| **Download quality** | **Downloads and local media** |
| [![MP4 quality choices from 360p to 1080p](docs/images/quality.png)](docs/images/quality.png) | [![Active, queued and saved videos on the Downloads tab](docs/images/downloads.png)](docs/images/downloads.png) |
| **Up next** | **About CarTube** |
| [![Up next queue beside the current video](docs/images/queue.png)](docs/images/queue.png) | [![About CarTube with Sohail Ahmad’s profile and website QR code](docs/images/about.png)](docs/images/about.png) |
| **Download progress** | **Parked-use agreement** |
| [![Two of three downloading in Library with background audio and overall progress](docs/images/progress.png)](docs/images/progress.png) | [![CarTube first-launch terms, with options to review, decline or accept](docs/images/parked.png)](docs/images/parked.png) |

## Head unit testing

An owner tested two development builds on a **GAEI AVNTG2A10 factory head unit running Android 4.4.2** while parked. Playback ran for five minutes on Auto and two minutes with 1080p selected manually. The right-side player and swipe gestures worked, though volume changes were large. [Read the hardware test report](docs/avntg2a10-playback.md) for measurements, limitations and remaining checks.

## Install

CarTube runs directly on Android head units and phones with **Android 4.4 (API 19) or newer** and a **32-bit or 64-bit ARM** processor. It requires the ability to install APKs on the device. Android Auto projection is unsupported.

1. Open [Releases](https://github.com/sole-sohail/CarTube-Releases/releases/latest) and download the file ending in `.apk` under **Assets**. One APK covers both ARM architectures.
2. Open the APK on the device. If Android asks, allow installation from the app you used to open it.
3. While safely parked, open CarTube and select **Read full terms** to review the terms of use and privacy notice before deciding. **I agree** opens the app. **Decline & exit** closes it.
4. Select a video from Home or Search. You can revisit the agreement under **About CarTube → Safety, terms & privacy**.

**Updating an existing installation**

Install a newer official APK over the previous release to keep your library. A locally signed development build uses a different key. Android blocks upgrades between those builds, and uninstalling erases CarTube downloads and settings.

> [!IMPORTANT]
> Use CarTube only while safely and legally parked. Stop using it before moving. CarTube cannot detect motion or gear. Acceptance is saved locally for the current terms on this installation. Every person using a shared device must agree before use.

## Controls

| To do this | Use this control |
| --- | --- |
| Start a video | Tap a video once on Home or in Search. Long-press for more actions. |
| Find a video | Type in Search to see suggestions and matching videos. |
| Browse while watching | Swipe down on the video. Drag the mini-player anywhere inside CarTube. It stays within the app. |
| Return to full screen | Tap the mini-player or swipe up on the video. |
| Listen in the background | Press Back or Home. Tap the now-playing bar to return to the player. |
| Change playback | Use captions, quality, speed or the queue in the player. Tap outside the speed menu to close it. |
| Play a video again | Enable Repeat to loop the current video. With Repeat off, the next queued or suggested video starts when available. |
| Adjust volume | Use the head unit, phone or steering-wheel volume controls. |

CarTube responds to Android play, pause, next, previous, stop, fast-forward and rewind events. Steering-wheel support depends on which events the head unit forwards. Automatic SponsorBlock skips are silent.

## Downloads and local playback

Tap the **download arrow** on an eligible video and choose from up to four available qualities through 1080p. CarTube saves an MP4 with H.264 video and AAC audio. Available resolutions depend on the video. Live and protected streams are excluded. Only save content you have permission to download.

On the dashboard, the top-left progress bar shows the current download and the combined percentage for the batch. Each video counts equally. CarTube saves one at a time to limit memory and network use. Tap the bar to open Downloads. The right side stays available for playback, the clock and the menu.

Open **Library → Downloads & local media** to play a download, open a local video or choose an audio file. Tap a transfer to cancel it. Long-press a saved download to delete it. Local playback depends on the codecs available on the device.

## Verify the APK

The [latest release](https://github.com/sole-sohail/CarTube-Releases/releases/latest) includes the signed APK and its SHA-256 checksum. The automatic GitHub archives contain only this page, screenshots and notices. Choose the APK for installation.

The signing certificate has the following SHA-256 fingerprint.

```text
d9240cd34ef50db1551500f73ff5bd0aacf99a3cfc32d855ea79426db77ceda5
```

## License

CarTube is free to install and use in its official, unmodified form. Please share the [release link](https://github.com/sole-sohail/CarTube-Releases/releases/latest). The [CarTube Free Use License](LICENSE.txt) restricts modification, repackaging, resale and redistribution of the proprietary parts. Third-party licenses continue to apply to their respective components.

## Author and credits

CarTube is developed by [Sohail Ahmad](https://sohailahmad.com) · [@sole-sohail](https://github.com/sole-sohail). Open **About** in the app to scan the website QR code.

CarTube uses [SmartTube](https://github.com/yuliskov/SmartTube) by [yuliskov](https://github.com/yuliskov) for browsing, accounts and playback. The car dashboard and touch controls are native Android views. See the [third-party notices](NOTICE.txt) and [component licenses](third-party).

The screenshots include frames and thumbnails from [Blender Open Movies](https://studio.blender.org/films/), including *Big Buck Bunny* and *Tears of Steel*, © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

CarTube is an independent project. It is unaffiliated with YouTube, Google or vehicle manufacturers. Video frames, artwork and trademarks belong to their respective owners.
