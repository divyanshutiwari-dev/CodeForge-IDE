<div align="center">

<img src="./assets/codeforge-hero.svg" alt="CodeForge AI Orchestration & Multi-Provider Routing" width="100%" />

# CodeForge IDE

### **Local-First AI Software Engineering Workspace for Windows**

[![Latest Beta](https://img.shields.io/badge/beta-CodeForge%20v2.0%20beta-f97316?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/tag/v2.0-beta)
[![Stable](https://img.shields.io/badge/stable-v1.0.0-3b82f6?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1a1b1e?style=for-the-badge)](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/tag/v2.0-beta)
[![Privacy](https://img.shields.io/badge/API%20Keys-Local%20DPAPI%20Only-22c55e?style=for-the-badge)](./SECURITY.md)
[![Website](https://img.shields.io/badge/Official%20Site-codeforgeide.vercel.app-f97316?style=for-the-badge)](https://codeforgeide.vercel.app/)

[**Download CodeForge v2.0 beta (`CodeForge-Setup-2.0.0-beta-x64.exe`)**](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v2.0-beta/CodeForge-Setup-2.0.0-beta-x64.exe) · [**All Releases**](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases) · [**Official Website**](https://codeforgeide.vercel.app/) · [**Support**](./SUPPORT.md) · [**Security**](./SECURITY.md)

</div>

---

## What's New in CodeForge v2.0 beta

CodeForge **v2.0 beta** upgrades the AI execution engine, universal networking, terminal workspace, extension installer, and in-app update pipeline:

- **Universal Networking & Gemini Discovery**: IPv4-first DNS resolution (`ipv4first`) prevents 10s ISP IPv6 stalls, single-request Gemini model discovery (`?pageSize=100`), and accurate connection-retry banners.
- **In-App Update Notifications**: Automatic update banner inside CodeForge Desktop whenever a new release is activated via **Implement All** in the Admin Console.
- **Unified OpenCode Terminal Agent (CLI)**: Single consolidated Marketplace entry that automatically installs `opencode-ai` on fresh machines and launches `opencode` in one click.
- **Real-Time Execution Plan**: Honest, step-by-step live progress (`Analyzing Request` → `Inspecting` → `Applying Fix` → `Verifying`) updated only as tools and phases actually run.
- **Independent Multi-Pane Split Terminals**: Isolated ConPTY panes (`1`, `2C`, `2R`, `3`, `4`) and `Bot / Right / Left / Tab` docking with `Ctrl+C` / `Ctrl+Shift+C` / `Ctrl+V` copy-paste, right-click copy/paste, and `Ctrl+Click` browser links.
- **Installer & First-Launch Polish**: High-contrast NSIS finish page (`Run CodeForge` readable on all Windows 10/11 themes) and non-blocking startup.
- **Clean Diff Review & Reliable Stop/Queue**: Suppresses `+0 -0` zero-diff noise, dismisses the review bar after `Accept all` / `Reject all`, and ensures instant `Stop` + sequential prompt queue execution.

---

## Core Capabilities

### 1. Multi-Provider AI Gateway & Smart Routing
Connect your own keys directly—no CodeForge cloud proxy required:
- **Supported Providers**: Google Gemini, NVIDIA NIM, Anthropic Claude, OpenAI, OpenRouter, and local **Ollama** models.
- **Routing Modes**: **Pinned Model**, **Favorites Auto (Round-Robin)**, and **Free & Working Filter**.
- **Zero Credential Mixing**: Direct provider keys and gateway keys remain strictly isolated.

### 2. Safe Agentic Coding (`Plan` / `Normal` / `Full Control`)
| Mode | Behavior |
| --- | --- |
| **Plan Mode** | Read-only codebase inspection, architecture analysis, and step-by-step planning before touching any file. |
| **Normal (Prompting)** | Every file write, edit, or terminal command requests explicit user approval (`Allow once`, `Always allow`, `Deny`). |
| **Full Control (2-Step)** | Requires 2-step safety confirmation (`Full Control (Session)` → `Confirm Full Control`) for autonomous workspace edits & test runs; revoking restores prompting immediately. |

### 3. Professional Editor, Diff Review & Time Machine
- **Monaco Editor** with IntelliSense, multi-tab workspace, and Prettier formatting.
- **Inline Diff Review** with `+additions` / `-deletions` and one-click **Accept all** / **Reject all**.
- **Visual Git & Workspace Checkpoints** for branch switching, staging, and turn-level rollback.

### 4. Independent Split ConPTY Terminals
- **Layouts**: `1`, `2C` (2 vertical columns), `2R` (2 horizontal rows), `3`, and `4` (2×2 grid) with `Bot`, `Right`, `Left`, or `Tab` docking.
- **Productivity**: Copy/paste (`Ctrl+C` on selection, `Ctrl+V`, right-click) and `Ctrl+Click` to open `http://` / `https://` links in your browser.

---

## Quick Start Guide

1. **Install CodeForge**: Download **[`CodeForge-Setup-2.0.0-beta-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v2.0-beta/CodeForge-Setup-2.0.0-beta-x64.exe)** and run the Windows x64 installer.
2. **Connect a Provider**: Open **Settings → AI Providers**, paste your API key (Gemini, NVIDIA NIM, Anthropic, OpenAI, OpenRouter) or connect local **Ollama**. Keys are encrypted locally via Windows DPAPI.
3. **Open a Project**: Select any local folder or Git repository to launch the workspace.

---

## Download & Verify (Windows x64)

| Release | Installer | SHA-256 |
| --- | --- | --- |
| **CodeForge v2.0 beta** *(Recommended)* | [`CodeForge-Setup-2.0.0-beta-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v2.0-beta/CodeForge-Setup-2.0.0-beta-x64.exe) | `6079b1a74ed08b530e5306ba3712c448a62de61286c676d0d9844ec47fd31fda` |
| **CodeForge v1.0.0** *(Initial Release)* | [`CodeForge-Setup-1.0.0-x64.exe`](https://github.com/divyanshutiwari-dev/CodeForge-IDE/releases/download/v1.0.0/CodeForge-Setup-1.0.0-x64.exe) | `5ad05f39369678699f21ba613b48739dd19c055874e44cb3c7b6935318579490` |

Verify the downloaded installer checksum in PowerShell:
```powershell
Get-FileHash .\CodeForge-Setup-2.0.0-beta-x64.exe -Algorithm SHA256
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
