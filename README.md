# fujifilm-x100vi-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X100VI** (`FPUPDATE.DAT`, v1.49).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X100VI** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v1.49, 109.25 MB) |
| **Container Type** | Type 8 |
| **Support Status** | **READ-ONLY (ECDSA P-256 72B)** |
| **SHA-256** | `0d48d2ae26ac7ebab9b0e4cac56324807ec1ea8ae30df06b0b9e79066dc0a14a` |
| **Decompiled Functions** | **3** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15ae230` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x10e02bc.bin` | `0x10e02bc` | 64-bit | `0x2b8f000` | `0x2bd3fa4` | 1 | `decompiled/stream_03_0x10e02bc.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
