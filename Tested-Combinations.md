This page records **complete hardware combinations that were actually exercised**. It is intentionally separate from the component catalog.

A controller or matrix can appear in [[Controller Boards]] or [[LED Matrices]] without implying that every pairing has been tested.

## Project-qualified combinations

| Controller | Matrix | Logical profile(s) | WLED baseline | Status | Notes |
|---|---|---|---|---|---|
| Adafruit MatrixPortal S3 | 64x64 RGB HUB75 | 64x64, 32x32, 16x16 | WLED 0.17.0-devV5 / `06ae26db67107cb3f6a3d107a92340035991a063` | **Qualified** | Primary 0.9.0 platform. Native 64x64 plus 2x/4x logical upscale paths validated. |
| ESP32-C3 SuperMini 4 MB | WS2812B ECO 16x16 flexible matrix | 16x16 | `d55037f7510541eddc390c8f3d01afc5787aa44a` | **Qualified (legacy)** | `platformio_override.ini.c3`, environment `esp32c3dev_idotmatrix_16x16`, shared-RMT/IDF5 path. |
| Classic ESP32 4 MB reference target | WS2812B ECO 16x16 flexible matrix | 16x16 | WLED 16.0.1 historical baseline | **Qualified (legacy)** | Original stable hardware line. |

## Pending / not yet physically qualified

| Controller | Matrix | Status | Notes |
|---|---|---|---|
| MatrixPortal S3 or other suitable HUB75 controller | physical 32x32 panel | **Pending** | 32x32 logical behavior has been simulated/exercised through the 64x64 scaler; dedicated panel qualification remains open. |

## Community-tested combinations

Community results should be added here only when the report contains enough information to identify the hardware and firmware baseline.

Recommended fields:

| Controller | Matrix | Peripheral(s) | WLED commit | iDotMatrix version | Result | Reporter / issue |
|---|---|---|---|---|---|---|
| _Example_ | _Example_ | _Example_ | _SHA_ | _version_ | Community reported | _link_ |

Use [[Hardware Compatibility Report]] to submit a new result.

## Promotion policy

A useful progression is:

**Community reported** -> **Validated** -> **Qualified**

A community report does not automatically become a project guarantee. Promotion requires reproducible information and, for qualification, broader functional and soak testing.
