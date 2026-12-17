# Disconnect Recovery, Triage, Calibration & Edge Cases (Antigravity v2.1)

## 1. Recovery Entry Points (Verify Disk Truth First, Act Second)

> **Check for a "server restart / subagents and background tasks stopped" system notice first.** If present, assume ALL subagents and background commands were killed—never wait on them:
> - Research subagents: send a message to revive, re-dispatch with narrower scope, or switch to direct reads;
> - Safe-to-rerun commands (build, test, lint): re-run directly; non-idempotent commands (installs, migrations): inspect side effects first;
> - Check for partial artifacts: half-installed dependencies, `.git/index.lock`, incomplete build directories.

### Entry A: `.agent_progress.md` Exists (Standard Resume)
0. **Fast path (check chat history tail first)**: If still in the same conversation and the last tool calls clearly returned success (dropped only before summarizing or next step), **skip `transcript.jsonl`**—verify the target files minimally and finish or proceed.
1. **Read progress & full design**: Read workspace root `.agent_progress.md` (or artifact/scratch dir if no workspace), reviewing `Key Constraints & Decisions` and blueprint steps. If it points to `.agent_design.md` (or a formal project doc), read it too: ≤ 800 lines → read in full for zero-loss handoff; > 800 lines → read TOC and the section relevant to the current step.
2. **Safe transcript tail check (only if chat history is unclear; NEVER read from line 1!)**:
   - Use the exact `transcript.jsonl` path given in your system prompt and read **only the last 5 lines**:
     - **macOS / Linux**:
       ```bash
       tail -n 5 "<transcript.jsonl path from system prompt>"
       ```
     - **Windows (PowerShell)**:
       ```powershell
       Get-Content -LiteralPath "<transcript.jsonl path from system prompt>" -Tail 5 -Encoding UTF8
       ```
   - **NEVER run `read_file` from line 1 on `transcript.jsonl`** (floods context and triggers another drop). If inaccessible or overly wide, skip immediately and rely on disk + `git status`.
3. **Verify real disk state (never trust memory)**:
   - **Git repo**: Run `git status` / `git diff`, inspecting **only blueprint files—never touch or revert pre-existing baseline changes**.
   - **Non-Git folder**: Check target file existence, modification time, tail lines, and run minimal syntax checks (`python -m py_compile`, `tsc --noEmit`, `node --check`).
   - **File vs. memory mismatch**: Another conversation may have edited it. Trust disk truth and warn against concurrent chats on the same task.
4. **Repair partial state** (Section 4) → run minimal verification (finish coupled step groups before compiling) → log the incident in `.agent_progress.md` → report in R5 format and continue.

### Entry B: Mid-Task Cold Takeover (First Time Enabling Skill After a Drop; No `.agent_progress.md`)
1. **Reconstruct state fast**: Check returned tool results at the end of chat history; if unclear, safely read the last 5 lines of `transcript.jsonl` (if accessible) + `git status` (if git repo) to see what changed.
2. **Check partial edits & side effects**: Inspect tails of recently modified files for syntax validity; check side effects if interrupted during a shell command.
3. **Create progress file & design mirror**: Create `.agent_progress.md` with `Key Constraints & Decisions` and remaining steps. If a native `implementation_plan.md` artifact already exists in this chat, mirror it to workspace root `.agent_design.md` (see Section 5.3) and link it. In Git baseline, note: *"Mid-task takeover; pre-existing workspace changes: [files]; tracking only confirmed remaining steps."*
4. **Report takeover status briefly** (what is done vs. pending) and resume.

---

## 2. Fault Triage Table (Separate Real Stream Drops from 429, Subagent & Sandbox Errors)

> Tip: Diagnose from the exact error message and chat/transcript tail first. If you still cannot tell where it stopped after ≥ 2 consecutive drops, ask the user one direct question: *"Where did the UI stop when it dropped (before any text / mid-prose / mid-file-edit or tool call / exact error message)?"*

| Symptom / Error Pattern | Likely Root Cause | Correct Action |
|---|---|---|
| `429`, Rate Limit, Quota Exceeded, server overloaded | **Rate limit or quota exhaustion (NOT a stream timeout)** | **NEVER switch to Extreme mode** (more requests make it worse). Suggest checking `Settings > Models & Usage`, waiting briefly, or switching to a model/level with available quota |
| Windows `EPERM: operation not permitted, mkdir`, `pnpm` sandbox failure, or terminal approval wait | **OS sandbox transient error or permission prompt (NOT a disconnect)** | Retry Windows transient `EPERM` up to twice; run `pnpm install/add` outside sandbox; ask user to approve pending UI prompts |
| `research` subagent times out, errors, or hangs | **Scope too wide or inherited heavy reasoning level** | Narrow scope and retry once with `Model: "flash"`; if it fails again, fall back to direct batched reads |
| Drops before first token (stuck in thinking) / times out after 60–120s with EOF | **Long hidden thinking + proxy idle timeout, or heavy context** | **Changing line limits will NOT help.** Split the question, offload reads to `research`, `/compact` or open a fresh chat, suggest temporarily lowering reasoning effort for that step, and check [network_antigravity.md](./network_antigravity.md) |
| Drops mid-`write_file` / mid-`edit_file` | **Single tool-argument generation took too long** | Lower write limits (remember `edit_file` counts `Target + Replacement`! If ~300 lines drops, dial back to ~150–200), or switch to Extreme mode |
| Drops mid-long-prose reply | **Single-turn duration or output ceiling hit** | Tighten prose split threshold or write long analysis section by section into `.agent_design.md` |
| Drops right after a tool finishes, before next token | **Context too large or huge tool output** | Reduce read sizes and cap command logs; rotate session per R5 |
| Random drops at any point, spikes around node switches, instant cuts | **Proxy auto-switching / unsupported region / QUIC loss / unstable route** | **Read [network_antigravity.md](./network_antigravity.md) first to fix root cause**; optionally use Extreme mode temporarily |
| Stability shifts after switching models | Models differ sharply in thinking latency and output speed | Observe 1–2 turns before recalibrating; routine implementation can use lower reasoning effort (or `Orchestrator`, noting Gemini execution) |

When the same network/generation symptom repeats ≥ 2 times, proactively offer the matching recommendation (never change modes or user proxy configs unilaterally).

---

## 3. Empirical Parameter Calibration
After 1–2 real tasks, adjust `SKILL.md` Section 1 based on what actually happens:
1. **Zero drops during code edits** → Raise Standard `write_file` to **200–250 lines** (`edit_file` combined to **~400 lines**).
2. **Frequent mid-file-edit drops** → Lower Standard `write_file` to **80–100 lines** (`edit_file` combined to **~150 lines**); Extreme `write_file` to **40–50 lines** (`edit_file` combined ≤ **60 lines**).
3. **Drops mid-long-prose** → Lower Standard prose split threshold from ~3,500 words to **1,500–2,000 words**.
4. **Pre-token drops** → Do not tweak line caps; lower reasoning effort on the stuck step, shrink context, and audit proxy idle timeouts.

---

## 4. Interruption & Edge-Case Quick Reference

> Native `write_file`/`edit_file` apply atomically once invoked: drops during argument generation usually leave files untouched; truncated files mostly happen with chunked appends or shell redirection.

| Scenario | Typical Sign | Handling |
|---|---|---|
| Dropped before file write | File unchanged | Safely re-run the step |
| Dropped mid-file-write | Truncated file, unclosed braces, syntax error | Repair to valid syntax first, then continue; **never re-append the whole block** |
| Wrote file but dropped before reporting | File updated, progress stale | Verify and update progress without rewriting |
| Duplicate content | Same function/section appears twice | Deduplicate before continuing |
| Dropped after `write_file(Append: true)` | Unsure whether last append landed | Read file tail first; **append again only if confirmed missing** |
| `edit_file` matched multiple locations | Replacement count > 1 or unintended edits | Inspect affected areas immediately, revert unintended edits, redo with longer unique `Target` |
| `⏳ Pending` non-idempotent entry in progress | Unsure whether command ran | **Check real side effects first** (installed packages, migration version, file existence, git log/remote, API state); ask user if uncertain—never blindly rerun |
| Leftover background task or lock file | Task still active, port in use, `.git/index.lock` present | Check via `manage_task` or process/file inspection; wait or ask user before cleanup; apply Section 1 restart rules if server restarted |
| User resent identical prompt after drop | Duplicate user message in chat | Run idempotency check first to avoid double execution |
| `edit_file` Target mismatch after recovery | Target not found | Never guess from memory; `read_file` target range first |
| `read_file` hits 46KB byte cap on long lines | Truncated before 800 lines | Continue with `ByteOffset` or locate exact line range via search |
| Piped command masks non-zero exit code | `cmd \| tail -n 80` (without `pipefail`) or `cmd \| Select-Object -Last 80` exits `0` | Prefer native concise flags (`pytest -q --maxfail=5`, `npm test -- --bail`); after any pipe truncation, inspect pass/fail summary text or redirect full log to `scratch/` and inspect tail |
| Cross-file coupled refactor cut halfway | One side of signature updated → compile errors | Finish the rest of the marked coupled group to restore compilable state before running tests |
| `.agent_design.md` cut halfway | Incomplete last section | Resume after last complete section; run R1 checklist verification when complete |
| Long chat prose cut halfway | Truncated reply, no files modified | Continue after last complete section marked `"(Continued from Section N)"`; move large remainder to `.agent_design.md` |
| Progress file corrupted or out of sync | Malformed or contradicts disk | Rebuild `.agent_progress.md` from disk truth and `git diff` |
| Subagents / parallel work | Delegating tasks | Use read-only `research` only (routine `flash`, deep `inherit`, with `file:line`); do not delegate write subagents unless explicitly requested by user with strictly disjoint file ownership |

---

## 5. Low-Frequency Execution Edge Rules (Offloaded from `SKILL.md`)

1. **Pre-existing `.agent_progress.md` or leftover `.agent_design.md`**:
   - Same task → continue updating; previous task marked "Completed" → overwrite as a pair;
   - Belongs to another unfinished task (or orphaned `.agent_design.md`) → ask user: overwrite as a pair / archive as `.agent_progress.<task>.md` + `.agent_design.<task>.md` / resume the old task first. If last updated > 7 days ago, flag as likely stale and default-recommend archiving.
2. **Active file watchers / HMR**:
   - If the project is running `nodemon`, a hot-reloading dev server, or `--watch` tests, frequent writes to `.agent_progress.md` can trigger restarts: switch to **milestone-only progress updates** and remind the user to ignore `.agent_*.md` in their watcher config.
3. **Special files & safe Artifact mirroring**:
   - Never hand-rewrite minified single-line files, lockfiles, or massive JSON/CSV files—use a short script or package manager CLI.
   - Mirror a native Antigravity artifact to workspace root safely (handles spaces, Unicode, and brackets like `[id]`):
     - **macOS / Linux**:
       ```bash
       cp -- "<artifact_path>" "<workspace_root>/.agent_design.md"
       ```
     - **Windows (PowerShell)**:
       ```powershell
       Copy-Item -LiteralPath "<artifact_path>" -Destination "<workspace_root>\.agent_design.md" -Force
       ```
