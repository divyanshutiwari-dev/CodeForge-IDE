# Changelog

## v1.0-beta (2026-12-06)
- **CodeForge v1.0 beta** public Windows x64 release (`CodeForge-Setup-1.0.0-beta-x64.exe`).
- Unified AI execution engine with `requestId` correlation, live streaming, clean cancellation, and session/project isolation.
- Real-time Execution Plan tracking: stages transition only as actual tools/phases execute (no premature completion ticks; unexecuted stages marked `skipped`).
- Reliable Stop & sequential prompt queue execution (`Send Now` and automatic run after turn settles without stalling).
- 2-step Full Control permission gate (`Full Control (Session)` -> `Confirm Full Control`) with instant revocation re-prompting.
- Independent multi-pane ConPTY split terminals (`1`, `2C`, `2R`, `3`, `4`) and flexible docking (`Bot`, `Right`, `Left`, `Tab`) with click-to-focus and synchronized resizing.
- Suppressed spurious `+0 -0` zero-diff file entries and auto-dismissed the Turn Completion review bar after `Accept all` / `Reject all`.

## v1.0.0 (2026-12-01)
- Initial public Windows x64 release (`CodeForge-Setup-1.0.0-x64.exe`).
- Multi-tab Monaco editor, ConPTY terminal, and Visual Git Manager.
- AI Orchestrator with Single-Model, Auto, Favorites, and Gateway routing plus automatic failover.
- Dynamic task analysis, decomposition, and inline Monaco diff review with per-hunk Accept/Reject.
- Encrypted local credential storage via Windows DPAPI (`safeStorage`) and local SQLite persistence.
- First-launch "New on CodeForge" onboarding tour and Settings -> About website links.
