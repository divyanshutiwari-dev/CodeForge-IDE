<div align="center">
  <img src="./assets/codeforge-logo.svg" alt="CodeForge IDE Logo" width="88" height="88" />
  <h1>CodeForge IDE</h1>
  <p><strong>Local-First AI Software Engineering Workspace for Windows</strong></p>

  <p>
    <a href="https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest">
      <img src="https://img.shields.io/badge/Download-Windows%20x64%20(.exe)-f97316?style=for-the-badge&logo=windows" alt="Download for Windows x64" />
    </a>
    <img src="https://img.shields.io/badge/Version-v1.0.0-11131a?style=for-the-badge" alt="Version v1.0.0" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-11131a?style=for-the-badge" alt="Platform Windows 10/11 x64" />
  </p>

  <p>
    <a href="https://codeforgeide.vercel.app/">Official Website</a> ·
    <a href="https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest">Latest Release</a> ·
    <a href="./CHANGELOG.md">Changelog</a> ·
    <a href="./SECURITY.md">Security</a> ·
    <a href="./SUPPORT.md">Support</a>
  </p>
</div>

---

## Overview

**CodeForge IDE** is a local-first Windows desktop development environment combining a multi-tab Monaco code editor, integrated ConPTY terminal, Visual Git Manager, and an AI engineering orchestrator with encrypted local credential storage.

Your source code, SQLite project history, conversations, and API keys stay locally on your machine.

---

## Core Capabilities

- **AI-Assisted Software Engineering & Task Decomposition** — Analyzes engineering requests, breaks complex work into dependency-ordered subtasks, and executes tools with live progress tracking.
- **Intelligent Model Orchestration** — Supports Single-Model pinning, Auto routing, Favorites routing, and external AI Gateways (such as OmniRoute) with automatic failover on rate limits.
- **Inline Code Review & File Changes** — Inspect AI-proposed modifications directly inside the main Monaco editor with green additions, red removals, per-hunk Accept/Reject, undo/redo, and line-level comments.
- **Integrated Development Environment** — Multi-tab Monaco editor, File Explorer, Visual Git Manager (with branch commit graph), and integrated ConPTY terminal.
- **Project-Aware Context & MCP Integrations** — Workspace-scoped `.codeforge/memory.json` context and Model Context Protocol (MCP) tool integrations with explicit permission prompts.
- **Local-First Security** — API keys and MCP tokens are encrypted locally via Windows DPAPI (`safeStorage`) and never bundled or uploaded.

---

## Download & Installation (Windows x64)

1. Go to the **[Latest Release](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest)** page.
2. Download **`CodeForge-Setup-1.0.0-x64.exe`**.
3. Verify the SHA-256 checksum against [`CHECKSUMS.txt`](./CHECKSUMS.txt):
   ```powershell
   Get-FileHash .\CodeForge-Setup-1.0.0-x64.exe -Algorithm SHA256
   ```
4. Run the installer wizard, choose your preferred installation directory, and launch **CodeForge**.

---

## System Requirements

| Requirement | Minimum Specification |
|---|---|
| Operating System | Windows 10 (64-bit) or Windows 11 (64-bit) |
| Architecture | x64 (`x86_64`) |
| RAM | 8 GB (16 GB recommended for large workspaces) |
| Disk Space | 1.5 GB free disk space |

---

## Documentation & Links

- **Official Website:** https://codeforgeide.vercel.app/
- **Privacy Policy:** https://codeforgeide.vercel.app/privacy
- **Terms & Conditions:** https://codeforgeide.vercel.app/terms
- **Support & FAQ:** https://codeforgeide.vercel.app/support
- **Security & Checksums:** [`SECURITY.md`](./SECURITY.md) · [`CHECKSUMS.txt`](./CHECKSUMS.txt)
