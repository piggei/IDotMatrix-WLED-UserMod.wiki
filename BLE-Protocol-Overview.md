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

The BLE callback does not perform heavy parsing. ATT writes are queued and processed in the normal WLED loop. Logical packets may span multiple ATT writes, and one ATT write may end one packet and begin another.

The normal logical-packet limit is 8192 bytes. Larger media objects use the Bulk/multipart mechanisms described in [[Protocol Reference]].

## Standard ACK form

Many commands reply on FA03 with:

```text
05 00 COMMAND SUBCOMMAND STATUS
```

Do not assume that the meaning of a status byte is universal. Program/Schedule and Bulk-style transfers have command-specific flow-control semantics.

## CRC32

Media objects use CRC32 for integrity checking. CRC32 validates transport/storage integrity only; it does not authenticate the peer.

## Layering

There are multiple independent layers:

```text
BLE ATT writes
      ↓
FA02 logical-packet reassembly
      ↓
command parser
      ↓
optional media transaction / multipart assembly
      ↓
renderer / filesystem / automation
      ↓
WLED pixel model
```

For Alarm and Program/Schedule, one media asset may span multiple **complete FA02 logical packets**, each repeating its feature-specific header. That second-level assembly is distinct from BLE fragmentation.
