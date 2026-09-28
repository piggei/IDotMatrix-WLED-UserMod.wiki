**Status:** Stable release  
**Release:** `0.9.2`  
**Build:** `0.9.2`

0.9.2 is the stable release following 0.9.1. It promotes the hardware-validated `0.9.2-dev.8` runtime baseline without adding new functional behavior during final promotion.

## Highlights

- Active/passive buzzer selection in Usermod settings.
- 2 kHz LEDC passive-buzzer backend with safe trigger-low HIGH idle handling.
- Final Buzzer UI with one type-specific polarity control, one Test buzzer button and save-first guidance.
- Persistent Clock style, 12/24-hour mode, date visibility and RGB colour restored before standalone Clock fallback.
- Device reset clears persisted Clock presentation preferences.
- Complete 0.9.1 functionality retained unchanged, including Graffiti multipart, ESP32-C3 OTA and MatrixPortal/HUB75 support.

## Buzzer support

The final settings order is:

```text
Buzzer
Buzzer Pin
Buzzer Type
<type-specific polarity>
Test buzzer
Save first: test uses saved settings.
```

Active mode shows only **Active buzzer active-high:**. Passive mode shows only **Passive buzzer trigger:**. Switching type updates the visible option immediately.

Passive sound uses ESP32 LEDC at approximately 2 kHz. For low-level-trigger modules, the implementation uses 10-bit full-scale duty (`1023`) for the silent HIGH state after `ledcWriteTone()`. Hardware validation confirmed the expected three tones followed by complete silence with no idle heating.

## Clock presentation persistence

Clock style, 12/24-hour mode, date visibility and RGB colour are persisted in NVS after stable app Clock commands. They are loaded during startup before fallback Clock rendering, so the last Clock appearance is available even before the app reconnects. The existing transient `showDate=0` protection remains intact. Device reset clears the stored Clock presentation preferences.

## Compatibility retained

The release retains the complete qualified 0.9.1 baseline: original-app Graffiti full-raster multipart, ESP32-C3 4 MB AudioReactive + dual-slot OTA, native MatrixPortal S3 / 64x64 HUB75, logical 16x16/32x32/64x64 scaling, large TEXT, GIF/image playback, persistent Carousel, volatile Preset/Default, Alarm, Program/Schedule, Audio/Rhythm, Clock/timers/scoreboard and WLED ownership transitions.

## Qualified baselines

```text
MatrixPortal S3 / HUB75
WLED 17.0.0-devV5
06ae26db67107cb3f6a3d107a92340035991a063

ESP32-C3
WLED 17.0.0-devV5
d55037f7510541eddc390c8f3d01afc5787aa44a
```

The `devV5` suffix belongs to the upstream WLED baseline, not to the iDotMatrix release.

## Promotion

The final release differs from the qualified `0.9.2-dev.8` runtime baseline only in release/build identification and documentation. BLE protocol, rendering, media paths, automation, buzzer timing and Clock persistence are intentionally unchanged.
