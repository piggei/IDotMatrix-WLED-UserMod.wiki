## 0.9.4

- Stable release promoted from hardware-qualified rc.2 with no functional runtime changes.
- Final Waveshare reboot/persistence smoke retained one Alarm and a two-activity Schedule; the persisted Alarm fired successfully.
- Preserves the qualified Waveshare and MatrixPortal PSRAM/media policies.
- Documentation and Wiki packaging are aligned with the stable release.

## 0.9.4-rc.2

- Regression-fix-only candidate after the rc.1 audit reproduced Schedule multipart/quiet-commit and Alarm file/NVS atomicity defects.
- Adds targeted regression/failure-injection coverage and documentation/package corrections without changing PSRAM/media budgets.
- Consolidates Waveshare and MatrixPortal qualification evidence and freezes new features.
- Progressive Carousel/Preset item pipelining is deferred.

## 0.9.4-dev.16

- MatrixPortal dev.15 persistent source cache qualified on hardware: seven sources / 249,267 bytes resident, 25 hits, seven normal stages, zero fallback and zero eviction.
- Enables the existing one-item / 250 ms Carousel GIF look-ahead on MatrixPortal.
- Leaves the 256 KiB stage max, 1 MiB reserve, 384 KiB cache, 256 KiB entry limit and 8-entry metadata capacity unchanged.
- Waveshare policy and BLE/Carousel protocol semantics remain unchanged.

## 0.9.4-dev.15

- Keeps the MatrixPortal dev.14 transient stage policy unchanged at 256 KiB maximum / 1 MiB reserve.
- Enables bounded persistent PSRAM source reuse for durable Carousel GIFs: 384 KiB total, 256 KiB per entry, 8 metadata entries, existing LRU replacement.
- Adds an explicit Carousel look-ahead compile-time gate. MatrixPortal dev.15 sets it off so the persistent cache is qualified independently; Waveshare behavior remains unchanged.
- Records the dev.14 physical pass: 19/19 stage successes, zero fallback, 173,821-byte maximum active source, valid PSRAM invariants and recovered current largest block.

## 0.9.4-dev.14

- Adds MatrixPortal-specific transient whole-file GIF source staging after a physical 2 MiB PSRAM baseline was collected under native 64x64 Carousel/GIF load.
- MatrixPortal policy: 256 KiB stage maximum and 1 MiB reserve before allocation.
- Persistent MatrixPortal source cache and one-item look-ahead remain disabled.
- Reuses the qualified `IDotMatrixGifSourceStage` implementation and unchanged LittleFS fallback.
- Leaves Waveshare stage/cache/prefetch limits unchanged.

## 0.9.4-dev.13

- Pre-release cleanup only; qualified runtime/media behavior unchanged.
- Added `IDOT_LOW_MEMORY_RESCALE` as an independent build capability. Waveshare and MatrixPortal S3 HUB75 profiles disable it, hide the obsolete Rescale setting and force stale values off.
- Legacy larger classic profiles retain the RAM-saving storage mode and label it `Low-memory canvas downscale:`.
- Recorded dev.12 telemetry PASS and Waveshare 16x16 -> 64x64 plus 32x32 -> 64x64 automatic-scaling PASS with Rescale disabled.

## 0.9.4-dev.12

- Consolidates the hardware-qualified dev.11 one-item GIF look-ahead path.
- Records dev.11 hardware evidence: 12/12 successful prefetch copies, 19 already-cached look-aheads, 9/9 normal stages, zero fallback/fail, full 21-store/21-invalidation cache release, recovery of the current largest PSRAM block to 14,155,776 bytes and no visible delay.
- Fixes `gifStage peak` semantics when a persistent/prefetched source becomes active, restoring `gifStage peak >= gifStage bytes` without changing stage/cache/prefetch counters.
- Keeps Waveshare cache/stage/prefetch policy unchanged and leaves those defaults disabled on MatrixPortal until a separate 2 MiB-PSRAM measurement baseline is collected.
- No BLE protocol, AnimatedGIF frame timing, Carousel order/dwell, renderer, automation or external-buzzer behavior change.

## 0.9.4-dev.11

- Starts from the physically qualified dev.10 persistent source-reuse baseline: seven resident GIF sources / 249267 bytes, 119 hits, 7 misses/stores, only 7 playback stages, zero fallback/eviction and no PSRAM/largest-block drift across the final 593-second observation window.
- Adds one-item Carousel GIF look-ahead on the Waveshare direct-AnimatedGIF path.
- Arms look-ahead only after the current item becomes visible, waits 250 ms and considers only the immediately following playable Carousel slot.
- Adds non-owning `IDotMatrixGifSourceStage::prefetch()` so a future durable GIF can enter the existing PSRAM cache without releasing or replacing the active decoder source.
- Keeps dev.10 limits unchanged: 1 MiB persistent cache, 512 KiB per source, 12 metadata entries, LRU, 4 MiB reserve, 2 MiB normal stage maximum.
- Adds `gifPrefetch=attempts:<n> ok:<n> cached:<n> fail:<n> bytes:<n>` diagnostics. Prefetch work does not inflate playback `gifStage` counters.
- Keeps normal dev.10 playback staging/reuse/filesystem fallback authoritative when prefetch cannot complete.
- No BLE protocol, Carousel order/dwell, AnimatedGIF frame timing, rendering, automation or external-buzzer semantic change.

## 0.9.4-dev.10

- Real-device source-reuse gate PASS: seven-GIF Carousel stabilized at 7 resident sources / 249267 bytes, 119 hits, 7 misses/stores, only 7 playback stages, zero fallback/eviction, and the final 593-second window added 117 hits with no PSRAM/largest-block drift.
- Starts from the real-device-qualified dev.9 source-stage refactor (22/22 successful source stages, zero fallback in the reported smoke).
- Adds bounded Waveshare-only persistent PSRAM reuse for durable Carousel GIF sources.
- Uses a 1 MiB resident-byte budget, 512 KiB per-entry admission ceiling, 12-entry metadata capacity and LRU eviction.
- Keeps the 2 MiB transient stage maximum, 4 MiB pre-allocation reserve and automatic LittleFS fallback unchanged.
- Leaves app-upload/transient `/idot_play.gif` on one-play staging.
- Clears/invalidate resident sources when Carousel files are reset, reconfigured or replaced; active invalidated entries retire after decoder close.
- Makes resident cache state expendable under PSRAM pressure before allowing the normal stage path to fail.
- Adds `gifSourceCache=...` telemetry; a cache hit avoids a whole-file copy and therefore does not increment `gifStage attempts/ok`.
- Does not change BLE protocol, decoder/frame timing, Carousel order/dwell, rendering/scaling, automation or external-buzzer semantics.

## 0.9.4-dev.9

- Starts from the hardware-qualified dev.8 PSRAM staging/telemetry baseline: reported ~22 minute Carousel/GIF soak, 266/266 successful stages, zero fallback, telemetry invariants PASS and no persistent largest-block loss observed.
- Refactors whole-file GIF PSRAM staging ownership into `IDotMatrixGifSourceStage`.
- Keeps the 2 MiB maximum, 4 MiB pre-allocation reserve, 4096-byte copy chunks with scheduler yields and automatic LittleFS fallback unchanged.
- Keeps `gifStage=...`, AnimatedGIF callbacks and release timing unchanged.
- Adds no persistent source reuse, prefetch, decoded-frame cache change, protocol change or Carousel behavior change.
- Requires a short real-device Carousel/GIF regression smoke before the next PSRAM reuse experiment.

## 0.9.4-dev.8

- Corrected PSRAM low-water telemetry self-consistency in `/json/info`.
- Current `free` and `largest` samples are folded into their low-water marks before `peakUsed` is derived.
- GIF PSRAM staging remains unchanged from dev.7.

## 0.9.4-dev.7

- Added Waveshare-only whole-file GIF source staging in PSRAM for direct AnimatedGIF playback.
- Added 2 MiB per-GIF and 4 MiB free-PSRAM safety guards with automatic LittleFS fallback.
- Added `gifStage=...` runtime telemetry for bytes, peak, attempts, successes and fallbacks.
- Kept decoded-frame caching, Carousel preloading, protocol, BLE, rendering, automation and buzzer behavior unchanged.

## 0.9.4-dev.6

- Adds measurement-only PSRAM low-water telemetry to `/json/info`: total/free/minFree/peakUsed/largest/minLargest.
- Adds GIF-cache state and counters (`bytes`, `frameBytes`, `frames`, `builds`, `reuse`, `waits`, `lowHeapMin`).
- Does not change allocator/cache policy or any protocol, BLE, rendering, automation, settings or buzzer behavior.
- Establishes the baseline for the remaining media/audio soak before PSRAM staging, GIF prefetch or Carousel preloading is attempted.

## 0.9.4-dev.5

- Removed the temporary dev.4 Waveshare I2C audio probe after hardware confirmed `ES8311 @ 0x18` and `ES7210 @ 0x40`.
- Confirmed onboard-microphone AudioReactive with I2S `SD 39`, `WS 38`, `SCK 43`, `MCLK 12`; UDP Sound Sync receive mode must be disabled for local processing.
- Recorded hardware PASS for native 64x64, BLE reconnect, TEXT, static image, GIF, Carousel, reboot/persistence, Alarm/Program and Matrix Auto Rotation coexistence.
- Left 16x16/32x32 logical scaling and a sustained media/audio soak as the remaining Waveshare qualification items.
- Deferred larger physical layouts until matching hardware is available; next planned work is measurement-only PSRAM/cache telemetry.

## 0.9.4-dev.4 — AudioReactive debug build fix

- Kept the one-shot Waveshare I2C audio diagnostic introduced in dev.3.
- Removed the temporary AudioReactive `SR_DEBUG` compile flag after the pinned fork failed to compile its legacy debug macros on the WLED 17.0.0-devV5 ESP32-S3 USB-CDC build.
- No protocol, renderer, BLE, media, automation, settings-layout or buzzer behavior changes.

## 0.9.4-dev.2 — WLED 17 / Waveshare build-profile migration

- Switched the Waveshare iDotMatrix development target to WLED 17.0.0-devV5.
- Standardized the local environment name as `waveshare`, matching the short alias used in the project-wide PlatformIO override.
- Fixed the first build blocker: the upstream Waveshare `SHTC3_v2` entry uses a GitHub `/commit/` page URL that PlatformIO cannot clone.
- Repeated the upstream Waveshare custom-usermod list locally, preserving Internal Temperature and the pinned AudioReactive Usermod while expressing the same SHTC3_v2 commit as a cloneable Git URL.
- Updated Waveshare diagnostics to report the WLED 17.0.0-devV5 development baseline.
- No protocol, BLE, media, rendering, automation, settings-layout or external-buzzer behavior change from stable 0.9.3.

## 0.9.4-dev.1 — Waveshare ESP32-S3-RGB-Matrix qualification line

- Opened release 0.9.4 from stable 0.9.3.
- Added dedicated `overrides/waveshare-s3-hub75.ini` extending WLED v16.0.1's official `waveshare_esp32s3_32MB_hub75` environment.
- Preserves upstream 32 MB partition/OTA policy, HUB75 pinout/backend, 16 MB PSRAM configuration, ES8311/SD definitions and board-specific Usermods including AudioReactive.
- Added target-specific compile-time validation and `/json/info` diagnostics.
- Removed the old Waveshare recipe from `hub75-legacy.ini`.
- Physical WLED-only baseline with one 64x64 HUB75 Half-Scan panel: PASS. iDotMatrix dev.1 qualification: pending.
- No intentional protocol or feature behavior change from stable 0.9.3.

## 0.9.3

- Promoted the hardware-qualified 0.9.3-rc.5 candidate to stable 0.9.3.
- Final promotion changes only the build identifier and stable documentation; runtime behavior is unchanged.
- Final settings layout uses `Screen Type:`, groups Rescale with Screen Type, and starts `Device Name: IDM-` as the next logical section.

## 0.9.3-rc.5

- Presentation-only follow-up to RC4.
- Renamed the visible settings label from `DeviceName:` to `Device Name:` while preserving the fixed `IDM-` prefix before the editable suffix.
- Moved the extra vertical spacing to after the Rescale row, keeping Screen Type + Rescale visually grouped and separating Device Name below them.
- No protocol, BLE, media, rendering, automation or external-buzzer behavior changes.

## 0.9.3-rc.4

- Presentation-only follow-up to RC3.
- Renamed the visible settings label to `Screen Type:`.
- Moved `Scale the logical profile to the selected WLED 2D segment:` directly below the Screen Type reboot/reconnection note.
- Preserved the RC3 `DeviceName: IDM-` presentation.
- No protocol, BLE, media, rendering, automation or external-buzzer behavior changes.

## 0.9.3-rc.3

- Presentation-only follow-up to RC2.
- Corrected the DeviceName settings row to `DeviceName: IDM-`: `IDM-` is the fixed prefix and the input contains only the editable suffix.
- No protocol, BLE, media, rendering, automation or external-buzzer behavior changes.

## 0.9.3-rc.2 — Usermod Settings label correction

- Presentation-only follow-up to the hardware-qualified 0.9.3-rc.1 runtime.
- Removed duplicated internal configuration-key prefixes from the iDotMatrix Usermod Settings page.
- WLED's original generated text nodes are now relabeled directly; `addInfo()` is reserved for explanatory notes.
- No protocol, BLE, renderer, media, automation or external-buzzer runtime behavior changed.

## 0.9.3-rc.1 — external buzzer integration release candidate

- Renumbered the hardware-tested external-buzzer integration from temporary 0.10.0 development identifiers to release 0.9.3.
- Promoted the tested runtime without functional changes beyond release/build identity.
- Qualified builds with and without WLED Buzzer Usermod and verified the conditional Buzzer Enable control.
- Qualified BLE connect/disconnect, natural Countdown, Alarm and Program/Schedule sound routing.
- Updated the recommended external provider to WLED Buzzer Usermod 0.1.0-rc.7, including the 550 ms repeat-only `triple_beep` gap used by Alarm.

## 0.10.0-dev.3 — optional bridge hardening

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

- Keeps the 0.9.2-dev.3 passive-buzzer backend unchanged.
- Adds a dedicated **Buzzer** section heading.
- Orders controls as **Buzzer Pin -> Buzzer Type -> type-specific polarity -> Test buzzer**.
- Shows only the polarity option relevant to the selected buzzer type.
- Removes the redundant **Buzzer test** subheading.

## 0.9.2-dev.3 — passive buzzer and Clock presentation persistence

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
