Please use this template when reporting a new board, matrix, peripheral, or complete combination.

**Successful and unsuccessful tests are both useful.**

The goal is not merely to collect “works / does not work” reports, but to build a hardware catalog that can eventually distinguish controller limitations, matrix electrical requirements, WLED configuration issues and iDotMatrix-specific compatibility.

## Report type

Choose one or more:

- [ ] New controller board
- [ ] New LED matrix/panel
- [ ] New peripheral
- [ ] New complete board + matrix combination
- [ ] Problem with already documented hardware

## Controller board

- Manufacturer:
- Exact model:
- PCB/hardware revision:
- MCU:
- Flash:
- PSRAM:
- Product link:
- Photo/link to photo:

## LED matrix

- Manufacturer:
- Exact model/product code:
- Resolution:
- Interface:
- Pixel pitch:
- Physical dimensions:
- Scan mode (HUB75):
- Supply voltage:
- Product link:
- Photo/link to photo:

## Optional peripherals

- Buzzer:
- RTC:
- Microphone/audio board:
- Level shifter/buffer:
- Other:

## Firmware

- iDotMatrix Usermod version:
- WLED version:
- WLED commit SHA:
- PlatformIO environment/profile:
- iDotMatrix logical profile:

## Functional results

Mark each item `PASS`, `FAIL`, or `NOT TESTED`.

- Boot / WLED operation:
- BLE advertising:
- Official app connection:
- Brightness:
- Clock:
- Static images:
- Graffiti full-raster / DIY image upload:
- GIF:
- TEXT 16:
- TEXT 32:
- TEXT 64:
- Alarm:
- Program/Schedule:
- Preset / Default:
- Carousel:
- Reset:
- Reboot/reconnect:
- OTA update:
- Filesystem content after OTA:
- AudioReactive LEVEL effects:
- AudioReactive FFT effects:
- Extended soak test:

## Problems observed

Describe any:

- compilation errors;
- pin conflicts;
- mapping/orientation errors;
- incorrect colors;
- flicker;
- BLE instability;
- filesystem problems;
- watchdog/reboot events;
- memory exhaustion;
- power problems;
- peripheral electrical issues;
- feature-specific failures.

## Overall result

Choose the closest description:

- Fully working in the tested configuration
- Mostly working with minor limitations
- Partially working
- Boots/compiles but major functions fail
- Not working

Please include logs, screenshots, photographs and exact reproduction steps when they help explain the result.
