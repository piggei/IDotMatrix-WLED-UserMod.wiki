The project supports both the original phone/BLE Audio/Rhythm stream and optional local data from WLED AudioReactive.

## Two renderer families

### LEVEL

LEVEL effects use one overall amplitude value. They do **not** consume the 8-band FFT representation.

Notable behavior:

- LEVEL 1 dancer reacts only to fresh, non-silent audio samples and freezes when input is stale; head, arms, legs and checker details are recomposed dynamically;
- LEVEL 3 keeps its internal bands and uses a cyan perimeter pattern of one logical pixel on followed by two off, moving counter-clockwise at about one logical border pixel every 95 ms;
- LEVEL 5 face uses four eye states and four mouth states selected independently, with blue lips and level-dependent cadence.

### FFT

WLED AudioReactive exposes 16 GEQ bins. The legacy iDotMatrix renderer uses 8 logical bands, produced by averaging adjacent pairs:

```text
GEQ[0], GEQ[1]   -> band 0
GEQ[2], GEQ[3]   -> band 1
...
GEQ[14], GEQ[15] -> band 7
```

The result is mapped into the range expected by the legacy visualizer.

## `audioSource` modes

- **Phone / BLE (`0`)** — uses values from the incoming BLE frames.
- **WLED AudioReactive (`1`)** — keeps BLE frames as mode selectors but substitutes WLED AudioReactive amplitude/spectrum data; silence is used if local data is unavailable.
- **Auto (`2`)** — prefers WLED AudioReactive when available, otherwise falls back to BLE values.

This is a renderer input choice only. It adds no new BLE characteristic and changes no packet format.
