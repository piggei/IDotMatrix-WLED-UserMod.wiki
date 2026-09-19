This page catalogs display hardware independently from controller boards. A matrix appearing here does **not** imply compatibility with every controller.

For complete hardware combinations actually exercised, see [[Tested Combinations]].

---

## 64x64 RGB HUB75 panel - SMD2121 black lamps

![64x64 HUB75 SMD2121 panel, front and rear](images/hub75-64x64-smd2121.jpg)

> **Project status:** Qualified display / primary 0.9.0 matrix

This is the physical HUB75 panel used for the main 0.9 development and qualification work.

### Panel characteristics

| Item | Value |
|---|---|
| Resolution | 64x64 pixels |
| LED package | SMD2121 black lamps |
| Interface | HUB75 RGB |
| Pixel pitch | 3 mm |
| Physical size | 192 x 192 mm |
| Scan mode | 1/32 scan, constant-current drive |
| Nominal brightness | >= 600 cd/m2 |
| Viewing angle | approximately 140 degrees horizontal / 140 degrees vertical |
| Mask | No mask |
| WLED output backend | Native HUB75 backend |
| Primary tested controller | Adafruit MatrixPortal S3 |

### iDotMatrix resolution mapping

The 64x64 panel is also used to exercise lower logical iDotMatrix profiles through the normal scaling layer.

| Logical canvas | Physical output | Mapping |
|---:|---:|---|
| 16x16 | 64x64 | 4x nearest-neighbour upscale |
| 32x32 | 64x64 | 2x nearest-neighbour upscale |
| 64x64 | 64x64 | Native 1:1 |

This distinction is important: a logical 32x32 profile tested on the 64x64 panel validates the renderer/scaler path, but it is not the same as qualifying a physical 32x32 HUB75 panel.

### Power note

HUB75 panels can draw substantial current depending on brightness and displayed content. Use a properly sized 5 V supply and wiring appropriate for the panel. For larger or chained displays, do not rely on USB-C power alone.

---

## 32x32 RGB matrix

> **Project status:** Software path simulated; exact physical panel not yet qualified

The 32x32 logical rendering path is implemented and has been visually exercised through the 64x64 scaler. A dedicated physical 32x32 panel has not yet received the same qualification level as the 64x64 panel.

When one is tested, document the exact panel rather than assuming that all 32x32 HUB75 panels share the same scan mode and electrical requirements.

Record at least:

- photograph and vendor/product code;
- LED package;
- physical resolution;
- pitch and dimensions;
- scan mode;
- voltage/current requirements;
- HUB75 pin/address configuration;
- tested controller;
- WLED environment;
- results for TEXT, GIF, Clock, Alarm, Program, Preset and Carousel.

---

## 16x16 WS2812B ECO flexible RGB matrix

![WS2812B ECO 16x16 flexible RGB matrix](images/ws2812b-16x16-eco.png)

> **Project role:** Legacy 16x16 physical matrix used with the classic ESP32 and ESP32-C3 iDotMatrix profiles.

This is a flexible **WS2812B ECO 16x16 RGB matrix** with 256 individually addressable pixels. The panel is a native 16x16 display, so the iDotMatrix 16x16 logical canvas maps directly to the physical pixels without scaling.

### Main characteristics

| Item | Value |
|---|---|
| Physical resolution | **16x16 pixels** |
| Pixel count | 256 |
| LED / protocol | WS2812B ECO, individually addressable RGB |
| LED package | SMD5050 |
| LED chip | Epistar, according to the product listing |
| Physical panel size | **16 x 16 cm** |
| Supply voltage | **5 V DC** |
| Rated power | Up to 0.3 W per pixel according to the product listing |
| Waterproofing | None; indoor use |
| Wiring | VCC red, GND black, DATA blue |
| Controller | External controller required |
| Power supply | External regulated 5 V supply required |
| Construction | Flexible panel |

The same product family is also sold as an **8x32** panel with 256 pixels and an 8 x 32 cm physical size. That is a different physical geometry and should not be confused with the 16x16 matrix used by this project.

### Electrical notes

The panel does not include a controller or power supply. It requires:

- a regulated 5 V DC supply;
- a compatible digital controller;
- common ground between controller and panel;
- appropriate power wiring for the expected LED load.

The product listing quotes 0.3 W per pixel. At full simultaneous output this represents a substantial theoretical load, so the matrix should not be powered from a development-board regulator.

### iDotMatrix notes

For the native 16x16 panel:

```text
iDotMatrix logical canvas : 16x16
physical matrix           : 16x16
scale                     : 1:1
pixel backend             : WS2812B / WLED
```

This is fundamentally different from the HUB75 64x64 target: the 16x16 panel is a serial individually addressable WS2812B matrix, while the 64x64 panel uses the parallel HUB75 interface.

See [[Tested Combinations]] for the controller boards and WLED profiles actually exercised with this panel.
## Adding a new matrix

Please report both successful and unsuccessful tests. HUB75 panels with the same nominal resolution can differ in scan mode, address-line wiring, driver ICs and power requirements.

A useful matrix entry includes:

1. front and rear photographs;
2. vendor/product code if known;
3. LED package/type;
4. physical resolution;
5. interface;
6. pixel pitch and dimensions;
7. scan mode;
8. voltage/current requirements;
9. WLED output backend;
10. controller board used;
11. logical iDotMatrix profiles tested;
12. visual, mapping, refresh or color issues.

Use [[Hardware Compatibility Report]] to submit a new result.
