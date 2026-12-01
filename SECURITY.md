# Security & Verification

## Verifying Your Installer
Every official CodeForge IDE release publishes its SHA-256 checksum in [`CHECKSUMS.txt`](./CHECKSUMS.txt).

```powershell
Get-FileHash .\CodeForge-Setup-1.0.0-x64.exe -Algorithm SHA256
```

Compare the output against the hash recorded in `CHECKSUMS.txt` for the corresponding release tag before running the installer.

## Local-First Privacy
- User source code, conversations, terminal history, and SQLite databases remain on your machine.
- Provider API keys and MCP credentials are encrypted via Windows DPAPI (`safeStorage`).
- Official updates require explicit user approval before installation and preserve `%APPDATA%\CodeForge` user data.

## Reporting a Vulnerability
Please report security issues privately via `divyanshu2819@gmail.com` or https://codeforgeide.vercel.app/support.
