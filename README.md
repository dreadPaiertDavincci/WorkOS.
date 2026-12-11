# WorkOS — Desktop Productivity & Smart Workspace Orchestrator

**WorkOS** is a fast, cross-platform desktop productivity suite with smart workspaces, live window orchestration, global app shortcuts, focus timer, daily goals, quick notes, and an interactive floating desktop widget.

> This repository hosts **official binary releases only** (no source code).

---

## Downloads

Download the latest self-contained package for your operating system from the **[Releases](../../releases)** page — **no .NET installation required**:

| Platform | Architecture | Package |
|---|---|---|
| **Windows** | `x64` | `WorkOS-v*-win-x64.zip` |
| **Linux** | `x64` | `WorkOS-v*-linux-x64.tar.gz` |
| **macOS (Intel)** | `x64` | `WorkOS-v*-osx-x64.tar.gz` |
| **macOS (Apple Silicon)** | `arm64` | `WorkOS-v*-osx-arm64.tar.gz` |

---

## Verify Checksums (`SHA-256`)

Every release includes a `SHA256SUMS.txt` fingerprint file.

**Windows (PowerShell):**
```powershell
Get-FileHash .\WorkOS-v1.0.0-win-x64.zip -Algorithm SHA256
```

**Linux / macOS:**
```bash
sha256sum -c SHA256SUMS.txt
```

---

## Key Features

- **Smart Workspaces**: Group and reorder your apps per workspace (`Coding`, `Study`, `Research`, `Design`) and launch/manage them effortlessly.
- **Global Desktop Shortcuts**: Visual On-Screen Keyboard in Settings for assigning shortcuts to workspace apps and any currently running desktop app.
- **Floating Desktop Widget**: Side Drawer, Slim Sidebar, Top Bar, and Bottom Bar modes with live system stats, focus timer, quick app switching, and a dedicated **Daily Goals** pop-out widget.
- **Bilingual & Themeable**: Full English (LTR) & Arabic (RTL) support with customizable Light/Dark templates and accent colors.
