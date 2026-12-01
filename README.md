<div align="center">

# 🚀 GGSP — Gemini Goose Studio Proxy

### **Turn Your Google AI Pro Subscription Into a Local OpenAI Agentic API — Dual-Tier Headless CDP Transport, 3-Pillar Anti-Stall Engine, Native 4K Vision & 1-Click Goose + Tailscale Studio.**

[![Download v1.2.0](https://img.shields.io/badge/Download-v1.2.0_(Win64_%7C_macOS_arm64)-1f6feb?style=for-the-badge)](https://github.com/T77GHOIB/ggsp/releases/tag/v1.2.0)
[![VirusTotal Win64 0/68](https://img.shields.io/badge/VirusTotal_Win64-0_%2F_68_Clean-2ea44f?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45)
[![VirusTotal macOS 0/60](https://img.shields.io/badge/VirusTotal_macOS-0_%2F_60_Clean-2ea44f?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5)
[![Platform](https://img.shields.io/badge/Platform-Windows_x64_%7C_macOS_arm64-0078D6?style=for-the-badge)](#-download--installation)
[![Built With](https://img.shields.io/badge/Built_With-Rust_%2B_Tauri_v2-DEA584?style=for-the-badge&logo=rust)](#-architecture--anti-stall-engine)
[![Bind](https://img.shields.io/badge/Bind-127.0.0.1_Loopback_Only-16A34A?style=for-the-badge)](#-security-opsec--privacy-guarantees)

**Native Rust + Tauri v2 Standalone Binaries (`0 / 68` Win64 · `0 / 60` macOS `arm64` VirusTotal Clean) · Dual-Tier Headless CDP + Pure-Rust HTTP/2 · Zero Extra API Bills · Zero SQLite Cookie Scraping · Zero Cloud Telemetry**

[⬇️ Download v1.2.0](https://github.com/T77GHOIB/ggsp/releases/tag/v1.2.0) · [Capabilities](#-key-capabilities-at-a-glance) · [Studio Views](#-studio-showcase--workspace-views) · [Anti-Stall Architecture](#-architecture--anti-stall-engine) · [Goose & Tailscale](#-goose-studio--mobile-tailscale-orchestration) · [SHA-256 & VirusTotal](#-verify-binary-integrity--virustotal-results)

</div>

---

## 🔥 Why GGSP?

Most web-to-API bridges break mid-stream, resend bloated ~15 KB tool prompts on every turn, trigger bot checks with synthetic TLS stacks, or force messy Python/Node environments. **GGSP (Gemini Goose Studio Proxy)** solves this in a **standalone Rust + Tauri v2 desktop binary** built for sustained autonomous agent sessions:

- 🧠 **Dual-Tier Stealth Transport (`auto` / `cdp` / `http`):** Runs a persistent headless Chrome **CDP WebChannel (`processSession`)** bridge using your machine's authentic browser TLS/HTTP2 fingerprint, paired with a pure-Rust `rustls` HTTP/2 control plane and automatic fallback.
- ⚡ **3-Pillar Anti-Stall & System Instructions (`v1.2.0`):** Combines **Stateful Multi-Turn Delta Sessions**, **Dynamic Custom Gem System Instructions** (never touching global Saved Info/Memory), and **`.txt` Long-Context Attachment Fallback** (`> 20,000` chars) so multi-step agent loops stay fast and resilient.
- 🛠️ **Battle-Tested Agentic Tool-Calling & 1M Compaction:** Includes SSE `<tool_call>` holdback with inline-backtick prose protection, hallucinated post-tool cutoff, MCP tool-name prefix normalization, malformed JSON repair, 3-tier context compaction, and `<5 ms` local title generation.
- 👁️ **Native 4K Multimodal Vision (Up to 64 MB Payloads):** Accepts high-resolution screenshots directly from **Goose** (`read_image`) or OpenAI vision clients with pure-Rust SHA-256 upload deduplication and `[cite: <filename>]` normalization.
- 🦢 **1-Click Goose Studio + Private Tailscale Mobile QR Bridge:** Auto-configures **Goose Desktop** and **Goose Web UI** across **6 launch modes** with instant **Tailscale private VPN (`100.x.x.x`) QR pairing** — zero public port forwarding and zero `tailscale funnel`.
- 🛡️ **Zero-Dependency Portability & Local-First OPSEC:** No Python, Docker, or runtime dependencies required; enforces strict loopback binding (`127.0.0.1`), outbound host allowlist verification, OS file ACL locks (`icacls` / `chmod 0600`), and automatic token redaction (`<REDACTED:len=N>`).

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10/11 (64-bit) with WebView2 (pre-installed on modern Windows) **or** macOS 13+ Apple Silicon (`arm64` / M1–M4), plus Google Chrome or Microsoft Edge for isolated profile sign-in and CDP transport.

### Windows 10 / 11 (x64)
1. Download **`gemini-web-proxy.exe`** from [**GitHub Releases → `v1.2.0`**](https://github.com/T77GHOIB/ggsp/releases/tag/v1.2.0) and place it in any folder.
2. Double-click **`gemini-web-proxy.exe`** and choose your storage mode on first launch (`OS AppData`, `Portable ./data/`, or `Custom Folder`).
3. Open **Accounts & Profiles**, create a profile, sign in to [gemini.google.com/app](https://gemini.google.com/app) inside the isolated browser window, then click **Full Auto Launch**.

### macOS Apple Silicon (`arm64`)
1. Download **`GGSP_1.2.0_macos-arm64.dmg`** from [**GitHub Releases → `v1.2.0`**](https://github.com/T77GHOIB/ggsp/releases/tag/v1.2.0), open it, and drag **Gemini Web Proxy.app** into **Applications**.
2. Clear the macOS quarantine attribute once in Terminal before first launch *(required for unsigned/unnotarized community builds)*:
   ```bash
   xattr -cr "/Applications/Gemini Web Proxy.app"
   ```
3. Launch **Gemini Web Proxy.app**, select your storage mode, sign in inside **Accounts & Profiles**, and click **Full Auto Launch**.

### 🔒 Verify Binary Integrity & VirusTotal Results

| Release | Platform | File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`v1.2.0`** *(Latest)* | **Windows 10/11 (`x64`)** | [`gemini-web-proxy.exe`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/gemini-web-proxy.exe) | `23,867,392` bytes (`22.76 MiB`) | `958C50D974DA4A3809B46B738C2772134E713E04D648C46A4AD1E3EBD1B6EB45` | [**`0 / 68` Clean**](https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45) |
| **`v1.2.0`** *(Latest)* | **macOS Apple Silicon (`arm64`)** | [`GGSP_1.2.0_macos-arm64.dmg`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/GGSP_1.2.0_macos-arm64.dmg) | `8,640,928` bytes (`8.24 MiB`) | `8EF247F7320364D266D9E8A783ABF888B9E98DAC5AE9CCFA4EBE728A57424AE5` | [**`0 / 60` Clean**](https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5) |
| **`v1.2.0`** | **Checksums** | [`SHA256SUMS.txt`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/SHA256SUMS.txt) | `180` bytes | — | — |

Verify locally before running:

```powershell
# Windows (PowerShell)
Get-FileHash .\gemini-web-proxy.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 GGSP_1.2.0_macos-arm64.dmg
```

> [!NOTE]
> Both `v1.2.0` artifacts are compiled natively in release mode via **Rust + Tauri v2** and verified clean on VirusTotal (`0 / 68` security vendors for Windows x64 `gemini-web-proxy.exe`, `0 / 60` security vendors for macOS `arm64` `GGSP_1.2.0_macos-arm64.dmg`). Always confirm your local SHA-256 matches [`SHA256SUMS.txt`](SHA256SUMS.txt).

<div align="center">

<table>
  <tr>
    <th align="center">Windows x64 — <code>0 / 68</code> Clean (<a href="https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45">View VirusTotal Report</a>)</th>
    <th align="center">macOS Apple Silicon <code>arm64</code> — <code>0 / 60</code> Clean (<a href="https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5">View VirusTotal Report</a>)</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45">
        <img src="./assets/virustotal-win64-v1.2.0.png" alt="VirusTotal Report Win64 0/68 Clean" width="100%" />
      </a>
    </td>
    <td align="center">
      <a href="https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5">
        <img src="./assets/virustotal-macos-arm64-v1.2.0.png" alt="VirusTotal Report macOS arm64 0/60 Clean" width="100%" />
      </a>
    </td>
  </tr>
</table>

</div>

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **🧠 Dual-Tier Stealth Transport** | Routes turns through authentic headless Chrome CDP or pure-Rust HTTP/2 | Configurable `auto` / `cdp` / `http` modes, BotGuard attestation, unified `reqwest` `rustls` fallback, deterministic HTTP/2 `RST_STREAM` cancellation |
| **🔗 Stateful Multi-Turn Delta (`v1.2.0`)** | Resumes active conversations incrementally instead of resending history | SHA-256 prefix matching (`LRU 4`, `1800s` TTL, max `50` turns), HTTP `ChatSession` (`cid`/`rid`/`rcid`), CDP in-place `/app/<cid>` tab reuse, auto stateless fallback |
| **💎 Dynamic Custom Gem (`v1.2.0`)** | Offloads system prompts & tool schemas into a SHA-256 cached Custom Gem | Uses `CNgdBe` / `oMH3Zd` / `kHv0Vd`, never modifies global Saved Info/Memory, automatic `1800s` inline cooldown circuit-breaker if restricted or `> 16,000` chars |
| **📎 `.txt` Long-Context Fallback (`v1.2.0`)** | Prevents editor DOM freezes and oversized `f.req` stalls in stateless mode | Splits prompts above threshold (default `20,000` chars, UI-configurable `>= 1,000`) into `conversation_context.txt` staged cleanly after any Vision images |
| **🛠️ Agentic Tool & Stall Engine** | Streams reliable OpenAI tool calls for coding agents like Goose & Cline | `<tool_call>` SSE holdback w/ inline-backtick guard, hallucinated turn cutoff, MCP suffix normalization, JSON repair, 3-tier 1M compaction, `hNvQHb` recovery probes |
| **👁️ Native 4K Vision Pipeline** | Forwards multi-image screenshots cleanly across CDP and HTTP turns | `64 MB` proxy body limit, up to 4 images (`<= 10 MB` each), SHA-256 deduplication cache (`30 min` TTL), CDP paste tracking, `[cite: <filename>]` mapping |
| **🦢 1-Click Goose & Tailscale QR** | Configures Goose Desktop & Web UI for local or private mobile control | 6 launch modes, custom provider injection (`gemini_web_pro`), per-model `supports_vision: true`, private `100.x.x.x` QR pairing, opt-in Tailscale Serve HTTPS |
| **📊 Live Quota, Accounts & Logs UI** | Real-time telemetry, multi-profile management & redacted log inspection | 5-hour & weekly quota cards, **Anti-Stall Engine** pills (`Delta`, `Gem`, `Txt`), 3-level reasoning effort, `VISION`/`CDP` filters, smart auto-scroll & `.txt` export |

---

## 📸 Studio Showcase & Workspace Views

<p align="center">
  <img src="./assets/dashboard-preview.png" alt="GGSP Dashboard and Quota Preview" width="100%" />
</p>
<p align="center">
  <em>GGSP Studio Dashboard: Dual-tier CDP WebChannel telemetry, Anti-Stall Engine pills, 5-hour &amp; weekly quota windows, redacted Live Activity Feed, and Goose Web QR Bridge.</em>
</p>

1. **📊 Dashboard & Quota:** Displays server health, live **Transport Engine** (`CDP WebChannel` / `HTTP Fallback` / `HTTP StreamGenerate`), **Anti-Stall Engine** counters (`Delta`, `Gem`, `Txt`), non-secret API key length status, 5-hour & weekly quota windows, **Quick Connect**, **Goose Web QR Bridge**, and the last 7 redacted activity lines.
2. **👤 Accounts & Profiles:** Manage multiple isolated Google AI Pro browser profiles (`--user-data-dir`) without touching Chrome/Edge's personal SQLite cookie store, stopping any active proxy session cleanly before opening a profile so `SingletonLock` collisions never happen.
3. **⚙️ Model, Extensions & Goose:** Choose **Transport Engine** (`auto` / `cdp` / `http`), reasoning effort (`low` / `medium` / `high`), one of **6 Goose launch modes**, opt-in `tailscale serve`, and hot-synced **`v1.2.0` Anti-Stall & System Instructions** toggles + `.txt` threshold.
4. **📜 Live Logs:** Inspect up to `1,000` live redacted log lines with `VISION` & `CDP` filter pills, manual scroll-up **`Auto-scroll: ON/OFF`** pause + **`Jump to Latest`**, clipboard copy actions, and full-session disk export (`proxy_lastrun.log` → `proxy_prevrun.log`).

---

## 🧠 Architecture & Anti-Stall Engine

```mermaid
flowchart LR
    C["Client / Goose / IDE"] -->|"OpenAI HTTP / SSE (127.0.0.1:8000)"| P["Loopback Proxy Router (64 MB Limit)"]
    P -->|"Hash Prefix & Threshold Check"| A["v1.2.0 Anti-Stall Engine (Delta / Gem / .txt)"]
    A -->|"Primary: auto or cdp"| CDP["Headless Chrome CDP Bridge (WebChannel)"]
    A -->|"Fallback or http mode"| HTTP["Pure-Rust HTTP/2 Client (rustls)"]
    CDP -->|"Allowlisted Hosts"| G["Gemini Web App"]
    HTTP -->|"Allowlisted Hosts + hNvQHb Probes"| G
    G -->|"Frames + Vision / Tool Calls"| R["SSE Tool-Call Parser & Secret Redactor"]
    R -->|"Redacted Stream + Usage"| C
```

1. **Stateful Multi-Turn Delta Sessions (`Delta`):** Hashes canonical message prefixes (`system + tools` & prior conversation turns). Matching continuations reuse the active HTTP `ChatSession` (`cid`/`rid`/`rcid`/`context_token`) or keep the CDP browser tab on `/app/<cid>` in place, transmitting only the newest user message or tool output. History edits, compaction, model/effort changes, guardrail refusals, or runtime errors reset cleanly to stateless full-prompt mode.
2. **Dynamic Custom Gem System Instructions (`Gem`):** Keeps repetitive system prompts and tool schemas inside a single workspace-managed Custom Gem cached by SHA-256 hash, updating via `update_gem` only when definitions change. Never writes to global Gemini *Saved Info*, and drops back cleanly to inline system instructions via cooldown circuit-breaker if restricted or over size caps.
3. **`.txt` Long-Context Attachment Fallback (`Txt`):** When forced into a stateless turn above `20,000` characters, GGSP moves the large flattened history into a temporary `conversation_context.txt` upload staged after any Vision images, preventing input DOM lag and massive form payloads while keeping image `[cite: 1..N]` indices intact.

---

## 🦢 Goose Studio & Mobile Tailscale Orchestration

Select your preferred workflow in **Model, Extensions & Goose** and click **Full Auto Launch**:

| Launch Mode | Target Process & Network Bind | Best For |
| :--- | :--- | :--- |
| **`desktop`** | Launches **Goose Desktop** against `127.0.0.1:8000/v1` | Local workstation coding sessions |
| **`web-local`** | Starts **Goose Web Bridge** strictly on `127.0.0.1` | Local browser UI access |
| **`web-tailscale`** | Binds strictly to private Tailnet IPv4 (`100.x.x.x`) + QR code *(optional opt-in `tailscale serve`)* | Controlling your PC agent securely from a phone or tablet |
| **`desktop+web-local`** | Launches Goose Desktop + local Web Bridge together | Dual desktop + browser monitoring |
| **`desktop+web-tailscale`** | Launches Goose Desktop + private Tailnet Web QR Bridge | Seamless desk-to-mobile handoff over private Tailscale VPN |
| **`none`** | Runs the OpenAI-compatible proxy server only | Cursor, Cline, Continue, Open WebUI, or custom SDK scripts |

> [!IMPORTANT]
> Remote web modes bind strictly to your private Tailscale VPN IP (`100.x.x.x`) or loopback (`127.0.0.1`). GGSP rejects `0.0.0.0` binds and **never** invokes `tailscale funnel` to expose your machine to the public internet.

---

## 🔌 OpenAI API Compatibility & CLI Smoke Test

Point **Goose**, **Cline**, **Continue**, **Open WebUI**, or any OpenAI SDK client to:

```text
Base URL  : http://127.0.0.1:8000/v1
API Key   : <Your Local Proxy API Key shown in GGSP Dashboard>
Endpoints : GET /v1/models | POST /v1/chat/completions | GET /health | POST /admin/shutdown
```

- **`GET /health`** reports `"version": "1.2.0"`, active transport state (`transport_mode`, `active_transport`, `cdp_bridge_active`), and live anti-stall telemetry counters (`stateful_delta_hits`, `stateful_fallbacks`, `custom_gem_status`, `txt_context_fallbacks_used`).
- **`--smoke-test` Headless Verification:** Boots the local proxy cleanly, verifies `/health`, enforces fail-closed `401` on unauthorized `/v1/models`, checks `<5 ms` local title generation, and shuts down gracefully without opening a GUI:

```powershell
# Windows
gemini-web-proxy.exe --smoke-test
```

```bash
# macOS
"/Applications/Gemini Web Proxy.app/Contents/MacOS/gemini-web-proxy" --smoke-test
```

---

## 🛡️ Security, OPSEC & Privacy Guarantees

- **Strict Loopback Binding (`127.0.0.1` Only):** The OpenAI HTTP proxy refuses wildcard binds (`0.0.0.0`, `::`).
- **Outbound Host Allowlist Firewall:** Validates every outbound request and HTTP redirect hop against official Google domains and loopback before leaving the process.
- **Zero Personal Browser SQLite Scraping:** Uses dedicated isolated Chrome/Edge profiles (`--user-data-dir`) and loopback-only CDP WebSockets.
- **User-Only File ACLs:** Locks down local `.env` session snapshots and Goose `secrets.yaml` using `icacls` (Windows) and `chmod 0600` (macOS).
- **Automatic Runtime Secret Redaction:** Masks authentication cookies, bearer tokens, session/CSRF tokens, and API keys (`<REDACTED:len=N>`) across UI logs, `proxy_lastrun.log`, and exported `.txt` diagnostics.
- **Binary-Only Distribution:** This repository distributes only verified compiled release binaries, documentation, and sanitized screenshots — zero bundled credentials, cookies, telemetry, or personal paths.

---

## 📄 License & Disclaimer

Licensed under the [MIT License](./LICENSE).

GGSP is an independent personal productivity tool built to bridge your own authenticated Gemini Web session into local OpenAI-compatible developer tools. It is **not affiliated with, endorsed by, or sponsored by Google LLC or Block, Inc. (Goose)**. Use responsibly in accordance with your account's terms of service.
