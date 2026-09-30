## 0.9.3 — stable external buzzer integration

- Promoted hardware-qualified `0.9.3-rc.1` directly to stable 0.9.3 with no functional runtime changes beyond the build identifier.
- Final hardware validation covered provider-present/provider-absent builds, BLE connect/disconnect, Countdown, Alarm repeat/stop, Program/Schedule, reboot/persistence and negative sound-policy checks.
- Final ESP32-C3 soak validation exercised Carousel/GIF activity, animations, Alarm and Program operations without progressive heap degradation.
- Qualified WLED Buzzer Usermod release 0.1.0 / build final as the external sound provider.

## 0.9.3-rc.1 — external buzzer integration release candidate

- Renumbered the hardware-tested external-buzzer integration from temporary 0.10.0 development identifiers to release 0.9.3.
- Promoted the tested runtime without functional changes beyond release/build identity.
- Qualified builds with and without WLED Buzzer Usermod and verified the conditional Buzzer Enable control.
- Qualified BLE connect/disconnect, natural Countdown, Alarm and Program/Schedule sound routing.
- Updated the recommended external provider to WLED Buzzer Usermod 0.1.0-rc.7, including the 550 ms repeat-only `triple_beep` gap used by Alarm.

## 0.10.0-dev.2 — optional bridge hardening

- First dev.1 hardware pass confirmed connection, Countdown, Alarm and Program/Schedule through the external Buzzer Usermod.
- Alarm now uses looping `triple_beep` instead of the siren-like `alarm` sound.
- BLE disconnection now maps to `disconnect`.
- Replaced direct `WLEDBuzzerService.h` detection with a weak `extern "C"` bridge supplied by WLED Buzzer Usermod 0.1.0 / rc.6.
- The iDotMatrix-only build no longer pulls a sibling Buzzer repository through PlatformIO LDF.

## 0.10.0-dev.1 — external buzzer service migration

- Removed the internal `IDotMatrixBuzzer` engine and all buzzer GPIO/Active/Passive/polarity/LEDC/timer code.
- Removed the local buzzer-test endpoint and Test button.
- Added optional `WLEDBuzzerService` consumer integration.
- Reduced iDotMatrix Buzzer settings to **Enable** plus the orange dependency note.
- Disabled the control automatically when the external Buzzer Usermod is not compiled.
- Preserved logical Alarm, Program/Schedule, Countdown and BLE connection sound events.
- Stable 0.9.2 remains the qualification baseline pending hardware validation of the new service boundary.

## 0.9.2 — stable buzzer/Clock release

- Promoted the final hardware-qualified 0.9.2 development baseline to stable `release=0.9.2`, `build=0.9.2` with no runtime changes in the packaging step.
- Hardware requalification confirmed Test buzzer, BLE connection, natural Countdown completion, Alarm and Program/Schedule runtime sound paths.
- Retained the ESP-IDF `esp_timer` 2 ms buzzer service, phase-preserving deadlines, timing diagnostics, Passive 2 kHz backend and safe trigger-low idle handling.
- Consolidated Active/Passive settings, final UI cleanup, runtime routing fixes, post-media-load timing correction and persistent Clock presentation preferences.

## 0.9.2-dev.11 — real-time buzzer scheduling

- Physical testing after dev.10 still showed audible Alarm/Program timing imperfections.
- Comparison with 0.9.0-rc.3 confirmed that the older branch used the same WLED-loop-driven buzzer scheduler.
- ESP32 buzzer-envelope service now runs from ESP-IDF `esp_timer` at 2 ms cadence instead of depending on WLED loop timing.
- Added serialized timer/WLED task access, phase-preserving deadlines, WLED-loop fallback, and `/json/info` timing/lateness diagnostics.
- Audible pattern constants and Active/Passive hardware behavior remain unchanged.

## 0.9.2-dev.10 — Alarm/Program buzzer timing correction

- Comparison with the supplied 0.9.0-rc.3 source confirmed that the core non-blocking buzzer pattern engine is unchanged; the timing defect was in the automation callers.
- Alarm and Program/Schedule synchronously load their media before starting sound. Dev.9 still passed the pre-load loop timestamp into the buzzer, so variable load time could make the first 90 ms deadline already expired.
- Alarm now starts its repeating trill from a fresh post-load `millis()` timestamp and measures the configured Alarm duration from that same real activation point.
- Program/Schedule now starts its finite three-group alert from a fresh post-load timestamp.
- The 90 ms ON / 70 ms gap / 550 ms group pause, per-Alarm sound flag, Program global sound flag, passive 2 kHz backend, BLE connection beep and Countdown completion trill remain unchanged.
- Host regression now simulates a 250 ms synchronous media-load delay and verifies the post-load start timestamp for both Alarm and Program/Schedule.
- Final 0.9.2 promotion remains blocked pending physical timing validation.

## 0.9.2-dev.9 — runtime buzzer routing correction

- Reopens the 0.9.2 development line after dev.8 hardware testing confirmed the configuration-page test but exposed missing runtime buzzer notifications.
- A direct comparison with the hardware-proven 0.9.1 source confirms that `IDotMatrixBuzzer`, `IDotMatrixAutomation`, `IDotMatrixProtocol`, and `IDotMatrixBLEServer` were unchanged through dev.8; Alarm/Program protocol semantics are therefore preserved.
- Adds the missing BLE connection notification: one 90 ms low-priority beep.
- Adds the missing natural Countdown-completion notification: one three-pulse trill, independent of the existing asynchronous FA03 completion reply.
- Keeps Alarm sound conditional on the per-alarm `buzzer` field and Program/Schedule sound conditional on the global sound flag.
- Adds regression coverage for audible/silent Alarm, Program/Schedule activation sound, Countdown completion sound and BLE connection sound.
- Final 0.9.2 promotion is blocked until these runtime paths are physically revalidated.

## 0.9.2-dev.8 — final settings spacing cleanup

- Removes the small horizontal rule directly below the **iDotMatrix** Usermod title.
- Removes the extra blank line between **Buzzer** and **Buzzer Pin**.
- Leaves all Buzzer labels, conditional visibility, Test buzzer behavior and runtime/backend logic unchanged from dev.7.

## 0.9.2-dev.7 — buzzer settings text cleanup

- Removes the autogenerated `BuzzerActiveHigh` / `BuzzerPassiveTrigger` prefixes from the two conditional polarity lines.
- Moves the saved-settings warning below **Test buzzer** and changes it to **Save first: test uses saved settings.**
- Leaves conditional visibility and the hardware-validated buzzer backend unchanged.

## 0.9.2-dev.6 — buzzer conditional-row nesting fix

- Fixes the remaining dev.5 Active-mode visibility defect observed on the physical WLED Usermod Settings page.
- Wraps the later Passive polarity line before the earlier Active line so the two conditional wrappers remain siblings instead of becoming nested.
- Active/Passive switching now reveals the correct option in both directions.
- Removes the extra vertical gap before the type-specific polarity option while keeping one independent **Test buzzer** button and save-first warning.
- Leaves the hardware-validated buzzer backend, Clock persistence and BLE protocol unchanged.

## 0.9.2-dev.5 — buzzer settings DOM correction

> Physical validation later found that the wrapper construction order could nest the Active line inside the Passive wrapper, so switching to Active could hide both. Superseded by dev.6.

- Fixes the remaining dev.4 frontend defect after confirming that WLED Usermod settings are a flat `<br>`-separated DOM rather than independent per-field rows.
- Shows only the Active or Passive polarity control matching **Buzzer Type** and updates it immediately when the type changes.
- Keeps one independent **Test buzzer** action below the conditional setting with a save-first warning.
- Leaves the hardware-validated passive-buzzer backend, Clock persistence and BLE protocol unchanged.

## 0.9.2-dev.4 — Usermod settings UI regression fix

- Fixes the dev.3 regression that could make the complete iDotMatrix section disappear from Usermod Settings.
- Keeps the hardware-validated passive-buzzer backend unchanged.
- Replaces the oversized label-rewrite JavaScript with native WLED `addInfo()` label overrides.
- Keeps the generated `appendConfigData()` script below WLED's limited settings buffer.
- Uses safe type-specific row hiding that cannot select the whole Usermod container.
- Keeps the intended layout: **Buzzer Pin -> Buzzer Type -> relevant polarity -> Test buzzer**.

## 0.9.2-dev.3 — buzzer settings UI cleanup

- Keeps the 0.9.2-dev.2 passive-buzzer backend unchanged.
- Adds a dedicated **Buzzer** section heading.
- Orders controls as **Buzzer Pin -> Buzzer Type -> type-specific polarity -> Test buzzer**.
- Shows only the polarity option relevant to the selected buzzer type.
- Removes the redundant **Buzzer test** subheading.

## 0.9.2-dev.2 — passive buzzer and Clock presentation persistence

- Adds Active/Passive buzzer selection to the Usermod settings.
- Adds High/Low trigger selection for passive buzzer modules.
- Uses ESP32 LEDC at 2 kHz for passive sound while preserving the existing non-blocking pattern semantics.
- Persists Clock style, 12/24-hour mode, date visibility and RGB colour in NVS.
- Loads those preferences before standalone Clock fallback, fixing the pre-app-connection presentation reset.
- Device reset clears the new Clock preference state.
- Implementation is aligned with the standalone emulator 0.5.2/B190 reference behavior.

## 0.8.x — stable 16x16 foundation

The 0.8 line established the stable BLE compatibility layer on classic ESP32 and ESP32-C3 16x16 targets, including media handling, automation, AudioReactive integration and the persistent Carousel model.

## 0.9.0 — MatrixPortal / native HUB75 release

0.9.0 moved the primary platform to ESP32-S3/PSRAM and WLED native HUB75 while retaining earlier logical profiles. Major work included logical/physical 16/32/64 abstraction, native 64x64 rendering, 64-pixel TEXT and 16654-byte payloads, multi-row static TEXT, persistent mixed Carousel, volatile transactional Preset/Default, multipart Alarm/Program media, rebuilt Clock/timer/scoreboard artwork, audio-effect refinements, WLED ownership transitions and filesystem hardening.

## 0.9.1 — Graffiti multipart and C3 OTA maintenance release

0.9.1 keeps the 0.9.0 runtime feature baseline and adds:

- original-app Graffiti full-raster multipart transport reconstructed from Bluetooth capture and emulator B171;
- physical 64x64 validation with multiple complex photographic Graffiti images;
- ESP32-C3 4 MB AudioReactive + dual-slot OTA profile, including three consecutive OTA cycles and populated media/automation stress testing;
- `overrides/` and `partitions/` repository organization;
- final native 64x64 Clock styles 0/3 date-spacing correction: HH:MM unchanged, day unchanged, `/` + month moved two physical LEDs right;
- final documentation/protocol/qualification consolidation.

The stable release reports `release=0.9.1`, `build=0.9.1`.
