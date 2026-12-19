# CarTube playback on the AVNTG2A10 factory head unit

**Hardware test report · 19 December 2026 · Android 4.4.2**

The owner tested two CarTube development builds on one physical head unit while parked. **Playback, the right-side player and swipe gestures worked in this session.** The owner reported no playback problems. Two volume issues affected usability, and several vehicle functions still need testing.

Both builds displayed version 0.3.8 (12). Their [APK checksums](#tested-development-builds) differ from each other and from the [public v0.3.8 release](https://github.com/sole-sohail/CarTube-Releases/releases/tag/v0.3.8).

## Playback and quality

The owner tested these features on build `781df94d`.

| Check | Result | Evidence |
| --- | --- | --- |
| Auto playback | Pass | Playback ran for five minutes with stable app memory use. |
| Manual quality selection | Pass | The player bar showed 1080p after selection. Playback ran for two minutes on the 1280 × 720 display. |
| Smoothness and audio sync | Partial | The owner reported no stutter, buffering or sync issues. The tester did not assess each separately. |
| Automatic resolution | Partial | The menu showed “Auto (up to 480p)”. The tester could not confirm the active resolution. |

The device readings did not expose dropped-frame counts. The session did not establish whether CarTube switched to 360p under decoder load.

## Player and gestures

The owner performed the gestures on build `8d9800c1`, except for the single-tap observation on the earlier build.

| Check | Result | Evidence |
| --- | --- | --- |
| Minimized player | Pass | Screenshots showed related videos on the left and the video, playback controls and timeline on the right. |
| Vertical swipes | Pass | Swiping up expanded the video to full screen. Swiping down returned it to the right side. |
| Horizontal swipes | Pass | Android speaker music volume rose from 27 to 30 after two right swipes and fell from 30 to 20 after two left swipes. The maximum was 30. |
| Volume with controls hidden | Pass | The left swipes lowered the volume while the player controls were hidden. |
| Single tap | Partial | On build `781df94d`, a tap showed the controls. They disappeared later, but hiding them with a second tap remains unconfirmed. |
| Double tap | Partial | A double tap minimized the fullscreen video. The owner used a swipe to expand it again, leaving the reverse double tap untested. |

### Volume issues

- **Panel covers part of the video.** Android 4.4 displayed its volume panel at the top center of the fullscreen picture, even with CarTube controls hidden.
- **Large volume changes.** Two left swipes lowered the level by one third of its full range. Shorter steps would make fine adjustments easier.

The tester measured Android’s speaker music level with `dumpsys audio`. The session did not independently verify the factory amplifier’s master volume.

## Performance measurements

The owner operated the touchscreen. A remote tester collected device readings approximately every eight seconds using Android process and memory statistics, system load readings and screenshots. The two runs used different videos, so their CPU readings cannot isolate the effect of resolution.

| Measurement | Video 1 · Auto | Video 2 · manual 1080p |
| --- | ---: | ---: |
| Run duration | 5 min | 2 min |
| Samples | 26 | 11 |
| CarTube CPU, min / mean / max | 13 / 17.8 / 25% | 15 / 18.2 / 38% |
| Android media server CPU, mean / max | 4.0 / 15% | 7.9 / 11% |
| Whole unit busy, mean / max | 45 / 100% | 45.5 / 78% |
| CarTube memory (PSS) | 135–138 MB | ~139 MB |
| Free RAM, mean | ~818 MB | ~823 MB |
| One-minute load average, mean | 5.9 | 6.0 |

The unit reached 100% busy in one sample during the Auto run. The tester reported a baseline load average of about 5–6 before playback. Neither run showed sustained memory growth. The second video's selected track was AVC at 25 fps and 1.85 Mbps.

## Test hardware

| Component | Device reading |
| --- | --- |
| Manufacturer and model | GAEI_ECU_DEV / AVNTG2A10 |
| Android | 4.4.2 (API 19) |
| Processor | Freescale i.MX6, two visible cores, ARMv7 rev 10, armeabi-v7a |
| Total RAM | 1,861,520 kB reported by /proc/meminfo (about 1.78 GiB) |
| Display | 1280 × 720 at 160 dpi |

## Remaining checks

- **Playback** — time startup, measure dropped frames and verify automatic fallback to 360p.
- **Display** — check for dimming after five minutes each while browsing, playing and paused.
- **Calls** — verify that playback resumes at the same position and that previously paused video stays paused.
- **Vehicle integration** — test steering-wheel media keys, Bluetooth audio, background playback and returning from the launcher.
- **Reliability** — test offline playback, repeated navigation and longer sessions.

## Tested development builds

Both APKs used package `app.cartube`, version 0.3.8 (12), minimum API 19 and target API 34. The checksums identify which build produced each result.

| Test scope | APK SHA-256 |
| --- | --- |
| Playback, quality menu and single-tap observation | `781df94d205f0ace6955c64b8b365b2dde348649ace78d89120f9205bcfbd737` |
| Minimized layout, double tap and swipes | `8d9800c1bf471ce7a3cd219ec0e13ce5e1193e35846e2fcc35749d45d8110a18` |

Both builds share signing certificate SHA-256 `46220ea36e65c5762eb67b01dd7948d479fd5de4f3d6e3566257da0d33cfdfeb`.
