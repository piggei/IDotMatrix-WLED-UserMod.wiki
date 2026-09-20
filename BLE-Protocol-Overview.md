The Usermod emulates the observed BLE interface used by iDotMatrix devices while mapping accepted commands into WLED.

## GATT services

| Role | UUID | Properties |
|---|---|---|
| FA service | `000000fa-0000-1000-8000-00805f9b34fb` | Service |
| FA02 | `0000fa02-0000-1000-8000-00805f9b34fb` | Write / Write Without Response |
| FA03 | `0000fa03-0000-1000-8000-00805f9b34fb` | Read / Notify |
| AE service | `0000ae00-0000-1000-8000-00805f9b34fb` | Service |
| AE01 | `0000ae01-0000-1000-8000-00805f9b34fb` | Write / Write Without Response |
| AE02 | `0000ae02-0000-1000-8000-00805f9b34fb` | Read / Notify |

Manufacturer data:

```text
54 52 00 70 SCREEN_TYPE
```

## Normal FA02 framing

Normal commands start with a 16-bit little-endian total length:

```text
LENlo LENhi COMMAND SUBCOMMAND ...
```

The BLE callback queues ATT writes and parsing happens in the normal WLED loop. One FA02 logical packet may span multiple ATT writes; one ATT write can also finish one packet and begin the next.

The logical FA02 packet maximum is **8192 bytes**.

## Multipart is a second layer

Some complete media objects are larger than one FA02 logical packet. In those cases there are two independent layers:

```text
BLE ATT fragments
      ↓
FA02 logical-packet assembler
      ↓
complete FA02 packet
      ↓
feature-specific multipart transaction
      ↓
complete media object
```

Confirmed examples include Alarm, Program/Schedule and 0.9.1 Graffiti full-raster uploads. Increasing the 8192-byte FA02 maximum is not required for the captured 64x64 Graffiti transfer because each complete logical packet is only 4105 bytes.

## Graffiti full-raster example

The original 64x64 app sends three complete type-0 FA02 packets:

```text
4096 RGB bytes, marker 0x00 -> ACK 05 00 00 00 02
4096 RGB bytes, marker 0x02 -> ACK 05 00 00 00 02
4096 RGB bytes, marker 0x02 -> ACK 05 00 00 00 01
```

This transport is distinct from compact inline PNG and generic CRC Bulk RAW. See [[Protocol Reference]].

## ACK semantics

Many normal commands use:

```text
05 00 COMMAND SUBCOMMAND STATUS
```

Status meanings are **command-specific**. Generic Bulk uses `0x01` while incomplete and `0x03` at successful completion; Graffiti full-raster uses `0x02` while incomplete and `0x01` at completion; Schedule has its own validated `0x01`/`0x03` flow.

## CRC32 and security

CRC32 validates media integrity where the protocol carries a CRC field. The Graffiti full-raster type-0 envelope has no CRC field and completes by exact byte count. CRC is not authentication.

The compatibility GATT profile intentionally follows the observed unauthenticated original-device behavior.
