# Changelog

All notable changes to `antigravity-stream-keepalive` are documented here.

## [2.1.0] - 2026-12-17
### Added
- Bilingual Skill distribution: default English Skill at repo root + full Chinese Skill bundle in `zh-CN/`.
- Full cross-platform command support (Windows PowerShell, macOS, and Linux) across recovery, artifact mirroring, proxy env launch, and DNS troubleshooting.
- `Key Constraints & Decisions` section in `progress_template.md` to prevent reasoning loss across model switches (e.g., Gemini ↔ Claude) and new sessions.
- `Model & Effort` tracking field in the disconnect incident log for accurate calibration.
- Fast-path recovery (Step 0): skip transcript log inspection when the chat tail already contains confirmed tool results.
- Section 5 in `references/recovery.md` for offloaded low-frequency edge rules (stale file conflicts, file watchers/HMR, minified single-line files, safe artifact mirroring).

### Changed
- Slimmed main `SKILL.md` by ~22% via progressive disclosure to minimize context footprint and instruction fatigue.
- Fixed rule contradiction between Section 1 and R2 regarding `research` subagent usage in Extreme mode.
- Clarified `write_file(Append: true)` scope (top-level sequential blocks only, clean newline boundary, EOF check only on disconnect recovery).
- Tightened subagent policy under this protocol to read-only `research` (no write subagents by default to prevent shared-workspace conflicts and restart drops).
- Shortened pre-tool narration to ≤ 25 words or `update_focus`.

## [2.0.2] - 2026-12-17
- Added `edit_file` duplicate-`Target` safety guard and unique skeleton stub rules.
- Added server-restart recovery rules for stopped subagents and background tasks.
- Added batch read-total caps (~1,500 lines Standard / ~600 lines Extreme).
- Made reasoning-level hints model-agnostic (supporting both Gemini and Claude).
- Corrected proxy troubleshooting guide (QUIC rule options, launch-from-same-shell env var flow, and community-experience disclaimer).

## [2.0.1] - 2026-12-17
- Added lossless workspace `.agent_design.md` mirroring (`0` LLM tokens) for cross-session design handoff.
- Added 4-point final acceptance gate and pipe exit-code masking protection.
- Added tiered `research` model selection (`flash` for routine mapping, `inherit` for deep tracing) with mandatory `file:line` verification.

## [2.0.0] - 2026-12-17
- Tailored specifically for Google Antigravity (`research` subagent, `Orchestrator`, `/goal`, `/compact`, `transcript.jsonl`, and `edit_file` combined-line limits).
- Added fault triage separating 429/quota exhaustion and sandbox errors from stream drops.
- Added `references/network_antigravity.md` for Clash/Mihomo/V2Ray troubleshooting.

## [1.0.0 - 1.2.0] - 2026-12-17
- Initial dual-mode keepalive protocol replacing viral `< 15s` / `≤ 60 lines` hard-cap rules with design-before-code, unconstrained Standard prose, milestone pauses, Git baseline tracking, and `.agent_progress.md` persistence.
