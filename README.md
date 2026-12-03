<div align="center">

<img src="./assets/codeforge-hero.svg" alt="CodeForge AI Orchestration & Multi-Provider Routing" width="100%" />

# CodeForge IDE

**Local-First AI Coding Workspace for Windows**

[![Version](https://img.shields.io/badge/version-1.0.0-f97316?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1a1b1e?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest)
[![Privacy](https://img.shields.io/badge/API%20Keys-Local%20DPAPI%20Only-22c55e?style=for-the-badge)](./SECURITY.md)
[![Website](https://img.shields.io/badge/Official%20Site-codeforgeide.vercel.app-f97316?style=for-the-badge)](https://codeforgeide.vercel.app/)

[**Download Windows Installer (`CodeForge-Setup-1.0.0-x64.exe`)**](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest/download/CodeForge-Setup-1.0.0-x64.exe) · [**Official Website**](https://codeforgeide.vercel.app/) · [**Support**](./SUPPORT.md) · [**Security**](./SECURITY.md)

</div>

---

## Architecture & Security Boundary

<p align="center">
  <img src="./assets/codeforge-architecture.svg" alt="CodeForge Sandboxed Electron & Local Vault Architecture" width="100%" />
</p>

CodeForge separates UI rendering, privileged system operations, and credential storage:
- **Sandboxed Renderer** (`contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict CSP).
- **Allowlisted Preload Bridge** (`contextBridge` with `senderFrame` validation & workspace path containment).
- **Local-First Persistence** (`node:sqlite` WAL database + Windows DPAPI `safeStorage` for user API keys).

---

## Interactive Routing & Failover Flow

```mermaid
flowchart LR
    U[Developer Prompt] --> M{Execution Mode}
    M -->|Plan Mode| R[Read-Only Analysis]
    M -->|Full Control| G[AI Gateway & Orchestrator]
    G --> P1[Anthropic / Gemini / OpenRouter]
    G --> P2[Ollama Local Models]
    P1 -->|Rate Limit or Outage| F[Auto-Failover & Cooldown]
    F --> P1
    G -->|Tool Call| T{User Approval Gate}
    T -->|Approved| W[Workspace-Contained FS / ConPTY]
    T -->|Denied| X[Cancelled Safely]
```

---

## Feature & Privacy Comparison

<p align="center">
  <img src="./assets/codeforge-comparison.svg" alt="CodeForge vs Cloud-Only AI IDEs vs Basic Editors" width="100%" />
</p>

<details>
<summary><strong>Explore Core Capabilities (Click to expand)</strong></summary>

- **Monaco Editor & Inline Diff Review**: Full TypeScript/JS/Python editing with side-by-side diffs and Prettier formatting.
- **Integrated ConPTY Terminal**: Multi-tab PowerShell / Git Bash terminal (`@xterm/xterm` + `node-pty`) with timeout & stop controls.
- **Visual Git & Time Machine**: Interactive commit graph, staging, branch switching, and workspace checkpoints.
- **MCP & Skills Engine**: Model Context Protocol tool bridge with read/write access levels and Plan Mode enforcement.
- **Zero Cloud Key Upload**: API keys are encrypted on-device with Windows DPAPI and never transmitted to CodeForge servers.

</details>

---

## Download & Verify (Windows x64)

1. Download **[`CodeForge-Setup-1.0.0-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest/download/CodeForge-Setup-1.0.0-x64.exe)** from [Releases](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/latest) or via **[codeforgeide.vercel.app](https://codeforgeide.vercel.app/)**.
2. Verify the SHA-256 checksum against [`CHECKSUMS.txt`](./CHECKSUMS.txt):
   ```powershell
   Get-FileHash .\CodeForge-Setup-1.0.0-x64.exe -Algorithm SHA256
   ```
   Expected SHA-256 (`v1.0.0`):
   ```text
   5ad05f39369678699f21ba613b48739dd19c055874e44cb3c7b6935318579490
   ```

## System Requirements

| Requirement | Minimum |
|---|---|
| **OS** | Windows 10 / Windows 11 (64-bit) |
| **Architecture** | `x64` |
| **RAM** | 8 GB (16 GB recommended) |
| **Storage** | 1.5 GB free disk space |

---

## Documentation & Policies

- **[Official Website](https://codeforgeide.vercel.app/)** — Interactive architecture & product overview
- **[Changelog](./CHANGELOG.md)** — Release history and updates
- **[Security Policy](./SECURITY.md)** — Credential encryption, data minimization, and vulnerability reporting
- **[Support Guide](./SUPPORT.md)** — Troubleshooting and help resources
- **[Checksums](./CHECKSUMS.txt)** — Verified SHA-256 hashes for official release binaries
