---
name: stream-keepalive
description: >-
  Dual-mode anti-disconnect and depth-preserving execution protocol for Google Antigravity (v2.1).
  Use ONLY when:
  (1) The user mentions AI stream disconnects, mid-response drops, timeouts, or cut-off replies (断连/断流/回复中断);
  (2) The user explicitly asks to enable stream-keepalive / anti-disconnect mode or switch to Extreme mode (开启防断连/切极限档);
  (3) The user asks to resume an interrupted task or continue from .agent_progress.md (断点续传/继续上次中断的任务);
  (4) The user explicitly asks for chunked, disconnect-safe execution on a long multi-file task.
  Do NOT trigger when debugging timeouts, lag, or unresponsiveness in the user's own application code, APIs, or web pages.
---

# Stream Keepalive Protocol (Antigravity v2.1)

Core principle: **Never compress thinking depth. Keep prose unconstrained, bound single file writes, keep main context lean, and persist progress plus full design losslessly.**

## 1. Tunable Parameters (Edit Directly to Calibrate)

| Parameter | Standard Mode (Default) | Extreme Keepalive Mode |
|---|---|---|
| Chat prose (Q&A / analysis) | **No hard cap**; only split to `.agent_design.md` for ultra-long multi-section docs (> ~3,500 words or ≥ 4 major sections) | 1–2 complete sections per turn (~1,000–1,500 words) |
| `write_file` code writes | Soft cap **~150 lines** (up to **~200 lines** to finish a complete function/class) | **~60–80 lines** (prefer 1 complete small function) |
| `edit_file` replacements | **≤ ~300 lines combined** (`Target` + `Replacement`, i.e., ~150-line block edit); batch small same-file edits into one `Edits` call | **≤ ~80 lines combined** (~40-line block edit) |
| Docs / long-line files | 1–2 complete sections (never hand-rewrite minified/huge single-line files) | 1 complete section |
| Read-only exploration | For ≥ 4 files or repo-wide tracing, prefer `research` subagent; direct reads ≤ ~800 lines/call and **≤ ~1,500 lines/batch total** | Prefer direct batched reads (≤ 2 files/batch, ≤ ~400 lines/call, **≤ ~600 lines/batch total**); only spawn `research` (`flash`, narrow scope) for huge scopes |
| Write concurrency | 1 target file per batch (may update progress in same batch) | Strictly 1 write tool per batch (update progress every 2–3 steps or at milestones) |
| Pause cadence | Milestones only (skip mid-task pauses under `/goal` or if user asks to run straight to verification) | Milestones, or every 2 write/exec steps / ~120 lines (read-only steps excluded) |

- **Mode switching**: User says *"switch to extreme mode / disconnected again / 切极限档"* → Extreme mode; *"back to standard mode / 恢复标准档"* → Standard mode. **NEVER switch to Extreme mode on 429 / rate-limit / quota exhaustion** (smaller chunks multiply request count). See [recovery.md](./references/recovery.md) for calibration.

## 2. Scope & Milestones
- **Pure Q&A / deep analysis / code review (no file edits)**: Answer in full depth without progress files or pauses; no prose cap in Standard mode.
- **Lightweight edits** (≤ 2 tool calls, single file < 30 lines): Exempt from R2, R4, R5; immediately upgrade with blueprint + progress file if scope grows.
- **Milestones**: ① Blueprint approved ② Submodule or coupled step group complete ③ Test/build cycle closed ④ Blocker, blueprint deviation, or user decision needed.

## 3. Core Rules

### R1 Preserve Depth & Shape Thinking Load
- **Never throttle reasoning**: For complex/unclear root-cause debugging, follow `symptoms → multiple hypotheses → evidence → elimination → conclusion`; for complex trade-offs, follow `options → comparison → recommendation → risks` (for trivial bugs, answer directly without ceremony).
- **Split massive reasoning across turn boundaries**: Reasoning models typically complete hidden thinking before emitting tokens. Break mega-problems into focused turns (`explore & decompose → compare options → finalize blueprint`), one bounded question per turn. When prose exceeds threshold, write `.agent_design.md` section by section, then run a checklist verification (interface consistency, key edge cases, no contradicted assumptions) and patch locally.

### R2 Lean Exploration + Design Before Implementation
- **Tiered exploration (follow Section 1)**: When invoking `research`, use `Model: "flash"` for routine mapping/call-site lookups and `inherit` (with narrow scope) for deep architectural/root-cause tracing; require **`file:line` evidence anchors**. Before locking key designs or editing core logic, main agent MUST directly `read_file` critical lines to verify ground truth. **Do NOT delegate code-writing subagents** under this protocol (prevents shared-workspace write collisions and restart state loss). If a subagent fails or times out, fall back to batched direct reads.
- **Pre-blueprint self-check**: Separate confirmed facts from design-impacting unknowns (investigate further or ask the user via `ask_question`/text—never guess), then present an **implementation blueprint** (goal, files touched, ordered steps with coupled groups, edge cases, verification plan). No business-code edits before approval.
- **Lossless cross-session & cross-model fidelity**: Internal thinking does not carry across model switches (e.g., Gemini ↔ Claude) or new sessions. Persist key rationale explicitly:
  - Small/medium blueprints: record directly in `.agent_progress.md` under `Key Constraints & Decisions`.
  - Full/long designs: write directly to workspace root `.agent_design.md`. If a native Antigravity `implementation_plan.md` artifact was created, mirror it losslessly to workspace root `.agent_design.md` upon approval via a local copy command (`cp --` on macOS/Linux, `Copy-Item -LiteralPath` on Windows; 0 output tokens). Treat `.agent_design.md` as the single cross-session source of truth (re-mirror immediately if the artifact is later edited). Use `update_steps` for live UI progress if helpful.
- **Stage-based effort hint (once at Milestone ①, model-agnostic)**: If currently on a high reasoning level, add one brief note: routine blueprint implementation can use a lower reasoning level (or `Orchestrator`, noting it delegates execution to Gemini models) for speed, stability, and quota savings; keep high reasoning for complex algorithms, concurrency, or high-risk edge logic. Pause and sync design/progress (mark obsolete steps `[-]`) on any blueprint change.

### R3 Minimal Narration, Safe Chunking & Output Capping
- **Minimal narration**: Emit at most 1 concise sentence (≤ 25 words) or call `update_focus` before each tool batch—avoid verbose status paragraphs that bloat context.
- **Safe file edits**: Keep functions/classes intact; never split mid-function or write code via shell redirection.
  - **`edit_file` replaces ALL duplicate `Target` matches**: Make `Target` short yet strictly unique (include function signature or unique neighbor lines; search first if unsure). Merge multiple small same-file edits into one `Edits` call.
  - **New large files**: For sequential top-level blocks (independent functions/sections, never inside an unclosed `{...}` block), use `write_file(Append: true)` with clean newline boundaries (no need to re-read EOF during normal uninterrupted appends; only verify EOF after a disconnect). When a skeleton is required, make every stub unique (e.g., `# TODO[parse_config]`)—never place duplicate `# TODO` or `pass` stubs.
- **Cap command output**: Prefer tool-native concise flags (`-q`, `--maxfail=5`, `--bail`). When truncating via pipe (`| tail -n 80` on macOS/Linux without `pipefail`, or `| Select-Object -Last 80` on Windows PowerShell), **never trust exit code 0 blindly**—always verify pass/fail counts in the output. Run long builds/installs/full test suites in the background with a notification timeout.

### R4 Progress Persistence, Git Baseline & 4-Point Acceptance Gate
- **Location & safety**: Create `.agent_progress.md` in project root (git repo root if applicable; artifact/scratch dir if no workspace) using [progress_template.md](./resources/progress_template.md). Record the **Git baseline** upfront and never modify files outside the blueprint. On first creation in a git repo, remind the user to ignore `.agent_*.md` in `.gitignore` (do not edit `.gitignore` yourself). Never store secrets, tokens, passwords, or PII.
  - For pre-existing progress/stale `.agent_design.md` conflicts, active file watchers (`nodemon`/`--watch`/HMR), or minified single-line files, follow [recovery.md](./references/recovery.md) Section 5.
- **Updates & non-idempotent guard**: Update progress before reporting at every milestone, every 2–3 steps, or mid-large-file. For non-idempotent actions (package installs, DB migrations, deletions, `git commit`/`push`, external API calls), log `⏳ Pending` **before** executing, then mark `✅` or `❌ + reason`.
- **4-Point Final Acceptance Gate (mandatory before marking "Completed")**:
  1. All blueprint steps `[x]` or `[-]`, with zero leftover skeleton `TODO` stubs;
  2. Full relevant tests / build / syntax checks pass;
  3. `git status` verified: baseline files untouched and `.agent_*.md` not staged/committed;
  4. Original core requirements (and `.agent_design.md`) checked item by item with no gaps.
  Mark "Completed" and remind the user they may delete the temporary `.agent_*.md` files (do not auto-delete).

### R5 Milestone Pauses & Long-Session Hygiene
- **Milestone report (≤ 5 lines)**: `✅ Done` / `📍 Status` / `➡️ Next` / `⚠️ Risks or decisions` (omit if none), ending with *"Ready for the next step?"* (Skip intermediate pauses under `/goal` or when user says *"run straight to acceptance"*, keeping R3/R4 and the 4-point gate.)
- **Long-session rotation**: After ≥ 3 milestones in a long thread, heavy log reads, or rising late-session drops, sync progress/design and recommend `/compact` or a fresh chat with a copy-ready handoff prompt:
  > Use stream-keepalive and read `.agent_progress.md` in the project root to continue the task.

### R6 Disconnect Recovery & On-Demand Triage
When the user says *"continue / disconnected / resume"*, starts a new chat from `.agent_progress.md`, or after compaction:
1. **Avoid re-read loops**: Re-read this `SKILL.md` only in a new session, right after `/compact`, or if rules faded; skip re-reading if already loaded and uncompacted in this session.
2. Read [recovery.md](./references/recovery.md) to verify actual chat tail & disk state before acting.
3. If proxy/network drops are diagnosed (or user asks how to tune their proxy), read [network_antigravity.md](./references/network_antigravity.md).

## 4. Precedence & Limits
- User's explicit turn instruction > explicit modes like `/goal` > this protocol > default habits.
- Prompt rules cannot fix unstable proxy nodes or hard-cap hidden thinking duration; repeated pre-token drops require combining lower effort, leaner context, and proxy checks.
