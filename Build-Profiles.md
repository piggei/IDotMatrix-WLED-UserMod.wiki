Build profiles combine two independent choices:

1. the maximum logical iDotMatrix/media profile compiled into the Usermod;
2. the actual WLED hardware environment controlling MCU, flash, PSRAM and physical output.

Current development identification:

```text
release=0.9.3
build=0.9.3
```

0.9.2 remains the previous qualified baseline.

PlatformIO templates live under `overrides/`; custom partition tables live under `partitions/`.

## Optional WLED Buzzer Usermod 0.1.0 / rc.7

Sound support in 0.9.3 is an optional second out-of-tree Usermod. Add both repositories to `custom_usermods` when sound is required:

```ini
custom_usermods =
  symlink://../wled-usermod-buzzer
  symlink://../wled-usermod-idotmatrix
```

The supplied iDotMatrix profiles do not force this dependency. Dev.2 uses weak bridge symbols rather than including the external service header, so without the Buzzer Usermod the firmware still builds and the iDotMatrix Buzzer Enable control is disabled.


## Primary MatrixPortal profile

```text
Override: overrides/matrixportal-s3-hub75.ini
Environment: adafruit_matrixportal_esp32s3_idotmatrix_64x64
Logical profiles: 16x16, 32x32, 64x64
Physical output: WLED native HUB75
```

Qualified WLED baseline:

```text
WLED 17.0.0-devV5
06ae26db67107cb3f6a3d107a92340035991a063
```

The MatrixPortal profile inherits the official upstream MatrixPortal environment, pinout, native HUB75 backend, ESP-IDF 5.x stack, PSRAM setup, partition table and OTA policy. It preserves `${common.default_usermods}` from the pinned WLED revision and adds iDotMatrix.

`17.0.0-devV5` is the qualified upstream **WLED** version name; it is not an iDotMatrix development build identifier.

## ESP32-C3 profiles

All C3 profiles inherit `env:esp32c3dev` from the pinned WLED baseline:

```text
d55037f7510541eddc390c8f3d01afc5787aa44a
Arduino 3.3.8 / ESP-IDF 5.5.4
WLED shared-RMT
NimBLE-Arduino 2.5.1
```

### iDotMatrix-only / no OTA

```text
Override: overrides/esp32c3-16x16.ini
Environment: esp32c3dev_idotmatrix_16x16
Partition: partitions/WLED_ESP32_4MB_IDOT_NO_OTA.csv
```

### AudioReactive / no OTA

```text
Override: overrides/esp32c3-16x16-audio.ini
Environment: esp32c3dev_idotmatrix_audio_16x16
Partition: partitions/WLED_ESP32_4MB_IDOT_NO_OTA.csv
```

### AudioReactive + dual-slot OTA

```text
Override: overrides/esp32c3-16x16-audio-ota.ini
Environment: esp32c3dev_idotmatrix_audio_16x16_ota
Partition: partitions/WLED_ESP32_4MB_IDOT_OTA.csv
```

This profile is hardware-validated on ESP32-C3 SuperMini 4 MB + WS2812B ECO 16x16. The exact validated Usermod set is:

```ini
custom_usermods =
  audioreactive
  animartrix
  wled-usermod-idotmatrix = symlink://../wled-usermod-idotmatrix
```

The validated `firmware.bin` measured 1,551,008 bytes.

## Validated 4 MB OTA partition table

`partitions/WLED_ESP32_4MB_IDOT_OTA.csv`:

```text
nvs       0x009000  0x005000
otadata   0x00E000  0x002000
app0      0x010000  0x1A0000
app1      0x1B0000  0x1A0000
LittleFS  0x350000  0x0A0000
coredump  0x3F0000  0x010000
```

This provides two 1,703,936-byte application slots, 640 KiB nominal LittleFS and a 64 KiB coredump partition. The validated image leaves 152,928 bytes (about 149 KiB) free in each OTA slot.

Hardware validation completed three consecutive WLED OTA cycles with 12 Carousel assets, six Preset assets, a three-activity Schedule, BLE, shared-RMT output, GIF cache and AudioReactive active in the same build.

## Legacy no-OTA partition tables

| Flash | Partition table | Application slot | Filesystem |
|---:|---|---:|---:|
| 4 MB | `partitions/WLED_ESP32_4MB_IDOT_NO_OTA.csv` | `0x2F0000` | `0x0F0000` |
| 8 MB | `partitions/WLED_ESP32_8MB_IDOT_NO_OTA.csv` | `0x400000` | `0x3E0000` |
| 16 MB | `partitions/WLED_ESP32_16MB_IDOT_NO_OTA.csv` | `0x600000` | `0x9E0000` |
| 32 MB | `partitions/WLED_ESP32_32MB_IDOT_NO_OTA.csv` | `0x600000` | `0x19E0000` |

Their matching legacy overrides define `WLED_DISABLE_OTA`.

## Generic media profiles

The repository also supplies:

```text
overrides/16x16.ini
overrides/32x32.ini
overrides/64x64.ini
overrides/64x64-lite.ini
overrides/hub75-legacy.ini
```

Availability of an environment does not automatically mean that every board/display combination is physically qualified.

## Reproducibility rule

When reporting or qualifying hardware, always record Usermod release/build, WLED version and full SHA, exact PlatformIO environment, override file, board/flash/PSRAM details and the tests performed. See [[Hardware Compatibility Report]].
