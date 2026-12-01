# fujifilm-gfx100s-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm GFX100S** (`GXUP0004.DAT`, v2.19).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **GFX100S** |
| **Processor** | Unknown |
| **Firmware File** | `GXUP0004.DAT` (v2.19, 50.20 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `ea997915ac5accc79699392b47909bb29506f66ec8d571e5804dd1fb0408fd12` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x12c9a80` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x620274.bin` | `0x620274` | 32-bit | `0x1f28000` | `0x21a8d98` | 1 | `decompiled/stream_01_0x620274.c.gz` |

## Usage

Inspect or unpack your own official `GXUP0004.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info GXUP0004.DAT
node open-camera-firmware.mjs unpack GXUP0004.DAT unpacked/
```
