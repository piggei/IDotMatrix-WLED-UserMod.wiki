The project uses host regression, sanitizer checks, build-profile validation and physical hardware qualification.

## Host regression suite

`./run_host_tests.sh` covers protocol framing/ACKs, BLE framing, FA02 assembly, Bulk/CRC, Graffiti multipart, renderer output, TEXT paging and 64-pixel payloads, audio mapping, alarms/programs, Preset/Carousel failure paths, GIF/media handling, WLED ownership, PlatformIO profile normalization, partition geometry and release-package consistency.

Critical components can also be run with AddressSanitizer/UndefinedBehaviorSanitizer through `./run_host_sanitizers.sh`; component-level runs are used when the execution environment imposes a global timeout.

## MatrixPortal / HUB75 qualification

Reference platform:

```text
Adafruit MatrixPortal ESP32-S3
64x64 HUB75 panel
WLED 17.0.0-devV5
06ae26db67107cb3f6a3d107a92340035991a063
```

Validated areas include native 64x64 rendering, logical 16x16/32x32 scaling, 64-pixel TEXT and full 16654-byte payloads, multi-row static TEXT, GIF/image playback, Clock/timers/scoreboard, live TEXT ownership, audio effects, Alarm and Program/Schedule, Preset and Carousel, WLED ownership transitions, LittleFS coexistence and reset behavior.

For native 64x64 Clock styles 0 and 3, final 0.9.1 validation keeps HH:MM unchanged while moving only the date `/` and month two physical LEDs right.

## Graffiti full-raster validation — 0.9.1

Evidence chain:

1. Bluetooth capture from the official 64x64 app;
2. standalone emulator B171 implementation;
3. host regression reproducing exact `4096 + 4096 + 4096` packet flow and ACKs;
4. physical MatrixPortal/HUB75 validation using several complex photographic images from the official app.

Result: **hardware-validated** on the qualified 64x64 target.

## ESP32-C3 4 MB OTA qualification — 0.9.1

```text
Controller : ESP32-C3 SuperMini, 4 MB
Display    : WS2812B ECO 16x16
WLED       : d55037f7510541eddc390c8f3d01afc5787aa44a
Framework  : Arduino 3.3.8 / ESP-IDF 5.5.4 shared-RMT
BLE        : NimBLE-Arduino 2.5.1
Profile    : overrides/esp32c3-16x16-audio-ota.ini
Environment: esp32c3dev_idotmatrix_audio_16x16_ota
```

Measured validated firmware:

```text
firmware.bin                 1,551,008 bytes
OTA slot                     1,703,936 bytes
headroom                       152,928 bytes (~149 KiB)
LittleFS nominal                    640 KiB
```

Hardware stress result:

- initial USB/serial install of the new partition table: PASS;
- three consecutive WLED OTA updates: PASS;
- 12 Carousel assets: PASS;
- six Preset assets / playback: PASS;
- three Schedule activities: PASS;
- BLE + shared-RMT + AudioReactive + GIF cache: PASS;
- return to native WLED effects: PASS;
- persistent Carousel/Schedule filesystem content across OTA: PASS;
- Preset playback before OTA and intentional Preset cleanup on OTA reboot: PASS.

Representative post-stress diagnostics: about 62,384 bytes free heap, 31,756-byte historical minimum and 49,152-byte largest free block. No progressive fragmentation, reboot or BLE/LED failure was observed in the reported test.

Result: **hardware-validated** for the stated board/display/WLED baseline.

## Filesystem failure paths

Preset and Carousel host tests inject rename/write/manifest failures and verify rollback behavior. Preset remains deliberately volatile and is cleared at reboot.

## Physical 32x32 status

A dedicated physical 32x32 panel remains pending. The logical 32x32 path has been exercised through the 64x64 hardware/scaler.

## Community qualification

See [[Hardware Compatibility Report]]. Record exact WLED commit, iDotMatrix release/build, environment, hardware and PASS/FAIL/NOT TESTED results. Project status should be promoted only from reproducible evidence.

## 0.9.2 buzzer / Clock qualification

Final hardware qualification is complete for the 0.9.2 release. The promoted `0.9.2-dev.8` baseline confirmed:

- active buzzer behavior remains unchanged;
- passive buzzer operation uses the non-blocking 2 kHz LEDC path;
- a low-level-trigger passive module produces the expected three-tone test, then returns to silent HIGH idle with no residual sound or heating;
- **Buzzer Type** immediately switches between the single relevant **Active buzzer active-high:** or **Passive buzzer trigger:** control;
- **Test buzzer** appears once and the saved-settings warning is shown on the following line;
- the final title/spacing presentation is correct;
- Clock presentation preferences persist and are restored before standalone Clock fallback;
- transient `showDate=0` protection remains intact;
- device reset clears persisted Clock presentation state.

Host regression, PlatformIO-profile checks, package-consistency checks and documentation/link validation are part of the final release gate. The final `0.9.2` build changes only release/build identification and documentation relative to the qualified dev.8 runtime baseline.
