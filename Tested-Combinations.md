This page records **complete hardware combinations that were actually exercised**. It is intentionally separate from the component catalog.

A controller or matrix can appear in [[Controller Boards]] or [[LED Matrices]] without implying that every pairing has been tested.

## Project-tested combinations

| Controller | Matrix | Logical profile(s) | WLED baseline | Status | Notes |
|---|---|---|---|---|---|
| Waveshare ESP32-S3-RGB-Matrix | 64x64 RGB HUB75 | iDotMatrix 0.9.4 functional gate + dev.8 PSRAM staging/telemetry PASS + dev.9 refactor PASS + dev.10 persistent source reuse PASS + dev.11 look-ahead PASS; dev.12 telemetry smoke PASS | Official WLED 16.0.1 hardware baseline; iDotMatrix target WLED 17.0.0-devV5 | **Qualified for the current 64x64 target** | HUB75 Half Scan, 64x64, one panel, 1x1; 32 MB flash / 16 MB PSRAM; native 64x64, BLE, TEXT/image/GIF/Carousel, persistence, Alarm/Program, MAR and local AudioReactive PASS; dev.8 soak PASS (266/266, 0 fallback), dev.9 refactor smoke PASS (22/22, 0 fallback), dev.10 reuse PASS (7 resident sources / 249267 bytes, 119 hits, 7 stages, 0 fallback/eviction, no final-window PSRAM drift); dev.11 look-ahead PASS (12/12 prefetch copies, 19 already-cached checks, 9/9 stages, zero fallback/fail, full cache release and largest-block recovery, no visible delay). |
| Adafruit MatrixPortal S3 | 64x64 RGB HUB75 | 64x64, 32x32, 16x16 | WLED 17.0.0-devV5 / `06ae26db67107cb3f6a3d107a92340035991a063` | **Qualified** | Primary 0.9.x platform. 0.9.1 also validates original-app Graffiti full-raster multipart with complex photographic images. Dev.13 measured the 2 MiB PSRAM baseline; dev.14 qualified 256 KiB transient staging / 1 MiB reserve (19/19 success, zero fallback); dev.15 qualified the 384 KiB persistent cache with all seven GIFs resident (249,267 bytes), 25 hits, seven normal stages, zero fallback and zero eviction; dev.16 qualified one-item / 250 ms look-ahead with the same memory limits; the mixed Carousel/Preset soak exercised eviction and invalidation with zero fallback/prefetch failure and valid PSRAM invariants. |
| ESP32-C3 SuperMini 4 MB | WS2812B ECO 16x16 flexible matrix | 16x16 | `d55037f7510541eddc390c8f3d01afc5787aa44a` | **Validated — AudioReactive + OTA** | `overrides/esp32c3-16x16-audio-ota.ini`; three OTA cycles, 12 Carousel assets, six Preset assets, three Schedule activities, BLE/shared-RMT/GIF cache/AudioReactive stress. |
| ESP32-C3 SuperMini 4 MB | WS2812B ECO 16x16 flexible matrix | 16x16 | `d55037f7510541eddc390c8f3d01afc5787aa44a` | **Qualified (legacy no-OTA)** | `overrides/esp32c3-16x16.ini`, environment `esp32c3dev_idotmatrix_16x16`, shared-RMT/IDF5 path. |
| Classic ESP32 4 MB reference target | WS2812B ECO 16x16 flexible matrix | 16x16; 32x32 -> 16x16; 64x64 -> 16x16 | WLED 17.0.0-devV5 historical baseline | **Qualified (legacy)** | Original stable hardware line; 32x32 and 64x64 logical profiles were hardware-validated through downscaling to the physical 16x16 matrix, with the 64x64 path using the low-memory `64x64-lite` profile. |

## Pending / not yet physically qualified

| Controller | Matrix | Status | Notes |
|---|---|---|---|
| MatrixPortal S3 or another suitable controller | physical 32x32 panel | **Pending** | 32x32 logical behavior has been exercised through the 64x64 scaler; dedicated panel qualification remains open. |

## Community-tested combinations

Community results should identify controller, matrix, peripherals, WLED commit, iDotMatrix version and result. Use [[Hardware Compatibility Report]] to submit a new result.
