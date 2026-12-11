<p align="center">
  <img src="assets/workos-logo.png" alt="WorkOS Logo" width="96" />
</p>

<h1 align="center">WorkOS — Desktop Productivity & Smart Workspace Orchestrator</h1>

<p align="center">
  <strong>Latest Version:</strong> <code>v1.0.4</code> · <a href="https://github.com/dreadPaiertDavincci/WorkOS./releases">All Releases</a>
</p>

> This repository hosts **official direct executables only** (no archives, no source code).

---

## Direct Downloads (`v1.0.4`)

Self-contained single-file executables — **no .NET installation or extraction required**:

| Platform | Architecture | Download |
|---|---|---|
| **Windows (64-bit)** | `win-x64` | [WorkOS-v1.0.4-win-x64.exe](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.4/WorkOS-v1.0.4-win-x64.exe) |
| **Windows (32-bit)** | `win-x86` | [WorkOS-v1.0.4-win-x86.exe](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.4/WorkOS-v1.0.4-win-x86.exe) |
| **Linux** | `linux-x64` | [WorkOS-v1.0.4-linux-x64](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.4/WorkOS-v1.0.4-linux-x64) |
| **macOS (Intel)** | `osx-x64` | [WorkOS-v1.0.4-osx-x64](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.4/WorkOS-v1.0.4-osx-x64) |
| **macOS (Apple Silicon)** | `osx-arm64` | [WorkOS-v1.0.4-osx-arm64](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.4/WorkOS-v1.0.4-osx-arm64) |
| **Checksums** | `SHA-256` | [SHA256SUMS.txt](https://github.com/dreadPaiertDavincci/WorkOS./releases/download/v1.0.4/SHA256SUMS.txt) |

---

## How to Download & Run (خطوات التحميل والتشغيل)

### Windows (`win-x64` / `win-x86`)
1. Download `WorkOS-v1.0.4-win-x64.exe` (or `win-x86` for 32-bit Windows) from the table above or from **[Releases](https://github.com/dreadPaiertDavincci/WorkOS./releases)**.
2. *(Recommended)* Move the  into a dedicated folder such as `C:\WorkOS\` so your local settings & database (`workos.db`) stay organized in one place.
3. Double-click the  to launch WorkOS immediately.

### Linux (`linux-x64`)
1. Download `WorkOS-v1.0.4-linux-x64` into a dedicated folder (e.g. `~/WorkOS/`).
2. Make it executable and run:
   ```bash
   chmod +x ./WorkOS-v1.0.4-linux-x64
   ./WorkOS-v1.0.4-linux-x64
   ```

### macOS (`osx-arm64` Apple Silicon / `osx-x64` Intel)
1. Download the matching binary into a dedicated folder (e.g. `~/Applications/WorkOS/`).
2. Make it executable and run:
   ```bash
   chmod +x ./WorkOS-v1.0.4-osx-arm64
   ./WorkOS-v1.0.4-osx-arm64
   ```

---

## SHA-256 Fingerprints (`v1.0.4`)

```text
cbfcccd2772b772b31ab7ffd5e522421dcf9d6c68b2c4e0a7902184ee427de6f  WorkOS-v1.0.4-linux-x64
f218616741e284f867c058ef84cf872cd24f1c1623f869d4fa1e7e0a2e932b91  WorkOS-v1.0.4-osx-arm64
fac839373437873e64f91f506bee68f51865c1012e25bcc9f710bcd887a74581  WorkOS-v1.0.4-osx-x64
a28b5b23faa338bcdd90bac28626ad1b070e271c3c35947ab6de0b856cb1f825  WorkOS-v1.0.4-win-x64.exe
70ba00851eab47eb0b3d52205bf8add90f3815942e17012edf5db5e258519e2f  WorkOS-v1.0.4-win-x86.exe
```

**Verify on Windows (PowerShell):**
```powershell
Get-FileHash .\WorkOS-v1.0.4-win-x64.exe -Algorithm SHA256
```

**Verify on Linux / macOS:**
```bash
chmod +x ./WorkOS-v1.0.4-linux-x64
sha256sum -c SHA256SUMS.txt
```
