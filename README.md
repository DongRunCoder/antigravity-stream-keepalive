# Antigravity Stream Keepalive (Skill)

[English](README.md) | [简体中文](README.zh-CN.md)

**A dual-mode anti-disconnect Skill for Google Antigravity that prevents SSE stream timeouts, mid-edit drops, and lost progress — without crippling model thinking depth or code quality.**

Built specifically for **Google Antigravity** (App, IDE, and CLI) across **Gemini** and **Claude** models on **Windows, macOS, and Linux**, using progressive disclosure so it adds zero overhead until you need it.

---

## What Problems Does It Solve?

1. **Silent / Idle Timeouts**: Long hidden thinking or bloated conversation contexts triggering `context deadline exceeded` / `unexpected EOF` drops.
2. **Mid-Edit Truncation**: Oversized `write_file` / `edit_file` payloads timing out mid-generation (accounting for `edit_file`'s double `Target + Replacement` output volume).
3. **Lost Progress & Cross-Model Amnesia**: Multi-file tasks breaking halfway, server restarts killing subagents/background jobs, or switching between models (e.g., Gemini ↔ Claude) losing hidden reasoning rationale.
4. **Misdiagnosed Drops**: Confusing **429 rate limits / quota exhaustion**, OS sandbox errors, or local proxy issues (Clash/Mihomo auto-switching, QUIC packet loss, TUN gaps) with output-size timeouts.

---

## Why Not Just Use Common "15-Second / 60-Line" Keepalive Rules?

Popular anti-disconnect prompts circulated online often enforce hard rules like *"thinking cap < 15 seconds"*, *"never plan ahead"*, *"max 1 tool call / ≤ 60 lines per turn"*, and *"forced pause every 2 steps"*. Those rules stop disconnects by lobotomizing the model.

| Dimension | Typical Viral Hard-Cap Rule | This Skill (`stream-keepalive` v2.1) |
|---|---|---|
| **Thinking depth** | Hard `< 15s` cap; forbids upfront planning → tunnel vision & shallow patches | **No thinking cap.** Decouples deep design from chunked execution; splits massive reasoning across focused turns |
| **Analysis & Q&A** | Compressed into 5 short bullets | **No prose cap in Standard mode**; only splits ultra-long (> ~3,500 words) docs into `.agent_design.md` |
| **Code edits** | Rigid `≤ 60 lines` everywhere → mid-function cuts, broken intermediate states, high quota burn | **Dual-mode soft limits** preserving whole functions/classes: Standard `write_file ~150` / `edit_file ~300` combined, Extreme `~60–80`; merges small edits with `Edits`, safe `Append`, and unique-`Target` guard |
| **Context & research** | Max 2 read-only tools → blind edits on partial context | Offloads multi-file exploration to `research` subagent with `file:line` evidence anchors + batch read caps so main context stays lean |
| **Pauses & recovery** | Forced pause every 2 steps; no progress file → babysitting fatigue | **Milestone pauses** (`/goal` compatible), lossless `.agent_progress.md` + `.agent_design.md` handoff, fast-path recovery, and a **4-point final acceptance gate** |
| **Root-cause triage** | Treats every drop as output length | Separates **429/quota exhaustion** (never switch to Extreme!), server restarts, sandbox errors, and local proxy pitfalls via on-demand guides |

---

## Quick Installation

Clone directly into Antigravity's global skills folder (works across all projects; **takes effect in new conversations**):

### Option 1: Default English Skill (Recommended)

**macOS / Linux:**
```bash
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git ~/.gemini/config/skills/stream-keepalive
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git "$HOME\.gemini\config\skills\stream-keepalive"
```

> Note: The default English `SKILL.md` also recognizes Chinese trigger phrases and works cleanly in both English and Chinese chats.

### Option 2: Full Chinese Skill Bundle (`zh-CN/`)

If you prefer all internal instructions and templates in Chinese, copy the contents of `zh-CN/` into the skill folder:

**macOS / Linux:**
```bash
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git /tmp/ag-keepalive
mkdir -p ~/.gemini/config/skills/stream-keepalive
cp -R /tmp/ag-keepalive/zh-CN/* ~/.gemini/config/skills/stream-keepalive/
rm -rf /tmp/ag-keepalive
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git "$env:TEMP\ag-keepalive"
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills\stream-keepalive" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\ag-keepalive\zh-CN\*" "$HOME\.gemini\config\skills\stream-keepalive\"
Remove-Item -Recurse -Force "$env:TEMP\ag-keepalive"
```

> **Project-only install**: Replace `~/.gemini/config/skills/stream-keepalive` with `.agents/skills/stream-keepalive` inside your repository.

---

## How to Use

This is an **on-demand Skill** (no global hooks, zero overhead during normal stable sessions). Trigger it only when needed:

| Situation | Example Prompt |
|---|---|
| Start a long multi-file task safely | `Use stream-keepalive for this refactor` / `开启防断连模式` |
| Resume right after a mid-stream drop | `It disconnected—use stream-keepalive to resume` / `刚才断了，用 stream-keepalive 接着做` |
| Continue in a fresh conversation | `Use stream-keepalive and read .agent_progress.md in the project root to continue the task.` |
| Network is very unstable | `Switch to extreme mode` / `切极限档` |
| Network stabilized | `Back to standard mode` / `恢复标准档` |
| Troubleshoot Clash / Mihomo / V2Ray drops | `Use stream-keepalive to check my Antigravity proxy setup` / `帮我排查 Antigravity 的代理防断流配置` |

### Dual-Mode Overview

| Parameter | Standard Mode (Default) | Extreme Keepalive Mode |
|---|---|---|
| Chat prose | No hard cap (splits only > ~3,500 words) | 1–2 sections (~1,000–1,500 words) |
| `write_file` | ~150 lines (up to ~200 to finish function/class) | ~60–80 lines |
| `edit_file` (`Target` + `Replacement`) | ≤ ~300 lines combined (~150-line block) | ≤ ~80 lines combined (~40-line block) |
| Read-only exploration | `research` subagent (≥ 4 files); direct ≤ 1,500 lines/batch | Direct reads ≤ 600 lines/batch |
| Pauses | Milestones only (`/goal` skips mid-pauses) | Milestones + every 2 write/exec steps |

All thresholds live in **Section 1 of [`SKILL.md`](SKILL.md)** so you can calibrate them in seconds based on your own network.

---

## Repository Structure

```text
antigravity-stream-keepalive/
├── README.md                        # English overview (default)
├── README.zh-CN.md                  # Chinese overview
├── LICENSE                          # MIT License
├── CHANGELOG.md                     # Version history
├── SKILL.md                         # Default English Skill (auto-loaded on clone)
├── references/
│   ├── recovery.md                  # Recovery workflows, fault triage, calibration & edge rules
│   └── network_antigravity.md       # Antigravity + Clash/Mihomo/V2Ray troubleshooting checklist
├── resources/
│   └── progress_template.md         # Workspace .agent_progress.md template
└── zh-CN/                           # Full Chinese Skill bundle (same structure, v2.1)
    ├── SKILL.md
    ├── references/
    └── resources/
```

---

## Limitations

- Prompt protocols cannot fix broken proxy nodes, carrier QUIC throttling, or hard-cap hidden thinking time on high-effort reasoning models. If you repeatedly hit pre-token drops, combine this Skill with [`references/network_antigravity.md`](references/network_antigravity.md) and lower reasoning effort during routine coding steps.
- Pure Skill (no hooks) relies on model adherence; rotate long conversations via `/compact` or a fresh chat using `.agent_progress.md` to keep both quality and stability high.

## License

Released under the [MIT License](LICENSE).
