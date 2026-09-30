**Release:** `0.9.3`  
**Build:** `0.9.3`  
**Status:** stable; promoted from hardware-qualified `0.9.3-rc.1` without functional runtime changes

0.9.3 removes the internal iDotMatrix buzzer hardware/timing backend and delegates optional sound playback to the standalone **WLED Buzzer Usermod**. The BLE protocol and non-audio behavior remain aligned with 0.9.2.

The settings page now exposes only **Buzzer -> Enable** plus the orange **Requires the WLED Buzzer Usermod.** note. Without the external provider the control is visible but disabled, and iDotMatrix continues normally without audio.

Sound mapping:

| Event | External sound |
|---|---|
| Alarm | `triple_beep`, looped until Alarm stop |
| Program / Schedule | `notification` |
| Countdown completion | `triple_beep` |
| BLE connection | `connect` |
| BLE disconnection | `disconnect` |

The final hardware qualification used **WLED Buzzer Usermod release 0.1.0 / build final**. Its `triple_beep` inserts a 550 ms gap only when another repeat follows, preserving Countdown one-shot behavior while producing a clean Alarm cadence.

Hardware qualification passed with and without the external provider, including connect/disconnect, Countdown, Alarm repeat/stop, Program/Schedule, reboot/persistence, silent Alarm, no-sound Program and repeated-event checks. An ESP32-C3 soak pass also exercised Carousel/GIF cache activity, animations, Alarm and Program operations without progressive heap degradation.
