Welcome to the documentation for **iDotMatrix WLED Usermod 0.9.2**, the current stable release.


```text
release=0.9.2
build=0.9.2
```

The project implements an iDotMatrix-compatible BLE layer on top of WLED. The official iDotMatrix mobile application can control supported WLED hardware while WLED remains responsible for physical LED output, 2D matrix mapping, networking, API integration, presets, playlists and native effects.

The primary 0.9 hardware target remains an **Adafruit MatrixPortal ESP32-S3 driving a 64x64 HUB75 RGB panel** through WLED's native HUB75 backend. Release 0.9.2 retains the hardware-validated ESP32-C3 4 MB AudioReactive + dual-slot OTA profile and adds the qualified active/passive buzzer and persistent Clock-presentation work.

## Start here

- [[Release 0.9.2]] — current stable release summary and qualification evidence.
- [[Release 0.9.1]] — previous stable release.
- [[Release 0.9.0]] — earlier stable release.
- [[Getting Started]] — install and build the 0.9.2 release.
- [[Supported Hardware]] — hardware catalog overview and support-state definitions.
- [[Controller Boards]] — controller-board specifications and project notes.
- [[LED Matrices]] — matrix/panel catalog independent of controller choice.
- [[Peripherals]] — buzzer, RTC, audio and interface hardware.
- [[Tested Combinations]] — complete board + matrix combinations actually exercised.
- [[Hardware Compatibility Report]] — tell us what hardware you tested, including failures.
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
- [[Development History]] — major milestones from 0.8.x through 0.9.2.

## Release identification

The project uses two version values:

- **release**: the public release line, for example `0.9.2`;
- **build**: the exact internal build identifier used while developing or qualifying a release.

For the final 0.9.2 release both values are exactly `0.9.2`.

## Scope

This Wiki documents the behavior implemented and verified by the WLED Usermod. The standalone ESP32 emulator remains useful for protocol archaeology and for comparing behavior with captured original-device traffic, but WLED-specific behavior is documented here.

## Security note

The original iDotMatrix BLE profile exposes writable GATT characteristics without mandatory pairing or application authentication. Compatibility mode preserves that behavior. A nearby BLE peer may therefore issue supported commands. CRC32 protects media integrity; it is **not** an authentication mechanism.
