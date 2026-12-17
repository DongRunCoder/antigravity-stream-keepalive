# Antigravity + 个人代理（Clash / Mihomo / V2Ray）防断流自检清单（v2.1）

> 说明：以下为本地代理与网络参数排查建议，**由用户在自己的代理客户端和系统环境中手动核对与调整**，Agent 仅提供诊断与操作指引，不擅自修改用户的代理配置。
>
> ⚠️ **可信度说明**：下文中的平台内部细节（进程结构、连接方式、域名、超时秒数）来自社区经验，**未经官方证实**；使用 Claude 等第三方模型时，实际连接的域名也可能不同。排查第 0 步：先到官方支持页（https://antigravity.google/support）确认是否有服务故障，再核对本地代理。

Antigravity 由 **Electron 桌面端 + 内部 Go 后台进程（Language Server）** 组成，通过 **SSE（`?alt=sse`）** 长流式连接访问 `cloudcode-pa.googleapis.com`（登录认证走 `oauth2.googleapis.com`）。当断流表现为**无规律随机断、60–120 秒准时断、换节点前后突发、或反复 `unexpected EOF` / `context deadline exceeded`** 时，优先按以下 6 项从高到低逐条排查：

## 1. 关掉自动测速切节点与负载均衡（最常见元凶）
- **原因**：Clash / Mihomo 的 `url-test`（自动选择最快节点）、`fallback` 或 `load-balance` 会在后台定时切换出口节点。SSE 长连接一旦中途换 IP，连接立刻被重置，**哪怕每次只写 10 行代码也会随机断**。
- **建议**：在代理策略组里把 Google / Antigravity 相关流量改为**手动选择（`select`）**，固定在单一高质量稳定节点上。

## 2. 固定在支持的低丢包地区节点
- **原因**：部分地区（如香港、澳门、或被风控的共享住宅/数据中心 IP）不支持 Google AI / Antigravity 或极易触发连接重置。
- **建议**：固定使用支持良好、丢包率低的稳定节点，不要频繁跨区切换；哪些地区可用**以 Google 官方公布的可用地区列表为准**。

## 3. 对 Google / Antigravity 域名禁走不稳定的 UDP / QUIC
- **原因**：跨国线路上 UDP/QUIC（HTTP/3）常遭运营商 QoS 限速或丢包，长 SSE 流比普通网页敏感得多。
- **建议**：
  - **只屏蔽 Google（推荐）**：Mihomo / Clash Meta 在规则顶部加 `AND,((NETWORK,UDP),(DST-PORT,443),(DOMAIN-SUFFIX,googleapis.com)),REJECT`。需要开启 Mihomo 的域名嗅探（sniffer），否则 UDP 流量匹配不到域名，规则不生效；
  - **全部屏蔽（备选，最简单）**：`AND,((NETWORK,UDP),(DST-PORT,443)),REJECT` 会屏蔽**所有网站**的 UDP 443（QUIC），浏览器一般会自动回退到 TCP，副作用通常不大；
  - 传统 Clash / V2Ray 客户端若不支持 `AND` 规则，可在对应节点或全局代理设置中**关闭 UDP 转发**测试，强制回退到稳定的 **TCP / HTTP/2**。

## 4. 确保后台进程也走到了代理（TUN 模式 vs 显式环境变量）
- **原因**：只开浏览器/系统 PAC 代理时，Electron 前端走了代理，但内部 Go Language Server 可能漏走直连或代理继承不稳定，表现为间歇性超时或 OAuth 卡死。
- **建议**：
  - 优先开启代理软件的 **TUN 模式（虚拟网卡全局接管）**；若开启 TUN 后出现异常，检查是否与 `Fake-IP` 模式冲突（可尝试改 `Redir-Host` 或将 `*.googleapis.com` 加入 Fake-IP 过滤列表）。
  - 若不开 TUN，可用环境变量测试（**注意：环境变量只对从同一个终端窗口启动的程序生效**）：
    1. 先**彻底退出** Antigravity（包括菜单栏/托盘图标或"后台运行"的进程，关窗口不等于退出）；
    2. 在同一个终端窗口里设置变量并启动（端口按你代理软件实际本地端口替换，如 `7890` / `7897` / `10808`）：
    - **macOS / Linux（bash / zsh）**：
      ```bash
      export HTTP_PROXY="http://127.0.0.1:7890"
      export HTTPS_PROXY="http://127.0.0.1:7890"
      export ALL_PROXY="http://127.0.0.1:7890"
      # 从同一个终端直接启动（路径以本机安装位置为准）：
      # Linux：antigravity
      # macOS：直接运行 .app 包内的可执行文件（或运行 agy CLI），
      # 避免用 open -a 经 LaunchServices 启动时丢掉终端环境变量。
      ```
    - **Windows（PowerShell）**：
      ```powershell
      $env:HTTP_PROXY = "http://127.0.0.1:7890"
      $env:HTTPS_PROXY = "http://127.0.0.1:7890"
      $env:ALL_PROXY = "http://127.0.0.1:7890"
      Start-Process "<你的 Antigravity.exe 安装路径>"
      ```
      （从开始菜单、Dock 或桌面图标启动的程序不会带上这些变量。）

## 5. 避开 60–120 秒空闲断连与 SSE 缓冲 / TLS 抓包
- **空闲超时**：部分节点服务器、软路由或 VPN 在 TCP 连接 60–120 秒无数据包流动时会静默掐断。若总在"长时间思考未出字"时断连，除了换长连接稳定的节点外，配合在**常规按图施工阶段调低当前模型的思考档位**（或改用 `Orchestrator`，注意会改由 Gemini 执行）效果最直接。
- **TLS 抓包/中间代理缓冲**：如果你本机开着 Fiddler、Charles、Proxyman、Mitmproxy 或带 HTTPS 解密的安全软件，它们容易破坏 TLS 握手或缓冲 SSE 数据块导致"边吐字也超时"。务必对以下域名**跳过 TLS 解密与缓冲**：
  - `cloudcode-pa.googleapis.com`
  - `oauth2.googleapis.com`

## 6. 快速定位排查（DNS 与线路）
怀疑 DNS 污染或劫持时，可先做基础检查并刷新缓存：
- **macOS**：
  ```bash
  nslookup cloudcode-pa.googleapis.com
  sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
  ```
- **Linux（`systemd-resolved`）**：
  ```bash
  nslookup cloudcode-pa.googleapis.com
  sudo resolvectl flush-caches
  ```
- **Windows（PowerShell）**：
  ```powershell
  nslookup cloudcode-pa.googleapis.com
  ipconfig /flushdns
  ```
若解析到异常内网/污染 IP，刷新 DNS 并检查代理 DNS 配置；也可用手机热点或切换另一条独立线路快速对照，区分是本地代理配置问题还是单节点质量问题。
