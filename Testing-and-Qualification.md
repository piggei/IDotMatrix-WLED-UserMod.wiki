## 0.9.3 final qualification

The stable 0.9.3 gate validates iDotMatrix as a consumer of the standalone WLED Buzzer Usermod. Automated checks verify that the old `IDotMatrixBuzzer` backend, GPIO settings, LEDC/timer code and local Test endpoint are absent and that the optional weak-link bridge is used instead.

Hardware validation passed with both optional-dependency states and with **WLED Buzzer Usermod release 0.1.0 / build final** for the sound-enabled pass. BLE connection/disconnection, natural Countdown, Alarm loop/stop, Program/Schedule, reboot/persistence, silent Alarm, no-sound Program and repeated-event checks all passed.

An ESP32-C3 soak pass also exercised Carousel/GIF cache activity, animations, Alarm and Program operations while BLE remained active. The observed minimum heap did not decline further and the largest free block remained stable, providing no evidence of progressive heap degradation during the qualification run.

The final build is promoted directly from hardware-qualified `0.9.3-rc.1` without functional runtime changes beyond the build identifier.

