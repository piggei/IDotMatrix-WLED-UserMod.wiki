Welcome to the documentation for **iDotMatrix WLED Usermod 0.9.3**, the current stable release.

```text
release=0.9.3
build=0.9.3
```

0.9.3 promotes the hardware-tested external-buzzer integration from the stable 0.9.2 baseline. The major change is the removal of all internal buzzer hardware and timing code. Sound is now delegated to the optional standalone **WLED Buzzer Usermod** through the optional weak-link service bridge exported by WLED Buzzer Usermod release 0.1.0 / build final.

The iDotMatrix settings page now contains only **Buzzer → Enable** plus the orange note **Requires the WLED Buzzer Usermod.** If the external Usermod is not compiled into the same WLED firmware, the Enable control is disabled and the rest of iDotMatrix continues without sound.

The project still implements an iDotMatrix-compatible BLE layer on top of WLED. WLED remains responsible for physical LED output, 2D matrix mapping, networking, APIs, presets, playlists and native effects.

0.9.2 remains the previous stable baseline. The final 0.9.3 runtime is promoted directly from hardware-qualified 0.9.3-rc.1 without functional changes beyond the build identifier.

## Start here

- [[Release 0.9.3]] — current stable release: optional external Buzzer service, BLE connect/disconnect sounds, Countdown, Alarm and Program/Schedule routing.
- [[Release 0.9.2]] — previous stable release summary and qualification evidence.
- [[Release 0.9.1]] — previous stable maintenance release.
- [[Release 0.9.0]] — earlier stable release.
- [[Getting Started]] — install and build the current stable release.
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
- [[Development History]] — major milestones from 0.8.x through the current stable 0.9.3 line.

## Release identification

The project uses two version values:

- **release**: the public release line, currently `0.9.3`;
- **build**: the exact internal working identifier, currently `0.9.3`.

The previous stable release is `0.9.2`.

## Scope

This Wiki documents the behavior implemented and verified by the WLED Usermod. The standalone ESP32 emulator remains useful for protocol archaeology and for comparing behavior with captured original-device traffic, but WLED-specific behavior is documented here.

## Security note

The original iDotMatrix BLE profile exposes writable GATT characteristics without mandatory pairing or application authentication. Compatibility mode preserves that behavior. A nearby BLE peer may therefore issue supported commands. CRC32 protects media integrity; it is **not** an authentication mechanism.
