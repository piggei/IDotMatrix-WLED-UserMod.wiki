This page describes the primary **0.9.0 MatrixPortal S3 / HUB75 64x64** installation path. Use the released 0.9.0 source package or `v0.9.0` tag and avoid mixing it with older development overrides.

## Reference hardware

- Adafruit MatrixPortal ESP32-S3
- 64x64 HUB75 RGB panel
- 8 MB flash / 2 MB PSRAM class configuration used by the project
- stable power supply appropriate for the panel

## Qualified WLED baseline

The 0.9 qualification baseline is:

```text
WLED version: 0.17.0-devV5
Commit: 06ae26db67107cb3f6a3d107a92340035991a063
Environment: adafruit_matrixportal_esp32s3_idotmatrix_64x64
```

Later WLED revisions may work, but the project qualification applies to the exact commit above unless a newer baseline is explicitly documented.

## Repository layout

Place the repositories next to each other:

```text
~/repo/
├── wled_17_dev/
└── wled-usermod-idotmatrix/
```

The relative layout matters because the supplied PlatformIO profile references the Usermod repository.

## Install the MatrixPortal override

From the WLED repository:

```bash
cp ../wled-usermod-idotmatrix/platformio_override.ini.matrixportal-s3-hub75 platformio_override.ini
```

Then clean and build:

```bash
pio run -e adafruit_matrixportal_esp32s3_idotmatrix_64x64 -t clean
pio run -e adafruit_matrixportal_esp32s3_idotmatrix_64x64
```

The MatrixPortal profile intentionally retains the upstream WLED partition and OTA policy from the qualified WLED baseline.

## First WLED configuration

Configure the HUB75 matrix through WLED using the normal WLED settings for the MatrixPortal/native HUB75 target. WLED owns:

- physical panel dimensions;
- physical output backend;
- panel pinout;
- 2D mapping;
- rotation/panel policy where supported by WLED;
- Wi-Fi, NTP, timezone and API integrations.

The Usermod owns only the iDotMatrix compatibility layer and its logical content.

## Verify the Usermod

After boot, verify that the runtime reports `release=0.9.0` and `build=0.9.0`, then verify:

1. the board advertises the expected iDotMatrix BLE name;
2. the official application connects;
3. Device Info reports the configured logical screen type;
4. WLED exposes the `iDotMatrix` effect;
5. power and brightness commands affect WLED correctly;
6. at least one image/GIF and one TEXT object can be displayed.

## Building the qualified ESP32-C3 16x16 target

The qualified legacy C3 path uses the **ESP32-C3 SuperMini 4 MB** with the native **WS2812B ECO 16x16** matrix. It is built from the supplied `platformio_override.ini.c3` file.

Check out the qualified WLED C3 baseline first:

```text
d55037f7510541eddc390c8f3d01afc5787aa44a
```

Then from the WLED repository:

```bash
cp ../wled-usermod-idotmatrix/platformio_override.ini.c3 platformio_override.ini
pio run -e esp32c3dev_idotmatrix_16x16 -t clean
pio run -e esp32c3dev_idotmatrix_16x16
```

The release environment deliberately inherits `env:esp32c3dev`. A hand-written environment that contains only `board = esp32-c3-devkitm-1` is incomplete unless it also supplies a `platform` or inherits a WLED environment.

If PlatformIO reports:

```text
UndefinedEnvPlatformError: Please specify platform for '<environment>' environment
```

check the local `platformio_override.ini` first. Old development overrides should be replaced with the supplied 0.9.0 release override.

## Legacy targets

Classic ESP32 and ESP32-C3 16x16 configurations are retained as legacy qualified paths. Their build profiles and different OTA/partition policies are documented in [[Build Profiles]].
