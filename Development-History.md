# Stable release history

This page intentionally records **stable public releases only**. Development builds and release-candidate pages are not part of the production Wiki.

## 0.9.4

- Adds hardware-qualified Waveshare ESP32-S3-RGB-Matrix support on WLED 17.0.0-devV5.
- Qualifies native 64x64 plus logical 16x16 and 32x32 automatic scaling on Waveshare.
- Adds guarded PSRAM whole-file GIF staging, bounded persistent source caching and one-item Carousel look-ahead on native S3 targets with board-specific memory policies.
- Qualifies the corresponding MatrixPortal S3 staging/cache/prefetch policy for its 2 MiB PSRAM configuration.
- Hardens Schedule multipart publication and Alarm LittleFS/NVS persistence.
- Preserves the external WLED Buzzer Usermod integration model and BLE compatibility behavior.

## 0.9.3

- Moves optional sound ownership to the standalone WLED Buzzer Usermod.
- Retains the qualified media, automation and display behavior from the previous stable line.

## 0.9.2

- Consolidates live TEXT ownership and the qualified media/automation baseline.

## 0.9.1

- Expands 64x64 MatrixPortal qualification, including full-raster Graffiti multipart behavior and large TEXT payloads.

## 0.9.0

- Establishes the first stable WLED iDotMatrix compatibility release line.
