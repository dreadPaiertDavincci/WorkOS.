# WorkOS — Desktop Productivity & Smart Workspace Orchestrator

**Latest Version:** `v1.0.0` · **[All Releases](https://github.com/dreadPaiertDavincci/WorkOS./releases)**

> This repository hosts **official direct executables only** (no archives, no source code).

---

## Direct Downloads (`v1.0.0`)

Self-contained single-file executables — **no .NET installation or extraction required**:

| Platform | Architecture | Download |
|---|---|---|
| **Windows (64-bit)** | `win-x64` | [WorkOS-v1.0.0-win-x64.exe](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.0/WorkOS-v1.0.0-win-x64.exe) |
| **Windows (32-bit)** | `win-x86` | [WorkOS-v1.0.0-win-x86.exe](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.0/WorkOS-v1.0.0-win-x86.exe) |
| **Linux** | `linux-x64` | [WorkOS-v1.0.0-linux-x64](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.0/WorkOS-v1.0.0-linux-x64) |
| **macOS (Intel)** | `osx-x64` | [WorkOS-v1.0.0-osx-x64](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.0/WorkOS-v1.0.0-osx-x64) |
| **macOS (Apple Silicon)** | `osx-arm64` | [WorkOS-v1.0.0-osx-arm64](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.0/WorkOS-v1.0.0-osx-arm64) |
| **Checksums** | `SHA-256` | [SHA256SUMS.txt](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.0/SHA256SUMS.txt) |

---

## SHA-256 Fingerprints (`v1.0.0`)

```text
897164619403c256ca1ffbdf7ea83485ed8a5e99c5e716dba95d95be5bc9cafb  WorkOS-v1.0.0-win-x64.exe
8e5a2c8db9bad3b1049f75abec9bb5f02accc2119b2a07ae398e51c30b6dd731  WorkOS-v1.0.0-linux-x64
abf34390a7c4c58ee9e8aa80b7b149e6771239b9ae874125e89a3392db1acb8f  WorkOS-v1.0.0-osx-x64
b32e76a08efabd44e1bf64dc1d52d9e856b570b1359c8f87be2b45cb56980c1b  WorkOS-v1.0.0-osx-arm64
```

**Verify on Windows (PowerShell):**
```powershell
Get-FileHash .\WorkOS-v1.0.0-win-x64.exe -Algorithm SHA256
```

**Verify on Linux / macOS:**
```bash
chmod +x ./WorkOS-v1.0.0-linux-x64
sha256sum -c SHA256SUMS.txt
```
