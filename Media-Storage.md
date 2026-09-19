The Usermod uses WLED's LittleFS for persistent or staged media while keeping file ownership scoped to iDotMatrix-managed namespaces.

## Carousel

Carousel / Device Assets is persistent:

- 12 slots (`0..11`);
- GIF and TEXT supported;
- survives BLE disconnect;
- can resume at boot when the `iDotMatrix` effect is selected as the WLED boot content;
- replacement uses transactional/rollback behavior;
- frame caches may be retained for unchanged GIF content on low-memory backends.

## Preset / Default

Preset is intentionally **volatile**:

- protocol slots `14..19`;
- up to 6 entries;
- pending uploads are staged;
- activation is atomic within the current session;
- temporary files and metadata are cleared at reboot/reset;
- no Preset recovery is attempted after reboot.

## Alarm and Program/Schedule

Alarm and Program media may use multipart assembly above normal FA02 reassembly. Committed automation state is kept separate from an in-progress replacement so failed transfers do not destroy the previous valid object.

## LittleFS coexistence with WLED / PixelForge

The filesystem is shared with WLED. As a result, media written by iDotMatrix can be visible to other WLED tools such as PixelForge.

The reverse direction is intentionally isolated: iDotMatrix manages only files belonging to its own namespaces and does not perform a blanket filesystem wipe.

Hardware validation confirmed the following behavior on the MatrixPortal 64x64 target:

1. two independent images were added through WLED/PixelForge;
2. a new iDotMatrix Carousel was uploaded;
3. iDotMatrix Presets were uploaded;
4. an iDotMatrix reset was executed;
5. both independently stored WLED/PixelForge images remained present.

This means useful coexistence is possible:

```text
PixelForge/WLED can see compatible iDotMatrix media files
while
iDotMatrix cleanup/reset preserves unrelated WLED files
```

The official iDotMatrix mobile app does **not** enumerate arbitrary media already stored on the matrix. Its media library is app-side, so WLED/PixelForge files will not automatically appear inside the iDotMatrix app.

## Reset ownership

The iDotMatrix reset command clears only Usermod-owned Carousel, alarm, program/schedule and transient iDotMatrix state. It preserves WLED configuration and unrelated filesystem content.
