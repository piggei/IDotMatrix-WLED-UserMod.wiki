## 0.8.x — stable 16x16 foundation

The 0.8 line established the stable BLE compatibility layer on classic ESP32 and ESP32-C3 16x16 targets, including media handling, automation, AudioReactive integration and the persistent Carousel model.

The ESP32-C3 qualification baseline remains useful as a legacy supported target.

## 0.9.0 — stable MatrixPortal / native HUB75 release

Release 0.9.0 moves the primary platform to ESP32-S3/PSRAM and WLED native HUB75 while retaining compatibility with the earlier logical profiles.

Major work includes:

- logical/physical resolution abstraction for 16/32/64;
- native 64x64 rendering and scaling;
- 64-pixel TEXT and large 16654-byte payload support;
- multi-row static TEXT pages;
- persistent mixed GIF/TEXT Carousel;
- volatile Preset/Default playlist with transactional activation;
- multipart Alarm and Program/Schedule media;
- original-device-inspired Clock, Countdown, Stopwatch and Scoreboard artwork;
- LEVEL/FFT audio-effect refinements;
- WLED ownership transitions;
- filesystem failure-path hardening;
- deterministic MatrixPortal qualification against a pinned WLED baseline;
- preservation of unrelated WLED/PixelForge filesystem assets during iDotMatrix operations/reset.

The final 0.9.0 documentation intentionally focuses on current behavior rather than individual development/RC build numbers.

Released as the stable 0.9.0 line after the final hardware and regression qualification cycle.
