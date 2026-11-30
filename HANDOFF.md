# Session Handoff — Panasonic Lumix DMC-TZ10 / DMC-ZS7

Point any AI agent or developer to `HANDOFF.md` + `TZ10_MODDING_BLUEPRINT.md`.

## Verified State
- **Bit-for-Bit Decryption & Re-signing**: Verified via `lumix_fw_tool.mjs` (SHA-256: `2809f6b33e499853f4d1992027e9053c7f2355302cd6d22654f121e346917a12`).
- **Extracted Partitions**: All **16 partitions** in `decrypted_partitions/`.
- **Full C Decompilation**: **13 063 functions** (99.82% clean, 561 421 lines) in `decompiled/tz10_program_all.c` + `decompiled/functions_index.txt` (base VMA `0x77880000`).

## Quick Commands
```bash
node lumix_fw_tool.mjs info TZ10_V12.bin
node lumix_fw_tool.mjs decrypt TZ10_V12.bin TZ10_V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan TZ10_V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack TZ10_V12_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack TZ10_V12_DECRYPTED.bin decrypted_partitions TZ10_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt TZ10_MOD_DEC.bin TZ10_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin tz10_program.elf auto
```
