## The official app connects but content does not appear

Check that:

- WLED exposes the `iDotMatrix` effect;
- the configured logical ScreenType matches the intended app profile;
- the physical WLED matrix is configured correctly;
- another autonomous player is not reclaiming ownership unexpectedly;
- the firmware and source build identifiers match the intended package.

## A live TEXT screen is replaced after a few seconds

The 0.9.0 release suspends active Preset/Carousel playback when live TEXT arrives. If this still happens, verify that the firmware reports `release=0.9.0` and `build=0.9.0` and collect `/json/info` plus serial logs.

## Font 64 is selectable but large text fails

The 0.9 path supports a complete 16654-byte TEXT object. Older builds with a 4096-byte TEXT transport limit can fail when a 64-pixel message reaches roughly 16 glyphs. Upgrade to the 0.9.0 release.

## PlatformIO says `UndefinedEnvPlatformError` for the C3

An environment name can exist in `platformio_override.ini` and still be incomplete. A custom C3 environment that defines only the board but neither `platform = ...` nor `extends = ...` has no PlatformIO platform to inherit.

For the qualified 0.9.0 C3 path, use the supplied release override and environment:

```text
platformio_override.ini.c3
esp32c3dev_idotmatrix_16x16
```

The release profile inherits `env:esp32c3dev`, which provides the WLED ESP32-C3 platform/framework configuration and common flags. Replace stale development override files rather than patching old `dev`/`diag` profiles in place.

## PlatformIO installs new packages/tools

PlatformIO may update/install framework tools or dependencies when the WLED checkout or `platformio.ini` changes. This is separate from the iDotMatrix renderer itself.

## Stale Usermod path/link

If WLED was moved to a different directory, remove the stale `.pio/libdeps/<environment>` and `.pio/build/<environment>` directories so PlatformIO recreates the Usermod link with the current path.

## OTA source/firmware mismatch

The recommended update workflow extracts the `IDOTMATRIX_BUILD` value from the source and verifies that the same exact string exists in `firmware.bin` before OTA upload. The check should not be restricted to `-dev` builds; it should work with development, RC and final build identifiers.

## BLE instability on classic ESP32

The classic ESP32 profile deliberately avoids incompatible combinations of BLE with certain digital-RMT configurations. Use the supplied qualified profile rather than mixing arbitrary LED backends.

## GIF works poorly or allocation fails

Check:

- logical GIF dimensions;
- selected media profile;
- PSRAM availability;
- free heap/PSRAM diagnostics;
- whether the target is using direct decode or LittleFS frame cache.

## Reset removed iDotMatrix content but not my PixelForge files

This is expected. iDotMatrix reset deletes only Usermod-owned media and leaves unrelated WLED/PixelForge files intact.
