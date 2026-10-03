This page catalogs controller boards independently from the LED matrix connected to them.

A board appearing here means that its hardware characteristics are documented. Compatibility with a particular panel is recorded separately in [[Tested Combinations]].

---

## Waveshare ESP32-S3-RGB-Matrix

![Waveshare ESP32-S3-RGB-Matrix](images/waveshare-esp32-s3-rgb-matrix.webp)


> **Project status:** 0.9.4 optimization/qualification target; native 64x64, 16x16/32x32 automatic scaling, PSRAM staging/cache/prefetch and combined-load paths qualified

The **Waveshare ESP32-S3-RGB-Matrix** is a dedicated HUB75 controller built around the ESP32-S3-N32R16. It combines a large-memory S3 module with direct HUB75 output and additional onboard peripherals.

### Main characteristics

| Item | Value |
|---|---|
| MCU | ESP32-S3-N32R16 |
| Flash | 32 MB |
| PSRAM | 16 MB |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth LE |
| Matrix interface | Direct HUB75 |
| Audio | ES8311 codec and onboard microphone interfaces |
| Storage | Micro SD interface |
| Other onboard peripherals | RTC / IMU and expansion interfaces documented by Waveshare |
| Current iDotMatrix WLED baseline | WLED 17.0.0-devV5 |
| Upstream environment | `waveshare_esp32s3_32MB_hub75` |
| iDotMatrix environment | `waveshare` |

### Physical baseline verified by the project

The board was tested with the official WLED 16.0.1 Waveshare firmware and one 64x64 HUB75 panel:

```text
LED output = HUB75 (Half Scan)
panel      = 64 x 64
count      = 1
layout     = 1 x 1
LEDs       = 4096
```

The full panel renders correctly. The initial four-row symptom was caused by an accidental 16x16 setting in WLED's 2D Matrix configuration, not by the HUB75 pinout, scan mode or panel driver.

### Why it is important for iDotMatrix

- 16 MB of PSRAM gives substantially more headroom than the MatrixPortal 0.9.x reference platform.
- 32 MB flash leaves room for large firmware/filesystem configurations.
- WLED includes a dedicated Waveshare HUB75 environment; the current iDotMatrix development target is WLED 17.0.0-devV5.
- AudioReactive is present in the upstream Waveshare build and can be tested without creating a separate board profile.
- The board is the planned platform for later 128x64 and 128x128/multi-panel experiments when matching hardware is available; the 64x64 iDotMatrix gate is already qualified.

### Qualification state

The **board + WLED + 64x64 panel** baseline is validated. The iDotMatrix 0.9.4 line has passed BLE, native media, persistence, Matrix Auto Rotation and AudioReactive coexistence. Dev.8 completed the PSRAM staging/telemetry soak (266/266, zero fallback), dev.9 passed the source-stage refactor smoke (22/22, zero fallback), dev.10/dev.11 qualified persistent Carousel-source reuse and one-item look-ahead, dev.12 closed the peak-telemetry semantic, and logical 16x16/32x32 -> physical 64x64 scaling is hardware-qualified with the obsolete Rescale control disabled.

---

## Adafruit MatrixPortal S3

![Adafruit MatrixPortal S3](images/adafruit-matrixportal-s3.jpg)


> **Project status:** Qualified controller / 0.9.x reference platform

The **Adafruit MatrixPortal S3** is a plug-and-play ESP32-S3 controller designed specifically for HUB75 RGB LED matrices. It connects directly to compatible HUB75 panels and includes the matrix interface and level-shifting hardware on the board. The board provides 8 MB flash and 2 MiB PSRAM. Dev.14 qualified conservative transient GIF source staging on this target (256 KiB maximum, 1 MiB reserve). Dev.15 qualified a 384 KiB persistent durable-Carousel source cache with 256 KiB per-entry / 8-entry limits; dev.16 qualified the existing one-item / 250 ms look-ahead with those limits unchanged.

### Main characteristics

| Item | Value |
|---|---|
| MCU | Espressif ESP32-S3 |
| CPU | Dual-core ESP32-S3 |
| Flash | 8 MB |
| PSRAM | 2 MB |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth LE |
| USB | Native USB Type-C |
| Matrix interface | Direct HUB75 connection, plus 2x8 IDC connector |
| Matrix sizes advertised by the board vendor | HUB75 panels from 16x32 through 64x64 |
| Address E support | Dedicated jumper for 64x64 matrices; Adafruit defaults to pin 8 |
| Expansion | STEMMA QT I2C, JST 3-pin analog/GPIO, GPIO breakout |
| Onboard sensors | LIS3DH accelerometer |
| User controls | Two user buttons + reset button |
| Indicators | NeoPixel, red LED, 3 V and 5 V power indicators |
| Dimensions | 63.6 x 44.3 x 20.0 mm |
| Weight | 18.6 g |

### Why it is useful for iDotMatrix

- The ESP32-S3 provides Wi-Fi and BLE on the same MCU used by WLED and the iDotMatrix compatibility layer.
- 2 MB of PSRAM is particularly useful for large GIF and 64-pixel TEXT paths.
- The HUB75 connector and onboard level shifting avoid a separate matrix adapter board for the qualified setup.
- The S3 parallel-output capabilities are well suited to matrix refresh while WLED handles networking and application logic.
- The board can be powered by USB-C for small setups; larger matrices should use an appropriately sized external 5 V supply.

### Current project qualification

| Item | Value |
|---|---|
| WLED environment | `adafruit_matrixportal_esp32s3_idotmatrix_64x64` |
| Qualified WLED baseline | WLED 17.0.0-devV5 |
| Qualified WLED commit | `06ae26db67107cb3f6a3d107a92340035991a063` |
| Primary qualified display | 64x64 HUB75 RGB panel |
| Project role | 0.9.x S3/HUB75 reference platform |

See [[Build Profiles]] and [[Tested Combinations]] for the firmware and display combinations actually tested.

---

## ESP32-C3 SuperMini

![ESP32-C3 SuperMini](images/esp32-c3-supermini.jpg)


> **Project status:** Qualified legacy controller

The **ESP32-C3 SuperMini** is a very small ESP32-C3 development board used by the project for the legacy 16x16 hardware path.

### Main characteristics

| Item | Value |
|---|---|
| MCU | ESP32-C3FN4 |
| CPU | 32-bit RISC-V single core, up to 160 MHz |
| Flash | 4 MB |
| SRAM | 400 KB |
| ROM | 384 KB |
| Wi-Fi | IEEE 802.11 b/g/n, 2.4 GHz |
| Bluetooth | Bluetooth 5 LE |
| GPIO | 11 digital GPIO / PWM-capable pins |
| ADC | 4 analog inputs |
| Serial interfaces | I2C, SPI, UART |
| Buttons | RESET + BOOT |
| Onboard LED | Blue LED on GPIO8 |
| Approx. board size | 22.52 x 18 mm |
| Deep-sleep figure from vendor listing | approximately 43 uA |

### iDotMatrix notes

- Used by the project as the compact ESP32-C3 / 16x16 reference board.
- No PSRAM is required for the qualified legacy 16x16 path.
- An AudioReactive build profile is available.
- Release 0.9.1 adds a hardware-validated AudioReactive + dual-slot OTA profile for the 4 MB board.
- The project burn/soak investigation on this hardware did not identify a firmware stability problem; an observed power-off was ultimately traced to an external Home Assistant light command.
- A directly driven 5 V active buzzer was found too weak on the tested GPIO path; an external transistor/MOSFET driver is recommended when a buzzer is required.

### Current project qualification

| Item | Value |
|---|---|
| Flash | 4 MB |
| Primary display generation | 16x16 |
| WLED output path | Shared-RMT / IDF5 qualified path |
| Historical qualified WLED commit | `d55037f7510541eddc390c8f3d01afc5787aa44a` |
| Conservative override | `overrides/esp32c3-16x16.ini` |
| PlatformIO environment | `esp32c3dev_idotmatrix_16x16` |
| OTA override | `overrides/esp32c3-16x16-audio-ota.ini` |
| OTA environment | `esp32c3dev_idotmatrix_audio_16x16_ota` |
| Project role | Legacy compact controller |

---

## Classic ESP32 4 MB

> **Project status:** Qualified legacy controller

The classic ESP32 4 MB target represents the original WLED/iDotMatrix development line. The exact carrier-board photograph and revision should be added when the historical board is positively identified.

| Item | Value |
|---|---|
| MCU | ESP32 |
| Flash | 4 MB qualification baseline |
| PSRAM | Not required by the qualified path |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth |
| Historical WLED baseline | WLED 16.0.1 |
| Project role | Original / legacy 16x16 WLED target |

---

## Heltec WiFi Kit 32 V2.1

![Heltec WiFi Kit 32 V2.1](images/heltec-wifi-kit-32-v2.1.png)


> **Project status:** Documented hardware; combination qualification is tracked separately

The **Heltec WiFi Kit 32 V2.1** is an ESP32 development board with an integrated 0.96-inch OLED, Li-Po battery support, Wi-Fi and Bluetooth. Revision V2.1 entered public sale in May 2019 and upgraded the board to 8 MB of flash while improving RF performance, charging indication and power management.

### Main characteristics

| Item | Value |
|---|---|
| MCU | Espressif ESP32 |
| CPU | Dual-core Xtensa, up to 240 MHz |
| Flash | **8 MB** on V2.1 |
| SRAM | ESP32 internal SRAM; V2.1 vendor material lists 320 KB application RAM |
| Wi-Fi | IEEE 802.11 b/g/n, 2.4 GHz |
| Bluetooth | Bluetooth Classic + BLE 4.2 |
| USB | Micro-USB |
| USB-to-UART | CP2102 |
| Display | 0.96-inch 128x64 OLED, SSD1306 |
| Antenna | Improved onboard 2.4 GHz antenna on V2.1 |
| Battery | Li-Po connector with charging and battery-voltage monitoring |
| Battery sensing | ADC2_4 / GPIO13 |
| Vext | Switchable external-power output controlled by GPIO21 |
| Deep sleep | About 800 uA according to the V2.1 revision notes |
| Board dimensions | Approximately 50.2 x 25.5 mm |
| Pin pitch | 2.54 mm |

### V2.1 revision highlights

- Public sale from May 2019.
- Flash upgraded from 4 MB to **8 MB**.
- Improved 2.4 GHz antenna design and impedance matching.
- Charging-status orange LED blinking issue corrected.
- Basic low-power redesign, with approximately 800 uA quoted in deep sleep.
- Battery-voltage detection added on GPIO13.
- `Vext` switchable external-power output added.
- Power-management and general circuit stability improved.

`Vext` is controlled by GPIO21:

```cpp
digitalWrite(21, LOW);   // Vext ON
digitalWrite(21, HIGH);  // Vext OFF
```

### Useful interfaces and pin notes

The ESP32 provides UART, I2C, SPI, ADC, capacitive-touch and DAC peripherals. The board exposes the main buses and GPIOs on 2.54 mm headers.

Useful board-specific assignments include:

| Function | GPIO / note |
|---|---|
| I2C SDA / Vext control | GPIO21 |
| I2C SCL | GPIO22 |
| Battery voltage sensing | GPIO13 / ADC2_4 |
| OLED SDA | GPIO4 |
| OLED SCL | GPIO15 |
| OLED reset | GPIO16 |
| UART0 TX/RX | GPIO1 / GPIO3 |

Some exposed ESP32 pins are boot-strapping pins, input-only pins or are shared with onboard hardware. Check the board pinout before assigning iDotMatrix peripherals.

### Power and onboard hardware

The board includes:

- 0.96-inch 128x64 OLED;
- Li-Po charging and automatic USB/battery power support;
- battery-voltage monitoring;
- switchable `Vext` rail for external devices;
- RESET and PRG/BOOT controls;
- CP2102 USB-to-UART interface.

### iDotMatrix notes

This entry documents the **exact Heltec WiFi Kit 32 V2.1 hardware revision**. Hardware catalog entries do not automatically imply that every matrix/peripheral combination is qualified.

The board's 8 MB flash and classic dual-core ESP32 make it an interesting iDotMatrix/WLED platform, while its onboard OLED, Vext control and battery circuitry consume or share GPIO resources that must be considered when selecting matrix and peripheral pins.

See [[Tested Combinations]] for combinations actually exercised by the project.

### References

- [ESPBoards - Heltec WiFi Kit 32](https://www.espboards.dev/esp32/heltec-wifi-kit-32/)
- Heltec WiFi Kit 32 V2.1 revision information supplied with the project hardware.

## Adding a new controller board

Community hardware reports are welcome. Please identify the actual board rather than only the MCU family whenever possible.

A useful report includes:

1. exact product/model and hardware revision;
2. photograph or product link;
3. MCU;
4. flash and PSRAM;
5. wireless features;
6. matrix/output connectors;
7. relevant GPIO and power constraints;
8. WLED version and environment;
9. display used;
10. which iDotMatrix functions were tested;
11. any failures, workarounds or limitations.

Use [[Hardware Compatibility Report]] so results can later be promoted to [[Tested Combinations]].
