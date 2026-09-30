> **0.9.3 note:** iDotMatrix no longer contains a buzzer hardware or timing backend. Optional sound output is delegated to WLED Buzzer Usermod 0.1.0 final through a weak-link C service bridge. Clock presentation preferences remain persisted in NVS. No BLE packet format changes are involved.

The Usermod is designed as a compatibility layer, not as an alternative WLED display driver.

## High-level data flow

```text
iDotMatrix app / BLE
        ↓
BLEServer receive queue
        ↓
FA02 logical-packet assembler
        ↓
protocol parser
        ↓
feature-specific transaction
(Bulk / Graffiti / automation / Carousel / Preset)
        ↓
renderer / media state
        ↓
logical RGB canvas
        ↓
iDotMatrix WLED effect
        ↓
WLED 2D pixel model
        ↓
physical LED/HUB75 backend
```

## Main components

- `IDotMatrixBLEServer` — GATT services, advertising, bounded receive queue and dispatch.
- `IDotMatrixFA02Assembler` — ATT-fragment to logical-FA02 reassembly, maximum 8192 bytes.
- `IDotMatrixProtocol` — command decoding, ACK generation, Clock/timer state and Graffiti multipart transaction.
- `IDotMatrixBulkTransfer` — normal 16-byte Bulk transport and CRC32 state.
- `IDotMatrixRenderer` — logical canvas, effects, TEXT, Clock, timers and raw-image staging.
- `IDotMatrixMedia` / `IDotMatrixCompactGif` — image/GIF decoding paths.
- `IDotMatrixCarousel` — persistent Device Assets bank.
- `IDotMatrixPreset` — volatile staged/active Preset playlist.
- `IDotMatrixAutomation` — alarms and programs/schedules.
- `IDotMatrixAudioSource` — optional WLED AudioReactive bridge.
- `IDotMatrixWLEDAdapter` — WLED state/ownership integration.
- `usermod_idotmatrix.cpp` — Usermod lifecycle, configuration and diagnostics.

## External buzzer service boundary

The 0.9.3 line removes the internal buzzer engine and all electrical/timing ownership from iDotMatrix. `IDotMatrixAutomation` publishes only logical Alarm and Program/Schedule sound intent; the top-level Usermod also collects Countdown completion, BLE connection and BLE disconnection events.

iDotMatrix does not include `WLEDBuzzerService.h`. `IDotMatrixBuzzerBridge.h` weak-links the external `extern "C"` service ABI, so a firmware containing only iDotMatrix remains buildable even if the Buzzer repository exists beside WLED. When the bridge is present and ready, Alarm requests looping `triple_beep`, Program/Schedule requests `notification`, Countdown requests `triple_beep`, BLE connection requests `connect`, and BLE disconnection requests `disconnect`. When the bridge is absent, iDotMatrix continues normally with its Buzzer Enable control disabled.

The standalone Buzzer Usermod is the sole owner of GPIO allocation, Active/Passive hardware, polarity, LEDC, volume, sound definitions and playback scheduling.

## Two-level fragmentation

BLE fragmentation and application multipart are separate. The FA02 assembler first produces one complete logical packet. Feature-specific code can then combine multiple complete FA02 packets into one object.

The 0.9.1 Graffiti path is the clearest example:

```text
ATT writes -> 4105-byte FA02 packet -> 4096 RGB bytes
ATT writes -> 4105-byte FA02 packet -> 4096 RGB bytes
ATT writes -> 4105-byte FA02 packet -> 4096 RGB bytes
                                      ↓
                                12288-byte raster
```

The renderer receives those chunks through raw-image staging, so the protocol layer does not need a second 12288-byte full-raster buffer.

## Display ownership

WLED and the iDotMatrix compatibility layer share one physical display. Selecting native WLED content releases iDotMatrix display ownership. A later supported iDotMatrix content command reclaims the `iDotMatrix` effect.

Live content suspends autonomous Carousel/Preset playback when appropriate. Live TEXT from the app suspends both players; TEXT rendered internally by Preset/Carousel uses the same parser without self-suspending.

## Filesystem ownership

LittleFS is shared with WLED, but iDotMatrix cleanup is namespace-scoped. Carousel, Preset, automation and caches manage only their own files. Hardware validation confirmed that unrelated WLED/PixelForge images survive Carousel/Preset operations and iDotMatrix reset. See [[Media Storage]].

## Memory strategy

- FA02 has bounded permanent inline storage plus temporary expansion up to 8192 bytes.
- Large TEXT is dynamically allocated only during transfer/playback and prefers PSRAM on ESP32-S3.
- Graffiti full-raster chunks stream directly into raw-image staging.
- GIF backend selection depends on profile and memory; low-memory targets can use LittleFS frame caching.
- The C3 OTA layout reserves flash for two application slots; it does not materially change the runtime DRAM model.

## Logical vs physical resolution

The iDotMatrix logical profile is independent from the physical WLED matrix. Supported 16x16/32x32/64x64 combinations use nearest-neighbour upscale and box-average downscale as needed. WLED remains responsible for physical wiring, serpentine mapping, panel layout, rotation and mirroring.

## Configuration lifecycle

Structural changes such as enabling/disabling the Usermod are restart-required rather than attempting hot teardown/reinitialization of BLE and dependent state.

The optional consumer bridge intentionally exposes only the operations currently required by iDotMatrix: readiness, playing state, named-sound playback, stop and current sound ID. `playRepeat`, raw `beep` and raw `tone` are not required by the current event mapping because Alarm repeat uses the loop flag of named-sound playback.
