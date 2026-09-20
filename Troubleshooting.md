## The official app connects but content does not appear

Check that WLED exposes the `iDotMatrix` effect, logical ScreenType matches the intended profile, the physical WLED matrix is configured correctly, no autonomous player is reclaiming ownership, and `/json/info` reports the expected release/build.

## A live TEXT screen is replaced after a few seconds

0.9.1 suspends active Preset/Carousel playback when live TEXT arrives. Verify:

```text
release=0.9.1
build=0.9.1
```

If the problem persists, collect `/json/info` and serial logs.

## Font 64 is selectable but large text fails

0.9.1 supports the complete **16654-byte** 64-glyph / 32x64 TEXT object. Older builds with a 4096-byte transport limit can fail on long font-64 content.

## Large Graffiti images fail while small ones work

0.9.1 implements the original full-raster multipart path. A 64x64 raster is normally three complete FA02 packets carrying 4096 RGB bytes each. Verify that the device is actually running 0.9.1 and that the client is receiving intermediate `05 00 00 00 02` ACKs followed by final `05 00 00 00 01`.

Compact inline PNG is a separate single-logical-packet format and should not be confused with full-raster Graffiti.

## PlatformIO says `UndefinedEnvPlatformError` for the C3

A custom environment that defines only the board but neither `platform = ...` nor `extends = ...` is incomplete. Use a supplied C3 override, all of which inherit `env:esp32c3dev`.

Example:

```text
overrides/esp32c3-16x16.ini
env:esp32c3dev_idotmatrix_16x16
```

## C3 OTA profile

Use:

```text
overrides/esp32c3-16x16-audio-ota.ini
env:esp32c3dev_idotmatrix_audio_16x16_ota
```

The first installation of the new dual-slot partition table must be done over USB/serial. After that, the validated profile supports normal WLED OTA updates.

## OTA source/firmware version check unexpectedly fails

The update helper should extract the exact `IDOTMATRIX_BUILD` string from source and search for that exact substring in `firmware.bin`. Do not hard-code a regex such as `0.9.0-dev.*`.

With Bash `set -o pipefail`, avoid `strings ... | grep -q ...` because `grep -q` can exit early and cause `strings` to receive SIGPIPE. A safe check is:

```bash
if strings "$firmware" | grep -F -- "$expected" >/dev/null; then
  printf '%s\n' "$expected"
fi
```

## Stale Usermod path/link

If WLED was moved, remove stale `.pio/libdeps/<environment>` and `.pio/build/<environment>` directories so PlatformIO recreates the Usermod link with the current path.

## GIF allocation problems

Check logical dimensions, selected media profile, PSRAM availability, free heap diagnostics and whether the target uses direct decode or LittleFS frame cache.

## Reset removed iDotMatrix content but not PixelForge files

Expected behavior. iDotMatrix reset deletes only Usermod-owned media and leaves unrelated WLED/PixelForge files intact.
