# Panasonic Lumix DMC-TZ10 / DMC-ZS7 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (13 063 functions / 561 421 lines of C)** for the **Panasonic Lumix DMC-TZ10 / DMC-ZS7** (Venus Engine HD II (MN103S / AM33), µITRON RTOS) — powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key as DMC-TZ6 & DMC-FZ45).
  - MD5 verified (`@0x040`): `7125ec82bbc118824b0a41d9d86a8716`.
  - Roundtrip verified: `SHA-256 = 2809f6b33e499853f4d1992027e9053c7f2355302cd6d22654f121e346917a12`.
- **Full C Decompilation Included (`decompiled/tz10_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM base **`0x77880000`** (`mn10300:LE:32:default`).
  - **13 063 functions** decompiled (**99.82% clean**, **561 421 lines of C**, ~13.62 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 16 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/tz10_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77880000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all functions |
| `decrypted_partitions/` | All 16 extracted partitions + `partitions.json` |
| `TZ10_V12.bin` / `TZ10_V12_DECRYPTED.bin` | Official & decrypted v1.22 firmware images |
| `TZ10_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info TZ10_V12.bin
node lumix_fw_tool.mjs decrypt TZ10_V12.bin TZ10_V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan TZ10_V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack TZ10_V12_DECRYPTED.bin decrypted_partitions
```
