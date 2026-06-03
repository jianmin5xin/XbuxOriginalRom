# Xbox OG ROM Snapshot: visible boot animation baseline

This local repository tracks known-good ROM snapshots for the XEMU bring-up work.

## Current baseline

- Snapshot name: `test_rom_xm3_keepinit_reencoded.bin`
- ROM path in this repo: `roms/test_rom_xm3_keepinit_reencoded.bin`
- Original source path: `C:\xbox\test_rom_xm3_keepinit_reencoded.bin`
- Deployed BIOS path: `K:\YOUXI\xboxOriginalSim\BIOS\Complex_4627.bin`
- MD5: `C94B1989162AFDE15B6DDEAB5E3187C5`
- Size: `1,048,576` bytes
- Confirmed behavior: XEMU shows the Xbox boot animation / logo.
- Runtime checkpoint observed through HMP monitor: `ExpPhase1Checkpoint = 0x1700`
- Title-side execution observed: `EIP = 0x0030E566`

## XEMU launch used for verification

```powershell
Copy-Item C:\xbox\test_rom_xm3_keepinit_reencoded.bin K:\YOUXI\xboxOriginalSim\BIOS\Complex_4627.bin -Force
Start-Process -FilePath F:\xboxOriginalSim\xemu.exe -ArgumentList '-monitor','tcp:127.0.0.1:4499,server,nowait' -WorkingDirectory F:\xboxOriginalSim
```

## Notes

- Do not use `test_rom_xm3_nocbskip_reencoded.bin` as the visual boot baseline. It is a later black-screen diagnostic build.
- This snapshot is the current restore point for "visible Xbox boot animation / logo" testing.
