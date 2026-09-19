Build profiles combine two independent choices:

1. the maximum logical iDotMatrix/media profile compiled into the Usermod;
2. the actual WLED hardware environment controlling MCU, flash, PSRAM and physical output.

## Primary 0.9.0 profile

```text
Override: platformio_override.ini.matrixportal-s3-hub75
Environment: adafruit_matrixportal_esp32s3_idotmatrix_64x64
Logical profiles: 16x16, 32x32, 64x64
Physical output: WLED native HUB75
```

Qualified WLED baseline:

```text
WLED 0.17.0-devV5
06ae26db67107cb3f6a3d107a92340035991a063
```

The MatrixPortal profile deliberately inherits `${common.default_usermods}` from that pinned qualification baseline and then adds iDotMatrix. Therefore WLED commit pinning is part of build reproducibility.

`0.17.0-devV5` is the name of the qualified upstream WLED baseline. The released iDotMatrix Usermod itself is `release=0.9.0`, `build=0.9.0`.

## Legacy qualified profiles

### Classic ESP32 / 16x16

- WLED 16.0.1
- Arduino 2.0.17 / ESP-IDF 4.4.7 class baseline
- I2S LED output path
- NimBLE 1.4.3
- single-app/no-OTA partition policy in supplied overrides

### ESP32-C3 / WS2812B 16x16

```text
Override: platformio_override.ini.c3
Environment: esp32c3dev_idotmatrix_16x16
WLED commit: d55037f7510541eddc390c8f3d01afc5787aa44a
```

- qualified on the ESP32-C3 SuperMini 4 MB board;
- native 16x16 WS2812B ECO matrix;
- WLED IDF5/shared-RMT path;
- NimBLE 2.x;
- single-app/no-OTA partition policy;
- optional AudioReactive-specific profile available through `platformio_override.ini.c3-audio`.

The supplied release environment inherits WLED's C3 environment rather than defining a standalone PlatformIO board profile. This inheritance is required so the WLED platform, framework packages, shared-RMT configuration and common build flags remain consistent with the qualified base.

A local custom environment such as `esp32c3_ws2812_16` is **not** one of the supplied release environments. If you create one manually, it must either inherit a valid WLED environment (for example `extends = env:esp32c3dev`) or explicitly define a PlatformIO `platform`. Otherwise PlatformIO can recognize the environment name but fails at build time with `UndefinedEnvPlatformError`.

## Build commands

### MatrixPortal S3 / HUB75 64x64

```bash
cp ../wled-usermod-idotmatrix/platformio_override.ini.matrixportal-s3-hub75 platformio_override.ini
pio run -e adafruit_matrixportal_esp32s3_idotmatrix_64x64 -t clean
pio run -e adafruit_matrixportal_esp32s3_idotmatrix_64x64
```

### ESP32-C3 SuperMini / WS2812B 16x16

Use the supplied C3 override instead of recreating the environment manually:

```bash
cp ../wled-usermod-idotmatrix/platformio_override.ini.c3 platformio_override.ini
pio run -e esp32c3dev_idotmatrix_16x16 -t clean
pio run -e esp32c3dev_idotmatrix_16x16
```

For the optional local-microphone AudioReactive build:

```bash
cp ../wled-usermod-idotmatrix/platformio_override.ini.c3-audio platformio_override.ini
pio run -e esp32c3dev_idotmatrix_audio_16x16 -t clean
pio run -e esp32c3dev_idotmatrix_audio_16x16
```

Do not reuse old iDotMatrix development `platformio_override.ini` files containing obsolete build labels, diagnostic paths, or alternate repository paths. The overrides shipped in the 0.9.0 source package are the reference configuration.

## Generic media profiles

The repository also contains 16x16/32x32/64x64-capable overrides used for testing or additional hardware. Availability of a profile does not automatically mean the corresponding board/display combination is qualified.

## OTA policy

The policies intentionally differ:

- legacy classic/C3 release profiles use single-application/no-OTA layouts;
- the 0.9 MatrixPortal profile retains upstream WLED partitioning and OTA behavior from the pinned qualification commit.

## Reproducibility rule

When reporting or qualifying hardware, always record:

- Usermod release/build;
- WLED version and full commit SHA;
- exact PlatformIO environment;
- override file;
- board/flash/PSRAM details.

See [[Hardware Compatibility Report]].
