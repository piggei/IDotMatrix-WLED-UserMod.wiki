The Usermod is designed as a compatibility layer, not as an alternative WLED display driver.

## High-level data flow

```text
iDotMatrix app / BLE
        ↓
BLEServer + framing queue
        ↓
FA02 assembler / protocol parser
        ↓
Bulk / automation / media state
        ↓
Renderer / Carousel / Preset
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

- `IDotMatrixBLEServer` — GATT services, advertising, bounded receive queue.
- `IDotMatrixFA02Assembler` — logical FA02 packet reassembly.
- `IDotMatrixProtocol` — command decoding, ACK generation and routing.
- `IDotMatrixBulkTransfer` — normal Bulk transaction handling and CRC32.
- `IDotMatrixRenderer` — logical canvas, effects, text, clocks and timers.
- `IDotMatrixMedia` / `IDotMatrixCompactGif` — image/GIF decoding paths.
- `IDotMatrixCarousel` — persistent Device Assets bank.
- `IDotMatrixPreset` — volatile staged/active Preset playlist.
- `IDotMatrixAutomation` — alarms and programs/schedules.
- `IDotMatrixAudioSource` — optional bridge to WLED AudioReactive data.
- `IDotMatrixWLEDAdapter` — WLED state/ownership integration.
- `usermod_idotmatrix.cpp` — Usermod lifecycle/configuration/diagnostics.

## Display ownership

WLED and the iDotMatrix compatibility layer share one physical display.

Selecting native WLED content releases iDotMatrix display ownership. A later iDotMatrix display command reclaims the `iDotMatrix` effect. Internal automation/player state may continue to exist while hidden, depending on the feature contract.

Live content must suspend autonomous Carousel/Preset playback when appropriate so a dwell timer cannot later overwrite the newly selected live screen. In particular, live TEXT from the app suspends both players, while TEXT rendered internally by a Preset or Carousel does not self-suspend.

## Filesystem ownership

LittleFS is shared with WLED, but iDotMatrix cleanup is namespace-scoped. See [[Media Storage]].

## Memory strategy

The project avoids permanent large buffers where possible:

- normal FA02 reassembly has bounded inline storage with temporary expansion;
- large 64-pixel TEXT is dynamically allocated only during transfer/playback and prefers PSRAM;
- GIF backend selection depends on profile and available memory;
- low-memory targets may use LittleFS frame caching instead of retaining full decoded animation state in RAM.

## Configuration lifecycle

Structural changes such as enabling/disabling the Usermod are treated as **restart-required** rather than attempting a complex hot teardown/reinitialization of BLE and all dependent state.
