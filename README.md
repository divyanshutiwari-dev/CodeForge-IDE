<div align="center">

<img src="./assets/codeforge-hero.svg" alt="CodeForge AI Orchestration & Multi-Provider Routing" width="100%" />

# CodeForge IDE

### **Local-First AI Software Engineering Workspace for Windows**

[![Latest Beta](https://img.shields.io/badge/beta-CodeForge%20v1.0%20beta-f97316?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/tag/v1.0-beta)
[![Stable](https://img.shields.io/badge/stable-v1.0.0-3b82f6?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1a1b1e?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/tag/v1.0-beta)
[![Privacy](https://img.shields.io/badge/API%20Keys-Local%20DPAPI%20Only-22c55e?style=for-the-badge)](./SECURITY.md)
[![Website](https://img.shields.io/badge/Official%20Site-codeforgeide.vercel.app-f97316?style=for-the-badge)](https://codeforgeide.vercel.app/)

[**Download CodeForge v1.0 beta (`CodeForge-Setup-1.0.0-beta-x64.exe`)**](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v1.0-beta/CodeForge-Setup-1.0.0-beta-x64.exe) · [**All Releases**](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases) · [**Official Website**](https://codeforgeide.vercel.app/) · [**Support**](./SUPPORT.md) · [**Security**](./SECURITY.md)

</div>

---

## What's New in CodeForge v1.0 beta

CodeForge **v1.0 beta** upgrades the AI execution engine, permission safety gates, terminal workspace, and diff review experience:

- **Unified Authoritative AI Execution Engine**: Deterministic request lifecycle with `requestId` correlation, live streaming, clean cancellation, and strict per-project/per-session isolation.
- **Real-Time Execution Plan**: Honest, step-by-step live progress (`Analyzing Request` → `Inspecting` → `Applying Fix` → `Verifying`) updated only as tools and phases actually run—zero premature completion ticks.
- **Reliable Stop & Sequential Prompt Queue**: Instant request abortion (`Stop`) and non-blocking sequential prompt queue execution (`Send Now` or automatic run when the active turn settles).
- **Favorites Auto Round-Robin & Failover**: Star your verified working models and rotate cleanly across turns with automatic cooldowns, rate-limit handling, and zero silent provider substitution.
- **2-Step Full Control & Revocation Gate**: Grant session-level or workspace-level Full Control through an explicit 2-step confirmation, and revoke anytime to immediately restore per-action approval prompts.
- **Independent Multi-Pane Split Terminals**: Run multiple independent PowerShell / Git Bash ConPTY sessions in `1`, `2C` (2 columns), `2R` (2 rows), `3`, or `4` panes, and dock them in `Bot`, `Right`, `Left`, or `Tab` (editor area) with click-to-focus.
- **Clean Diff Review & Accept/Reject Flow**: Suppresses zero-diff `+0 -0` noise when no files changed, and automatically clears the review summary bar after `Accept all` or `Reject all`.

---

## Core Capabilities

### 1. Multi-Provider AI Gateway & Smart Routing
Connect your own keys directly—no CodeForge cloud proxy required:
- **Supported Providers**: Google Gemini, NVIDIA NIM, Anthropic Claude, OpenAI, OpenRouter, and local **Ollama** models.
- **Routing Modes**:
  - **Pinned Model**: Lock a specific model for deterministic behavior.
  - **Favorites Auto (Round-Robin)**: Automatically rotates across your starred working models while preserving conversation context.
  - **Free & Working Filter**: Quickly filter, test, and star verified free-tier models.
- **Zero Credential Mixing**: Direct provider keys and gateway keys remain strictly isolated.

### 2. Safe Agentic Coding (`Plan` / `Normal` / `Full Control`)
| Mode | Behavior |
| --- | --- |
| **Plan Mode** | Read-only codebase inspection, architecture analysis, and step-by-step implementation planning before touching any file. |
| **Normal (Prompting)** | Every file write, edit, or terminal command requests explicit user approval (`Allow once`, `Always allow`, `Deny`). |
| **Full Control (2-Step)** | Requires 2-step safety confirmation (`Full Control (Session)` → `Confirm Full Control`) for autonomous workspace edits & test runs; sensitive paths & secrets remain protected, and revoking restores prompting immediately. |

### 3. Professional Editor, Diff Review & Time Machine
- **Monaco Editor**: Full TypeScript, JavaScript, Python, JSON, CSS, and HTML editing with IntelliSense, multi-tab workspace, and Prettier formatting.
- **Inline Diff Review**: Side-by-side and inline diff viewer with `+additions` / `-deletions`, per-file Accept/Reject, and one-click **Accept all** / **Reject all**.
- **Visual Git & Workspace Checkpoints**: Interactive branch switching, staging, commit history, and turn-level rollback checkpoints.

### 4. Independent Split ConPTY Terminals
- **Layouts**: Switch between `1` (single), `2C` (2 vertical columns), `2R` (2 horizontal rows), `3` (3 columns), and `4` (2×2 grid).
- **Docking**: Dock the terminal at `Bot`, `Right`, `Left`, or `Tab` (main editor area) without killing running processes.
- **True Independence**: Each pane runs its own isolated ConPTY shell in your active workspace directory with click-to-focus and automatic resize synchronization.

### 5. MCP & Skills Extensibility
- Connect external **Model Context Protocol (MCP)** servers and workspace **Skills** with configurable read/write access controls and Plan Mode enforcement.

---

## Quick Start Guide

1. **Install CodeForge**: Download **[`CodeForge-Setup-1.0.0-beta-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v1.0-beta/CodeForge-Setup-1.0.0-beta-x64.exe)** and run the Windows x64 installer.
2. **Connect a Provider**: Open **Settings → AI Providers**, paste your API key (Gemini, NVIDIA NIM, Anthropic, OpenAI, OpenRouter) or connect local **Ollama**. Keys are encrypted locally via Windows DPAPI.
3. **Open a Project**: Select any local folder or Git repository to launch the workspace.
4. **Pick Your AI Mode**:
   - Star 2–3 working models and select **Favorites Auto** (or pin any model directly).
   - Start in **Plan** mode to explore safely, or **Normal / Full Control** to implement fixes and run tests.
5. **Review & Accept**: Inspect modified files inline in Diff Review and click **Accept all** or **Reject all**.

---

## Architecture & Security Boundary

<p align="center">
  <img src="./assets/codeforge-architecture.svg" alt="CodeForge Sandboxed Electron & Local Vault Architecture" width="100%" />
</p>

CodeForge separates UI rendering, privileged system operations, and credential storage:
- **Sandboxed Renderer** (`contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict CSP).
- **Allowlisted Preload Bridge** (`contextBridge` with `senderFrame` validation & workspace path containment).
- **Local-First Persistence** (`node:sqlite` WAL database + Windows DPAPI `safeStorage` for user API keys—zero cloud key upload).

---

## Interactive Routing & Failover Flow

```mermaid
flowchart LR
    U[Developer Prompt] --> M{Execution Mode}
    M -->|Plan Mode| R[Read-Only Analysis]
    M -->|Normal / Full Control| G[Unified AI Gateway & Orchestrator]
    G --> P1[Gemini / NVIDIA / Anthropic / OpenAI / OpenRouter]
    G --> P2[Ollama Local Models]
    P1 -->|Rate Limit or Outage| F[Auto-Failover & Cooldown]
    F --> P1
    G -->|Tool Call| T{2-Step Permission Gate}
    T -->|Approved| W[Workspace-Contained FS / ConPTY]
    T -->|Denied| X[Cancelled Safely]
```

---

## Feature & Privacy Comparison

<p align="center">
  <img src="./assets/codeforge-comparison.svg" alt="CodeForge vs Cloud-Only AI IDEs vs Basic Editors" width="100%" />
</p>

---

## Download & Verify (Windows x64)

| Release | Installer | SHA-256 |
| --- | --- | --- |
| **CodeForge v1.0 beta** *(Recommended)* | [`CodeForge-Setup-1.0.0-beta-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v1.0-beta/CodeForge-Setup-1.0.0-beta-x64.exe) | `ed397337a15b64f1c406447ef4a81f6907e425e38bc11bf0d9a749342eab02d8` |
| **CodeForge v1.0.0** *(Initial Release)* | [`CodeForge-Setup-1.0.0-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v1.0.0/CodeForge-Setup-1.0.0-x64.exe) | `5ad05f39369678699f21ba613b48739dd19c055874e44cb3c7b6935318579490` |

Verify the downloaded installer checksum in PowerShell:
```powershell
Get-FileHash .\CodeForge-Setup-1.0.0-beta-x64.exe -Algorithm SHA256
```

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Architecture** | `x64` | `x64` |
| **RAM** | 8 GB | 16 GB+ |
| **Storage** | 1.5 GB free disk space | 4 GB+ SSD |

---

## Documentation & Policies

- **[Official Website](https://codeforgeide.vercel.app/)** — Interactive architecture & product overview
- **[Changelog](./CHANGELOG.md)** — Release history and updates
- **[Security Policy](./SECURITY.md)** — Credential encryption, data minimization, and vulnerability reporting
- **[Support Guide](./SUPPORT.md)** — Troubleshooting and help resources
- **[Checksums](./CHECKSUMS.txt)** — Verified SHA-256 hashes for official release binaries
