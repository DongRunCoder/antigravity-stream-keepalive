# Task Progress: <Task Name>
- Protocol: stream-keepalive v2.1 (New-chat handoff: `Use stream-keepalive and read .agent_progress.md in the project root to continue the task.`)
- Status: In Progress / Completed
- Mode: Standard / Extreme Keepalive
- Last Updated: <YYYY-MM-DD HH:mm>
- Full Design Doc: <.agent_design.md / docs/xxx.md / None (small/medium blueprint recorded below)>
- Pre-Task Git Baseline: <Clean / Non-Git / Pre-existing uncommitted files: ... (DO NOT TOUCH) / Mid-task takeover: ...>
- ⚠️ Security: Never record secrets, API keys, tokens, passwords, or PII

## Goal
<One-sentence objective>

## Key Constraints & Decisions (Required if no `.agent_design.md` — preserves rationale across model/chat switches)
- Chosen approach & why alternatives were rejected: ...
- Core interfaces / invariants / edge constraints: ...

## Blueprint & Checklist
> Legend: `[x]` Done · `[/]` In Progress · `[ ]` Pending · `[-]` Canceled; mark steps that must land together to compile as `(Coupled Group A)`

- [x] 1. ...
- [/] 2. ... (In progress: File X -> Function Y, up to ...)
- [ ] 3. ...

## Non-Idempotent Actions (Log ⏳ BEFORE Executing)
- <Time> ⏳ Pending: e.g., npm install xxx
- <Time> ✅ Done: e.g., DB migration to v3
- <Time> ❌ Failed: e.g., git push (reason: permission denied)

## Open Issues / Decisions Needed

## Disconnect / Incident Log
- <Time> At: <Step> | Model: <Model & Effort> | Symptom: <Pre-token / Mid-write / Mid-prose / 429 / Random> | Action: <...>

## Resume Hint
Start from Step N; first verify: <specific files / coupled group / command side effects>

## Final Acceptance Gate (Check All 4 Before Marking "Completed")
- [ ] All blueprint steps `[x]` or `[-]`, zero leftover skeleton `TODO` stubs
- [ ] Full relevant tests / build / syntax checks pass
- [ ] `git status` verified: baseline files untouched, `.agent_*.md` not staged or committed
- [ ] Original core requirements (and `.agent_design.md`) verified item by item
