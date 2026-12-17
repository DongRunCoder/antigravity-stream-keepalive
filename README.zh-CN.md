# Antigravity Stream Keepalive（防断连 + 保深度 Skill）

[English](README.md) | [简体中文](README.zh-CN.md)

**专为 Google Antigravity 打造的双档防断连 Skill：有效解决 SSE 流式超时、写大文件中途断流与长任务丢进度，同时不牺牲模型思考深度与代码质量。**

适用于 **Google Antigravity**（App / IDE / CLI），兼容 **Gemini** 与 **Claude** 等模型，覆盖 **Windows / macOS / Linux**。采用纯 Skill 按需加载机制（零全局 Hook），平时零上下文开销，需要时再触发。

---

## 解决什么问题？

1. **长时间思考 / 上下文过重导致的空闲断流**：减少因隐藏思考过久或对话膨胀触发的 `context deadline exceeded` / `unexpected EOF`。
2. **写大文件或大块替换中途截断**：按逻辑单元分块写入，特别规避了 `edit_file` 同时输出原文（`Target`）与新文（`Replacement`）带来的双倍生成体积陷阱。
3. **长任务中途中断丢进度 & 跨模型失忆**：解决多文件重构断在半途、服务器重启中止子代理/后台任务，以及在 Gemini ↔ Claude 之间切换模型丢失隐藏思考依据的问题。
4. **误诊断连原因**：明确区分 **429 限流 / 配额耗尽**、系统沙箱/权限阻塞、服务器重启与本地代理故障（如 Clash 自动切节点、QUIC 丢包、TUN 漏流），避免盲目越拆越碎。

---

## 相比网上流传的“15 秒思考 / 60 行硬上限”规则有哪些优化？

网上常见的防断连提示词通常强行要求“思考不超过 15 秒”“禁止深度规划”“每轮最多 1 个工具 / ≤ 60 行”“每 2 步强制暂停”。这种做法虽然减少了超时，但会直接把强推理模型降智成“只看脚下 3 米”的局部补丁手。

| 对比维度 | 常见“15 秒 / 60 行”硬限规则 | 本 Skill（`stream-keepalive` v2.1） |
|---|---|---|
| **思考深度** | 硬限 `< 15 秒`、严禁提前规划 → 隧道视野、频繁返工 | **不限制思考深度**：先深度设计、后小步施工，靠轮次边界拆分超大推理 |
| **分析与问答** | 强压成 5 条简短要点 | **标准档不限聊天正文字数**；仅超长多章节报告（> ~3500 字）才分节落盘 `.agent_design.md` |
| **代码写入** | 一刀切 `≤ 60 行` → 函数拦腰斩断、半成品报错、配额消耗翻倍 | **双档软上限 + 保完整函数/类**：标准档 `write_file ~150 行` / `edit_file 新旧合计 ~300 行`，极限档 `~60–80 行`；支持 `Edits` 合并小改、安全 `Append` 与 `Target` 唯一防误替换 |
| **信息探查** | 每轮最多 2 个只读工具 → 盲人摸象、信息不全就动手 | 多文件调研委派只读 `research` 子代理（带 `文件:行号` 证据锚点）+ 单批总量限制，主对话轻盈且不失真 |
| **暂停与恢复** | 每 2 步死板暂停、无进度存档 → 人工监工极累 | **按里程碑暂停**（兼容 `/goal`）、工作区 `.agent_progress.md` + `.agent_design.md` 100% 无损跨对话接力、快路径恢复 + **4 项最终收尾验收门禁** |
| **根因排查** | 所有断连一律当“写太长”处理 | 内置按需分诊表：明确 **429/配额耗尽严禁切极限档**，并附 Antigravity + Clash/Mihomo/V2Ray 6 项防断流自检清单 |

---

## 快速安装

克隆到 Antigravity 的全局 Skills 目录即可在所有项目通用（**新开对话后生效**）：

### 方式一：安装完整中文版 Skill（推荐中文用户）

**macOS / Linux：**
```bash
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git /tmp/ag-keepalive
mkdir -p ~/.gemini/config/skills/stream-keepalive
cp -R /tmp/ag-keepalive/zh-CN/* ~/.gemini/config/skills/stream-keepalive/
rm -rf /tmp/ag-keepalive
```

**Windows（PowerShell）：**
```powershell
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git "$env:TEMP\ag-keepalive"
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills\stream-keepalive" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\ag-keepalive\zh-CN\*" "$HOME\.gemini\config\skills\stream-keepalive\"
Remove-Item -Recurse -Force "$env:TEMP\ag-keepalive"
```

### 方式二：直接克隆根目录（英文默认 Skill，同样支持中文触发）

**macOS / Linux：**
```bash
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git ~/.gemini/config/skills/stream-keepalive
```

**Windows（PowerShell）：**
```powershell
git clone https://github.com/DongRunCoder/antigravity-stream-keepalive.git "$HOME\.gemini\config\skills\stream-keepalive"
```

> **仅当前项目生效**：将上述目标路径中的 `~/.gemini/config/skills/stream-keepalive` 替换为项目根目录下的 `.agents/skills/stream-keepalive` 即可。

---

## 使用方式

平时稳定时无需开启；遇到长任务或断连时，直接用自然语言触发：

| 场景 | 常用触发口令 |
|---|---|
| 对多文件大任务启用防断连 | `开启防断连模式` / `用 stream-keepalive` |
| 刚断连后恢复或半路接管 | `刚才断了，用 stream-keepalive 接着做` |
| 开新对话轻装续传 | `用 stream-keepalive，读取项目根目录的 .agent_progress.md 继续任务` |
| 网络极差时临时兜底 | `切极限档` |
| 网络好转切回高效模式 | `恢复标准档` |
| 排查 Clash / Mihomo / V2Ray 配置 | `用 stream-keepalive 帮我排查 Antigravity 代理防断流设置` |

### 双档核心参数速览

| 参数 | 标准档（默认） | 极限保活档 |
|---|---|---|
| 聊天正文 | 不设硬上限（仅 > ~3500 字才分节落盘） | 每次 1–2 个小节（~1000–1500 字） |
| `write_file` 代码写入 | ~150 行（收尾完整函数可至 ~200 行） | ~60–80 行 |
| `edit_file` 替换（新旧合计） | ≤ ~300 行（整块大改 ≤ ~150 行） | ≤ ~80 行（整块大改 ≤ ~40 行） |
| 只读探查 | ≥ 4 文件优先 `research`；直读单批 ≤ 1500 行 | 优先主对话直读，单批 ≤ 600 行 |
| 暂停时机 | 仅里程碑暂停（`/goal` 跳过中间暂停） | 里程碑 + 每 2 个写入/执行步 |

所有阈值集中在 [`zh-CN/SKILL.md`](zh-CN/SKILL.md)（或根目录 [`SKILL.md`](SKILL.md)）第 1 节的“可调参数区”，实测后改一行数字即可微调。

---

## 目录结构

```text
antigravity-stream-keepalive/
├── README.md                        # 英文主介绍（默认）
├── README.zh-CN.md                  # 中文介绍
├── LICENSE                          # MIT 开源协议
├── CHANGELOG.md                     # 版本更新日志
├── SKILL.md                         # 英文默认 Skill（直接 clone 即加载）
├── references/
│   ├── recovery.md                  # 恢复双入口、故障分诊、参数校准与边角规范（英文）
│   └── network_antigravity.md       # Antigravity + 个人代理排障自检清单（英文）
├── resources/
│   └── progress_template.md         # 进度文件模板（英文）
└── zh-CN/                           # 完整中文版 Skill（与英文版 100% 同步，v2.1）
    ├── SKILL.md
    ├── references/
    └── resources/
```

---

## 能力边界

- 提示词协议无法替代稳定网络，也无法硬截断模型开口前的隐藏思考时长。若反复出现“还没出字就断”，请配合 [`zh-CN/references/network_antigravity.md`](zh-CN/references/network_antigravity.md) 检查本地代理（如关闭自动切节点、屏蔽不稳定 UDP/QUIC），并在常规按图施工阶段适当调低思考档位。
- 纯 Skill 不装全局 Hooks，长对话后期建议按 R5 及时 `/compact` 或开新对话轻装接力，以始终保持高深度与高稳定性。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
