# Changelog

## v2.0-beta (2026-12-06)
- **CodeForge v2.0 beta** public Windows x64 release (`CodeForge-Setup-2.0.0-beta-x64.exe`).
- IPv4-first DNS resolution (`ipv4first`), `25s` network timeouts, single-request Gemini model discovery (`?pageSize=100`), and accurate connection-retry status banners.
- In-app update notification banner wired to `codeforge-admin` **Implement All** releases.
- Unified `OpenCode Terminal Agent (CLI)` extension with automatic `npm install -g opencode-ai` on fresh machines and one-click **Open in Terminal**.
- Independent multi-pane ConPTY split terminals (`1`, `2C`, `2R`, `3`, `4`) and `Bot / Right / Left / Tab` docking with copy/paste and `Ctrl+Click` browser links.
- High-contrast NSIS finish page (`Run CodeForge` readable on all Windows themes) and deferred startup background tasks.
- Real-time Execution Plan tracking, zero-diff `+0 -0` suppression, auto-dismiss on `Accept all` / `Reject all`, and reliable `Stop` + sequential prompt queue.

## v1.0.0 (2026-12-01)
- Initial public Windows x64 release (`CodeForge-Setup-1.0.0-x64.exe`).
- Multi-tab Monaco editor, ConPTY terminal, and Visual Git Manager.
- AI Orchestrator with Single-Model, Auto, Favorites, and Gateway routing plus automatic failover.
- Dynamic task analysis, decomposition, and inline Monaco diff review with per-hunk Accept/Reject.
- Encrypted local credential storage via Windows DPAPI (`safeStorage`) and local SQLite persistence.
- First-launch "New on CodeForge" onboarding tour and Settings -> About website links.
