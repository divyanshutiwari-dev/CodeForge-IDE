<div align="center">

# CodeForge

**Local-First AI Coding Workspace for Windows**

[![Version](https://img.shields.io/badge/version-1.0.0-f97316?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1a1b1e?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest)
[![Privacy](https://img.shields.io/badge/API%20Keys-Local%20DPAPI%20Only-22c55e?style=for-the-badge)](./SECURITY.md)

[**Download Windows Installer (`CodeForge-Setup-1.0.0-x64.exe`)**](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest/download/CodeForge-Setup-1.0.0-x64.exe) · [**Official Website**](https://codeforge-desktop.vercel.app) · [**Support**](./SUPPORT.md) · [**Security**](./SECURITY.md)

</div>

---

## Why CodeForge?

CodeForge is a high-speed, local-first AI coding IDE built for Windows developers who want full control over their code, models, and credentials:

- **Multi-Provider AI & Auto-Failover** — Connect OpenCode, Anthropic, Google Gemini, OpenRouter, Ollama, or custom gateways with automatic model failover and Plan Mode (read-only analysis) vs. Full Control.
- **Monaco Editor & Visual Diffs** — Full IDE editing, inline diff review, and workspace search/file tree.
- **Integrated ConPTY Terminal** — Multi-tab PowerShell / Git Bash terminal with live dev-server detection.
- **Visual Git & Time Machine** — Inspect commits, branches, diffs, and workspace checkpoints.
- **MCP & Skills Support** — Connect Model Context Protocol tools with per-tool read/write permission enforcement.
- **Privacy-First by Design** — Your API keys are encrypted locally using Windows DPAPI (`safeStorage`), and your source code, prompts, conversations, and local SQLite database never leave your device unless you explicitly send a prompt to your chosen AI provider.

---

## Download & Verify (Windows x64)

1. Download **[`CodeForge-Setup-1.0.0-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest/download/CodeForge-Setup-1.0.0-x64.exe)** from [Releases](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest).
2. Verify the SHA-256 checksum against [`CHECKSUMS.txt`](./CHECKSUMS.txt):
   ```powershell
   Get-FileHash .\CodeForge-Setup-1.0.0-x64.exe -Algorithm SHA256
   ```
   Expected SHA-256 (`v1.0.0`):
   ```text
   5ad05f39369678699f21ba613b48739dd19c055874e44cb3c7b6935318579490
   ```
3. Run the installer and optionally sign in with Google to personalize your workspace.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **OS** | Windows 10 / Windows 11 (64-bit) |
| **Architecture** | `x64` |
| **RAM** | 8 GB (16 GB recommended) |
| **Storage** | 1.5 GB free disk space |

---

## Documentation & Policies

- **[Changelog](./CHANGELOG.md)** — Release history and updates
- **[Security Policy](./SECURITY.md)** — Credential encryption, data minimization, and vulnerability reporting
- **[Support Guide](./SUPPORT.md)** — Troubleshooting and help resources
- **[Checksums](./CHECKSUMS.txt)** — Verified SHA-256 hashes for official release binaries
