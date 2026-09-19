The project uses multiple validation layers.

## Host regression suite

The host suite covers areas including:

- build profiles;
- protocol framing and ACK behavior;
- BLE framing;
- FA02 assembly;
- Bulk transfer and CRC32;
- renderer output;
- TEXT paging and 64-pixel payloads;
- audio source mapping;
- alarms and programs/schedules;
- Preset and Carousel routing/failure paths;
- GIF/media handling;
- WLED ownership transitions;
- package/documentation invariants.

The C++ host tests are compiled with strict warnings (`-Wall -Wextra -Werror -pedantic`).

## Sanitizers

Critical components are exercised with AddressSanitizer and UndefinedBehaviorSanitizer. Larger suites may also be run component-by-component when an execution environment imposes a global time limit.

## Filesystem failure tests

Preset and Carousel include fault-injection coverage for transaction/rollback paths so a failed rename/write/manifest operation cannot silently produce a mixed active state.

Preset recovery intentionally differs from persistent features: Preset is volatile and is cleared at reboot.

## 0.9.0 release qualification

Reference platform:

```text
Adafruit MatrixPortal ESP32-S3
64x64 HUB75 panel
WLED 0.17.0-devV5
commit 06ae26db67107cb3f6a3d107a92340035991a063
```

The 0.9.0 release qualification includes:

- native 64x64 rendering;
- 16x16 and 32x32 logical profiles through the universal scaler;
- 64-pixel TEXT and complete 16654-byte payload path;
- multi-row non-scrolling TEXT;
- GIF/image playback;
- Clock/timers/scoreboard;
- native 64x64 Clock combined date layouts for styles 0 and 3;
- resolution-specific Clock/timer separator alignment;
- live TEXT takeover from active Preset/Carousel playback;
- audio effects;
- Alarm and Program/Schedule;
- Preset and Carousel;
- WLED/iDotMatrix ownership transitions;
- LittleFS coexistence with independent WLED/PixelForge files;
- reset behavior preserving unrelated filesystem content.

## Physical 32x32 status

A dedicated physical 32x32 panel is not required for the 0.9.0 release qualification. The logical 32x32 path has been exercised through the 64x64 hardware/scaler and remains a candidate for community validation.

## Community qualification

Hardware reports are actively encouraged. See [[Supported Hardware]] and [[Hardware Compatibility Report]]. A board may move through these states:

```text
Experimental -> Simulated/Validated -> Qualified
```

Promotion is evidence-based and should include the exact WLED commit plus a reproducible test result.
