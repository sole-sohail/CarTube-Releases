# CarTube playback on the AVNTG2A10 factory head unit

**Interim report · 19 December 2026 · Android 4.4.2**

The owner tested a CarTube 0.3.8 development build in a parked vehicle. Playback ran for **five minutes on Auto** and **two minutes with 1080p selected manually**. The app process stayed stable in both runs. The owner has yet to report on stutter, buffering or audio sync.

These results apply to one physical head unit and the development APK identified below. The [public v0.3.8 release](https://github.com/sole-sohail/CarTube-Releases/releases/tag/v0.3.8) has a different APK checksum.

## What the tests established

| Check | Result | Evidence |
| --- | --- | --- |
| Playback on Auto | Pass | Playback ran for five minutes with stable app memory use. |
| Manual quality selection | Pass | The owner selected 1080p and the player bar displayed 1080p. Playback ran for two minutes. |
| Automatic resolution | Partial | The menu displayed “Auto (up to 480p)”. The actual resolution during playback was unavailable. |
| Automatic fallback to 360p | Not tested | Neither the dropped-frame count nor a quality change under decoder load was observed. |

The 1080p result confirms selection and playback duration. The panel itself is 1280 × 720. These measurements cannot establish how smoothly the device decoded the video or whether it displayed every frame.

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

The earlier 1 GB estimate was low. Total installed memory and free memory during playback are separate measurements.

## Remaining checks

The following checks are **not tested** in this report.

- **Playback** — startup time, visible stutter, buffering, audio sync and dropped frames.
- **Player** — right-side player and related videos, single-tap controls, double-tap resizing, vertical swipes and horizontal volume swipes with controls shown and hidden.
- **Display** — five minutes without dimming while browsing, playing and paused.
- **Calls** — pause and resume at the same position, plus a separate check that previously paused video stays paused.
- **Vehicle and app controls** — steering-wheel media keys, Bluetooth audio, background playback, return from the launcher, offline playback and repeated navigation.

No bug was confirmed during the two measured runs. The available device readings did not expose decoder frame counts, and the tester could not collect the full player logs. Overall compatibility remains under evaluation.

## Tested development APK

| Field | Value |
| --- | --- |
| Package | `app.cartube` |
| Version | 0.3.8 (version code 12) |
| Minimum / target Android API | 19 / 34 |
| APK SHA-256 | `781df94d205f0ace6955c64b8b365b2dde348649ace78d89120f9205bcfbd737` |
| Signing certificate SHA-256 | `46220ea36e65c5762eb67b01dd7948d479fd5de4f3d6e3566257da0d33cfdfeb` |
