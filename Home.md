Welcome to the documentation for the **iDotMatrix WLED Usermod 0.9.4 stable release**.

```text
release=0.9.4
build=0.9.4
stable=0.9.4
status=stable release
```


Current Waveshare qualification status: native 64x64, BLE reconnect, TEXT, static image, GIF, Carousel, reboot/persistence, Alarm/Program, Matrix Auto Rotation and onboard-microphone AudioReactive are hardware-verified. Dev.8 completed the PSRAM telemetry/staging soak with **266/266 successful stages, zero fallback**; dev.9 passed the source-stage refactor smoke with **22/22 successful stages, zero fallback**; dev.10 qualified persistent source reuse with **7 resident GIFs / 249267 bytes, 119 hits, 7 misses, 7 stores, 0 fallback and 0 eviction**; dev.11 then qualified one-item look-ahead with **12/12 successful prefetch copies, 19 already-cached look-aheads, 9/9 normal stages, zero fallback/fail and full cache-memory recovery after invalidation**, with no visible delay reported. For local microphone input, disable **UDP Sound Sync receive mode**; otherwise AudioReactive reports UDP receive and suspends local processing. Dev.12 telemetry and both 16x16 -> 64x64 and 32x32 -> 64x64 automatic-scaling checks are now hardware-qualified.

0.9.4 is promoted from hardware-qualified rc.2 with no functional runtime changes. The rc.2 cycle closed two Automation/persistence defects reproduced by independent audit: Schedule quiet commits while a Program multipart was still active, and non-atomic Alarm media + NVS replacement. The already-qualified Waveshare and MatrixPortal PSRAM/media policies are unchanged.

Before adding iDotMatrix, the physical board was verified with the official WLED 16.0.1 `ESP32-S3_Waveshare_HUB75` firmware and one 64x64 HUB75 panel configured as **HUB75 (Half Scan), 64x64, one panel, 1x1**. The complete panel works correctly. `/json/info` reports 4096 LEDs, 32 MB flash, 16 MB PSRAM and AudioReactive.

The dedicated iDotMatrix build profile is:

```text
override    = overrides/waveshare-s3-hub75.ini
environment = waveshare
WLED        = 17.0.0-devV5
```

The board/panel/WLED baseline and dev.8-dev.12 Waveshare PSRAM/media gates are physically validated. Waveshare 16x16, 32x32 and 64x64 logical profiles are validated on the physical 64x64 panel through automatic output scaling. Dev.13 removed the obsolete low-memory Rescale control from native S3 profiles. Dev.14 qualified MatrixPortal transient staging; dev.15 qualified MatrixPortal persistent source reuse; dev.16 qualified the existing one-item / 250 ms look-ahead with all MatrixPortal memory limits unchanged. Waveshare behavior remains unchanged.

0.9.4 is the current production release; 0.9.3 is the previous stable release. The 0.9.3 line delegates optional sound to the standalone WLED Buzzer Usermod and contains no internal buzzer hardware/timing backend.

## Start here

- [[Release 0.9.4]] — current stable release.
- [[Release 0.9.4-rc.2]] — final regression-fix release candidate and promotion baseline.
- [[Release 0.9.4-rc.1]] — previous release candidate and audit baseline.
- [[Release 0.9.4-dev.16]]
- [[Release 0.9.4-dev.15]] — MatrixPortal persistent-source-cache qualification build.
- [[Release 0.9.4-dev.14]] — MatrixPortal transient-staging qualification build.
- [[Release 0.9.4-dev.13]] — native-S3 Rescale cleanup build.
- [[Release 0.9.4-dev.12]] — telemetry-consolidation build.
- [[Release 0.9.4-dev.11]] — qualified one-item Carousel GIF look-ahead build.
- [[Release 0.9.4-dev.10]] — qualified persistent GIF source-reuse build.
- [[Release 0.9.4-dev.9]] — qualified GIF source-stage refactor build.
- [[Release 0.9.4-dev.8]] — qualified PSRAM telemetry-correction build.
- [[Release 0.9.4-dev.7]] — first Waveshare whole-file GIF PSRAM staging build and first real-device staging evidence.
- [[Release 0.9.4-dev.6]] — measurement-only PSRAM/cache baseline.
- [[Release 0.9.4-dev.5]] — Waveshare qualification cleanup build.
- [[Release 0.9.3]] — previous stable release.
- [[Release 0.9.2]] — previous stable release summary and qualification evidence.
- [[Release 0.9.1]] — earlier stable maintenance release.
- [[Release 0.9.0]] — earlier stable release.
- [[Getting Started]] — build the Waveshare qualification profile or a stable qualified target.
- [[Supported Hardware]] — hardware catalog overview and support-state definitions.
- [[Controller Boards]] — controller-board specifications and project notes.
- [[LED Matrices]] — matrix/panel catalog independent of controller choice.
- [[Peripherals]] — buzzer, RTC, audio and interface hardware.
- [[Tested Combinations]] — complete board + matrix combinations actually exercised.
- [[Hardware Compatibility Report]] — report successful or unsuccessful hardware tests.
- [[Display and Resolution Model]] — logical 16/32/64 profiles and physical scaling.
- [[BLE Protocol Overview]] — transport, framing and multipart layering.
- [[Protocol Reference]] — implemented commands, Graffiti transport and media transactions.
- [[Text and Fonts]] — 16/32/64 text formats, paging and scrolling.
- [[Media Storage]] — Carousel, Preset, LittleFS and PixelForge coexistence.
- [[Audio Reactive]] — LEVEL/FFT modes and WLED AudioReactive integration.
- [[Architecture]] — software components and ownership model.
- [[Build Profiles]] — PlatformIO environments, partitions and WLED baselines.
- [[Testing and Qualification]] — validation methodology and current status.
- [[Troubleshooting]] — common build, BLE, media and display problems.
- [[Development History]] — major milestones through the current 0.9.4 development line.

## Release identification

The project uses two version values:

- **release**: the public release line, currently `0.9.4`;
- **build**: the exact internal working identifier, currently `0.9.4`.

The current stable release is `0.9.4`.

## Scope

This Wiki documents the behavior implemented and verified by the WLED Usermod. The standalone ESP32 emulator remains useful for protocol archaeology and for comparing behavior with captured original-device traffic, but WLED-specific behavior is documented here.

## Security note

The original iDotMatrix BLE profile exposes writable GATT characteristics without mandatory pairing or application authentication. Compatibility mode preserves that behavior. A nearby BLE peer may therefore issue supported commands. CRC32 protects media integrity; it is **not** an authentication mechanism.
