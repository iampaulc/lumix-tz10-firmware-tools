# Panasonic Lumix DMC-TZ10 / DMC-ZS7 — Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-TZ10 / DMC-ZS7
- **SoC / CPU**: Venus Engine HD II (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: µITRON
- **Firmware**: `TZ10_V12.bin` (v1.22, `16592384` bytes / `0xfd2e00`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `7125ec82bbc118824b0a41d9d86a8716` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `2809f6b33e499853f4d1992027e9053c7f2355302cd6d22654f121e346917a12`
- **SDRAM Load Address (VMA)**: `0x77880000`
- **Ghidra 12.2 C Decompilation**: **13 063 functions** (**99.82% clean**, 561 421 lines, 13.62 MB) in `decompiled/tz10_program_all.c`

---

## 2. Partition Table (16 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x558000` (5472 KB) | `0x00010000` |
| `02` | `storage` | `0x55c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x55c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x55e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x560600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x563600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x568600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x578600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x5a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x7e0600` | `0x200000` (2048 KB) | `0x00888000` |
| `11` | `packfile` | `0x9e0600` | `0x580000` (5632 KB) | `0x00aa4000` |
| `12` | `ninsho_fc1` | `0xf60600` | `0x4000` (16 KB) | `0x011b4000` |
| `13` | `ninsho_fc2` | `0xf64600` | `0x1c000` (112 KB) | `0x011b8000` |
| `14` | `frame_pack` | `0xf80600` | `0x50000` (320 KB) | `0x011d4000` |
| `15` | `avchd_info` | `0xfd0600` | `0x2800` (10 KB) | `0x01224000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: TZ10 v1.22 ===
Partitions: 16
Program VMA (detected): 0x77880000
Free Code Cave (0xFF) : 0x53deb0..0x557fff (104.3 KB)
  DMC-          -> 0xff10:"DMC-TZ10", 0x371158:"DMC-GF1"
  .upd          -> 0x3ada41:"A:\\TZ10e.upd", 0x3ada4d:"A:\\TZ10.upd"
  .AHX          -> 0x3ada57:"\\TZ10.AHX", 0x3ada62:"\\TZ10E.AHX"
  FIRMWARE.BIN  -> 0x3815fd:"B:\\FIRMWARE.BIN", 0x38160d:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3815df:"wB:\\ROMDATA.BIN", 0x3815ee:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x35424f:"wB:\\SETUP.ADJ", 0x35425d:"A:\\SETUP.ADJ"
  .RW2          -> 0x3866a2:".RW2", 0x3adb64:".RW2"
  .RAW          -> 0x3866a8:".RAW", 0x3adb5e:".RAW"
  AVCHD         -> 0x341e24:"wAVCHD_ROOT", 0x342509:"w\\PRIVATE\\AVCHD", 0x342510:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xf6c38
```
