# AgentiisOS — Releases

Official installers for **AgentiisOS**, the desktop app of [agentiis.com](https://agentiis.com).

## Download

**Always download from [agentiis.com/download](https://agentiis.com/download)** — the site
links the latest release and shows the SHA-256 checksum to verify your file.

Each release here ships:

| File | Purpose |
|---|---|
| `AgentiisOS_<version>_x64-setup.exe` | Windows 10/11 (64-bit) installer |
| `SHA256SUMS.txt` | Checksums to verify the download |

To verify on Windows (PowerShell):

```powershell
Get-FileHash .\AgentiisOS_*_x64-setup.exe -Algorithm SHA256
```

The result must match the line in `SHA256SUMS.txt` and the checksum on the download page.

## About this repository

This repository hosts **compiled release artifacts only** — AgentiisOS is proprietary
software and its source code is not published here. The license shipped inside the
installer governs its use.

Support and contact: [agentiis.com](https://agentiis.com)
