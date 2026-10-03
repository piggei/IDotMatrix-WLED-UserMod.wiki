Current stable release: **release 0.9.4 / build 0.9.4**. MatrixPortal remains the 0.9.x reference platform; Waveshare is the 0.9.4 optimization/qualification target. Both native-S3 media policies are hardware-qualified through dev.16, while the rc.2-to-final promotion changes only release/build identity and documentation.

The hardware section is organized by **component**, not by pre-defined board/display bundles. Each catalog entry can include the actual product photograph, technical characteristics, project-specific notes and an independent support status.

This distinction is intentional:

- a controller board can be documented even before every display combination has been tested;
- a matrix panel can be documented independently from the controller used to drive it;
- optional peripherals can have their own requirements and limitations;
- only the combinations that were actually exercised on real hardware are listed as validated combinations.

## Hardware catalog

### [[Controller Boards]]

Controller and development boards used or investigated by the project.

Each board entry should include:

- a photograph;
- exact model / PCB revision when known;
- MCU;
- flash;
- PSRAM;
- wireless interfaces;
- useful connectors and GPIO characteristics;
- WLED environment/profile notes;
- iDotMatrix-specific limitations;
- project support status.

### [[LED Matrices]]

Display panels and matrix technologies used by the project.

Each matrix entry should include:

- a photograph;
- interface type;
- physical resolution;
- pixel pitch / dimensions when known;
- scan mode where relevant;
- voltage/current requirements;
- WLED backend;
- logical resolutions exercised by iDotMatrix;
- project support status.

### [[Peripherals]]

Optional hardware such as:

- active/passive buzzers;
- RTC modules;
- microphones / AudioReactive input hardware;
- level shifters;
- external power or driver stages;
- other project accessories.

Peripherals are documented independently because their electrical requirements are often more important than the controller/display combination itself.

## Tested combinations

See [[Tested Combinations]] for complete board + display + firmware combinations that were actually exercised.

A component appearing in the catalog does **not** automatically mean that every possible combination is supported.

## Support states

| Status | Meaning |
|---|---|
| **Qualified** | Extensively tested on real hardware and used as a project/release qualification target. |
| **Validated** | Core functionality has been tested successfully on real hardware. |
| **Simulated** | Software/rendering path has been exercised without that exact physical hardware. |
| **Experimental** | Expected to work or under investigation, but hardware validation is incomplete. |
| **Community reported** | Reported by a user; project maintainers have not reproduced the test yet. |
| **Unsupported** | Known to be incompatible or intentionally outside the supported architecture. |

## Help us expand the hardware catalog

If you use the Usermod with a board, matrix or peripheral that is not yet documented, **please tell us about it even if it did not work perfectly**.

We want both successful and unsuccessful reports. Real-world failures help identify limitations involving memory, pinout, BLE, filesystem, HUB75 timing, power delivery and WLED configuration.

Use the template in [[Hardware Compatibility Report]]. Please include the exact board and panel models whenever possible, photographs or product links if available, and describe which functions were tested.

Community reports can be added to the catalog as **Community reported** and promoted to **Validated** or **Qualified** after sufficient reproducible testing.
