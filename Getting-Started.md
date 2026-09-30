This page describes the primary **0.9.2 MatrixPortal S3 / HUB75 64x64** installation path. Use the released 0.9.2 source package or `v0.9.2` tag and avoid mixing it with old development overrides.

## Reference hardware

- Adafruit MatrixPortal ESP32-S3
- 64x64 HUB75 RGB panel
- 8 MB flash / 2 MB PSRAM class configuration used by the project
- stable power supply appropriate for the panel

## Qualified WLED baseline

```text
WLED version: 17.0.0-devV5
Commit: 06ae26db67107cb3f6a3d107a92340035991a063
Environment: adafruit_matrixportal_esp32s3_idotmatrix_64x64
```

Later WLED revisions may work, but project qualification applies to the exact commit above unless a newer baseline is explicitly documented.

## Repository layout

Place the repositories next to each other:

```text
~/repo/
├── wled_17_dev/
└── wled-usermod-idotmatrix/
```

The relative layout matters because the supplied PlatformIO profiles reference the Usermod repository and partition CSV files by relative path.

## Build MatrixPortal S3 / HUB75 64x64

From the WLED repository:

```bash
cp ../wled-usermod-idotmatrix/overrides/matrixportal-s3-hub75.ini platformio_override.ini
pio run -e adafruit_matrixportal_esp32s3_idotmatrix_64x64 -t clean
pio run -e adafruit_matrixportal_esp32s3_idotmatrix_64x64
```

The MatrixPortal profile intentionally retains the upstream WLED partition and OTA policy from the qualified WLED baseline.

## First WLED configuration

Configure the HUB75 matrix through normal WLED settings. WLED owns physical panel dimensions, output backend, pinout, 2D mapping, rotation/mirroring policy, Wi-Fi, NTP, timezone and network/API integrations. The Usermod owns only the iDotMatrix compatibility layer and logical content.

## Verify the Usermod

After boot, `/json/info` should report:

```text
release=0.9.3
build=0.9.3
```

Then verify BLE advertising, app connection, Device Info screen type, the `iDotMatrix` WLED effect, brightness/power, and at least one image/GIF and TEXT object.

## ESP32-C3 SuperMini / WS2812B 16x16

Qualified WLED C3 baseline:

```text
d55037f7510541eddc390c8f3d01afc5787aa44a
```

Conservative no-OTA profile:

```bash
cp ../wled-usermod-idotmatrix/overrides/esp32c3-16x16.ini platformio_override.ini
pio run -e esp32c3dev_idotmatrix_16x16 -t clean
pio run -e esp32c3dev_idotmatrix_16x16
```

AudioReactive no-OTA profile:

```bash
cp ../wled-usermod-idotmatrix/overrides/esp32c3-16x16-audio.ini platformio_override.ini
pio run -e esp32c3dev_idotmatrix_audio_16x16 -t clean
pio run -e esp32c3dev_idotmatrix_audio_16x16
```

Hardware-validated AudioReactive + OTA profile:

```bash
cp ../wled-usermod-idotmatrix/overrides/esp32c3-16x16-audio-ota.ini platformio_override.ini
pio run -e esp32c3dev_idotmatrix_audio_16x16_ota -t clean
pio run -e esp32c3dev_idotmatrix_audio_16x16_ota
```

The first installation of the dual-slot OTA partition table must be done over USB/serial. Subsequent updates can use WLED OTA with `firmware.bin` from the same profile.

The C3 environments deliberately inherit `env:esp32c3dev`. A hand-written environment containing only `board = esp32-c3-devkitm-1` is incomplete unless it also defines a PlatformIO `platform` or extends a valid WLED environment.

## Build-support directories

Release 0.9.2 keeps build-support files out of the repository root:

```text
overrides/   PlatformIO override templates
partitions/  custom partition tables
```

See [[Build Profiles]] for all supplied environments and partition policies.

## Optional sound support in 0.9.3

To enable iDotMatrix sounds, place the standalone Buzzer repository beside the iDotMatrix repository and add it to WLED `custom_usermods`:

```text
<workdir>/WLED/
<workdir>/wled-usermod-idotmatrix/
<workdir>/wled-usermod-buzzer/
```

```ini
custom_usermods =
  symlink://../wled-usermod-buzzer
  symlink://../wled-usermod-idotmatrix
```

If the Buzzer Usermod is omitted, iDotMatrix remains functional but the Buzzer Enable control is disabled and no sound is produced.
