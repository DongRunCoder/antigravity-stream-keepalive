# Antigravity + Personal Proxy (Clash / Mihomo / V2Ray) Anti-Disconnect Checklist (v2.1)

> Note: These are local network and proxy troubleshooting guidelines for **the user to review and apply manually**. The agent only diagnoses and advises—never modifies the user's proxy configuration files.
>
> ⚠️ **Verification disclaimer**: Platform internals below (process layout, SSE endpoints, idle timeout windows) reflect community troubleshooting experience and are **not officially guaranteed**; third-party models (such as Claude) may also route through different endpoints. **Step 0**: Check the official support/status page (https://antigravity.google/support) first to rule out a service outage before changing local proxy settings.

Community reports indicate Antigravity runs an Electron frontend alongside an internal Go language server maintaining long-lived SSE streams (`?alt=sse`, e.g., `cloudcode-pa.googleapis.com` and `oauth2.googleapis.com`). When drops appear **random, consistently around 60–120 seconds, right after node switches, or with repeated `unexpected EOF` / `context deadline exceeded`**, check these 6 items from top to bottom:

## 1. Disable Auto-Switching & Load Balancing (Most Common Culprit)
- **Why**: Clash / Mihomo `url-test` (auto-fastest), `fallback`, or `load-balance` groups silently swap egress nodes on timers. Changing egress IP mid-stream immediately resets long-lived SSE connections—**even 10-line writes will randomly drop**.
- **Fix**: Switch your Google / Antigravity proxy group to **manual select (`select`)** and pin a single stable, low-jitter node.

## 2. Pin a Supported, Low-Loss Region
- **Why**: Unsupported regions or heavily flagged shared IPs frequently trigger resets or auth errors.
- **Fix**: Pin a reliable node in an officially supported region (refer to Google's official supported-region list) and avoid frequent cross-region hops.

## 3. Block Unstable UDP / QUIC (HTTP/3) to Google Endpoints
- **Why**: Cross-border UDP/QUIC frequently suffers carrier QoS throttling or packet loss, which breaks long SSE streams much more readily than normal web browsing.
- **Fix**:
  - **Google-only block (Recommended, Mihomo / Clash Meta)**: Add near the top of rules:
    `AND,((NETWORK,UDP),(DST-PORT,443),(DOMAIN-SUFFIX,googleapis.com)),REJECT`
    *(Requires Mihomo domain `sniffer` enabled; otherwise UDP traffic will not match domain rules.)*
  - **Global UDP 443 block (Simple fallback)**:
    `AND,((NETWORK,UDP),(DST-PORT,443)),REJECT`
    *(Blocks QUIC for all sites; browsers normally fall back smoothly to TCP/HTTP2 with minimal side effects.)*
  - **Older Clash / V2Ray clients without `AND` rules**: Disable UDP forwarding on the pinned node or proxy profile to force stable **TCP / HTTP/2**.

## 4. Ensure Background Processes Actually Use the Proxy (TUN vs. Explicit Env Vars)
- **Why**: System PAC/browser proxy settings may cover the Electron UI while leaving internal Go/CLI background processes bypassing the proxy or inheriting it inconsistently.
- **Fix**:
  - **Preferred**: Enable **TUN mode** (virtual network interface) in your proxy client. If TUN behaves oddly, test switching `Fake-IP` to `Redir-Host` or adding `*.googleapis.com` to the Fake-IP filter list.
  - **Without TUN (explicit env vars — ONLY inherited by processes launched from the SAME terminal)**:
    1. **Fully quit** Antigravity first (including menu bar / system tray / "run in background" processes—closing the window is not quitting).
    2. Set proxy variables and launch Antigravity from the **same terminal** (replace `7890` with your actual local proxy port, e.g., `7890` / `7897` / `10808`):
    - **macOS / Linux (bash / zsh)**:
      ```bash
      export HTTP_PROXY="http://127.0.0.1:7890"
      export HTTPS_PROXY="http://127.0.0.1:7890"
      export ALL_PROXY="http://127.0.0.1:7890"
      # Launch from this same shell (path depends on your install):
      # Linux: antigravity
      # macOS: launch the app binary directly inside the .app bundle (or run the `agy` CLI),
      # since `open -a` via LaunchServices may not inherit shell env vars.
      ```
    - **Windows (PowerShell)**:
      ```powershell
      $env:HTTP_PROXY = "http://127.0.0.1:7890"
      $env:HTTPS_PROXY = "http://127.0.0.1:7890"
      $env:ALL_PROXY = "http://127.0.0.1:7890"
      Start-Process "<path-to-your-Antigravity.exe>"
      ```
      *(Launching from Start Menu or a desktop shortcut will NOT inherit these variables.)*

## 5. Avoid 60–120s Idle Timeouts, SSE Buffering & TLS Interception
- **Idle timeouts**: Some proxy servers, soft routers, or VPNs silently close TCP connections after 60–120s of silence. If pre-token thinking frequently hits this wall, switch to a keepalive-friendly node and **lower the current model's reasoning effort during routine blueprint implementation** (or use `Orchestrator`, noting it delegates execution to Gemini).
- **Local HTTPS sniffers / security proxies**: Tools like Fiddler, Charles, Proxyman, Mitmproxy, or HTTPS-inspecting antivirus software can break TLS handshakes or buffer SSE chunks so streaming appears stalled. Always bypass TLS inspection and buffering for:
  - `cloudcode-pa.googleapis.com`
  - `oauth2.googleapis.com`

## 6. Quick DNS & Route Sanity Check
If DNS poisoning or hijacking is suspected:
- **macOS**:
  ```bash
  nslookup cloudcode-pa.googleapis.com
  sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
  ```
- **Linux (`systemd-resolved`)**:
  ```bash
  nslookup cloudcode-pa.googleapis.com
  sudo resolvectl flush-caches
  ```
- **Windows (PowerShell)**:
  ```powershell
  nslookup cloudcode-pa.googleapis.com
  ipconfig /flushdns
  ```
If the domain resolves to an unexpected private/bogus IP, flush DNS and inspect proxy DNS settings. Testing briefly over a mobile hotspot or alternate route is the fastest way to isolate local proxy issues from a single bad node.
