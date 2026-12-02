# Fujifilm X100VI — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (3 functions)** for the **Fujifilm X100VI** (Unknown, Type 8) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (ECDSA P-256 72B)**
- **Firmware Tested**: `FPUPDATE.DAT` (v1.49, 109.25 MB)
- **SHA-256**: `0d48d2ae26ac7ebab9b0e4cac56324807ec1ea8ae30df06b0b9e79066dc0a14a`
- **Ghidra 12.2 Decompilation**: **3 functions** exported across 3 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (3 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15ae230` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x10e02bc.bin` | `0x10e02bc` | 64-bit | `0x2b8f000` | `0x2bd3fa4` | 1 | `decompiled/stream_03_0x10e02bc.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
