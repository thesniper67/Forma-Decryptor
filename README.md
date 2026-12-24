# Forma-Decryptor

Open-source Roblox client decryptor and offset dumper used by the Forma emulator.

## Build

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

Requires Visual Studio build tools and (for decrypt_offline) the Unicorn SDK: `py -3 -m pip install unicorn`.

## Offline usage

1. Put the target client files in `out/raw_cdn/`: `RobloxPlayerBeta.exe`, `RobloxPlayerBeta.dll`, `WebView2Loader.dll`.
2. Run `out/decrypt_offline.exe` (or `--no-int3` for fast mode).
3. The decrypted PE is written to `out/RobloxPlayerBeta.exe.offline_decrypted.exe`.
