<div align="center">

# 🚀 GGSP — Gemini Goose Studio Proxy

### **Turn Your Google AI Pro Subscription Into a Fast Local OpenAI Agentic API — Pro-NOC 3-Pillar Studio, Dual-Tier Headless CDP, Dynamic Gemini Web Skills, Chat Manager, Self-Healing SQLite WAL Telemetry & Multi-Instance Goose / T3 Code Orchestration.**

[![Download v1.3.0](https://img.shields.io/badge/Download-v1.3.0_(Win64_%7C_macOS_arm64)-1f6feb?style=for-the-badge)](https://github.com/T77GHOIB/ggsp/releases/tag/v1.3.0)
[![Platform](https://img.shields.io/badge/Platform-Windows_x64_%7C_macOS_arm64-0078D6?style=for-the-badge)](#-download--installation)
[![Built With](https://img.shields.io/badge/Built_With-Rust_%2B_Tauri_v2-DEA584?style=for-the-badge&logo=rust)](#-architecture--anti-stall-engine)
[![Storage](https://img.shields.io/badge/Cache-Bundled_SQLite_WAL-0EA5E9?style=for-the-badge)](#-fresh-laptop-portability--self-healing-cache)
[![Bind](https://img.shields.io/badge/Bind-127.0.0.1_Loopback_Only-16A34A?style=for-the-badge)](#-security-opsec--privacy-guarantees)
[![License](https://img.shields.io/badge/License-MIT-64748B?style=for-the-badge)](#-license--disclaimer)

**Native Rust + Tauri v2 Standalone Binaries (`v1.3.0`) · Dual-Tier Headless CDP + Pure-Rust HTTP/2 · Zero Extra API Bills · Zero External DB/Runtime Dependencies · Zero Cloud Telemetry**

[⬇️ Download v1.3.0](https://github.com/T77GHOIB/ggsp/releases/tag/v1.3.0) · [What's New](#-whats-new-in-v130) · [Capabilities](#-key-capabilities-at-a-glance) · [Anti-Stall Architecture](#-architecture--anti-stall-engine) · [Goose & T3 Code](#-goose-t3-code--tailscale-orchestration) · [SHA-256 Verification](#-verify-binary-integrity)

</div>

---

## 🔥 Why GGSP?

Most web-to-API bridges stall mid-stream, resend bloated ~15–65 KB tool prompts on every turn, trigger bot checks with synthetic TLS stacks, overwrite sibling coding agent configs, or require fragile Python/Node setups. **GGSP (Gemini Goose Studio Proxy)** delivers a **zero-dependency Rust + Tauri v2 desktop studio and local OpenAI-compatible proxy** engineered for sustained autonomous coding workflows:

- 🧠 **Dual-Tier Stealth Transport (`auto` / `cdp` / `http`):** Runs a persistent headless Chrome **CDP WebChannel (`processSession`)** bridge using your machine's authentic browser TLS/HTTP2 fingerprint, paired with a pure-Rust `rustls` HTTP/2 control plane, silent startup cookie auto-resync, and automatic fallback.
- ⚡ **3-Pillar Anti-Stall Engine (`Delta` + Dynamic Gemini Web `Skills` + `.txt`):** Combines **Stateful Multi-Turn Delta Sessions** (`60%–91%` per-turn payload savings with in-place tab reuse), **Dynamic Gemini Web Skills** (`/customize/skills`, cutting Turn-1 inline composer payload by up to **85.7%**), and **`.txt` Long-Context Attachment Fallback** (`> 20,000` chars).
- 🎛️ **Pro-NOC 3-Pillar Studio (9 Modular Pages + Headless Web Studio `/ui/`):** Full observability with live **ECharts** TTFT/TPS graphs, 5-hour & weekly quota tracking, **Gemini Web Chat Manager** (List / Rename / Bulk Delete), **1-Click Readiness Tester**, built-in **Chat Playground**, **Dependency Doctor + 1-Click Live CDP Self-Check**, and **5-Tab Harness Config Generator**.
- 🛠️ **Hardened Agentic Tool-Calling & Instant Disconnect Abort:** Recovers Gemini 4.x `Malformed function call:` outputs (Variants 1 & 2) with 32-char UTF-8 holdback, cuts off hallucinated post-tool turns, aborts upstream CDP generation in `<1 ms` on client disconnect, and enforces zero-retry protection on HTTP `429` / `AUTH_REQUIRED`.
- 🦢 **Non-Clobbering Multi-Proxy Goose, T3 Code & Tailscale QR:** Safely coexists alongside sibling local proxies (`gaistudio_pro`, `gccdp_colab`) by syncing only `custom_providers/gemini_web_pro.json` and scoped T3 Code caches (`acpRegistry_goose_gemini_web.json` + companion `acp-model-options-<sha256>.json`), with **6 Goose launch modes** and private Tailnet (`100.x.x.x`) QR pairing.
- 🛡️ **Fresh-Laptop Ready & Local-First OPSEC:** Bundles SQLite directly (`rusqlite` WAL `geminiwebproxy_cache.db`, self-healing with `:memory:` fallback, zero secrets/raw prompts), enforces loopback-only binding (`127.0.0.1`), outbound host allowlist firewall, OS file ACL hardening (`icacls` / `chmod 0600`), and automatic runtime secret redaction.

---

## 🆕 What's New in `v1.3.0`

- **Pro-NOC 3-Pillar Studio UI (9 Pages):** Modular navigation across **Gemini Web & CDP** (*Dashboard*, *Accounts & Chrome CDP*, *Model/Anti-Stall ALV Catalog*, *Gemini Chat Manager*), **Local API Gateway** (*OpenAI Proxy, Readiness Tester, Playground, 5-Tab Config Generator incl. Goose / T3 Code / OpenCode / cURL / Python SDK*), and **Global System** (*Logs & Telemetry with LiveLogViewer & rotated logs*, *Dependency Doctor + 1-Click CDP Self-Check*, *Studio Preferences with Dark/Light/System + 5 Accent Palettes + Density*, *About*).
- **Dynamic Gemini Web Skills Migration (`/customize/skills`):** Updated Custom Gem offloading to Google's current Gemini Web Skills protocol (`full` + `tools_only` fallback) with TrustedHTML-safe editor clearing and in-place post-stop wind-down (`0` reloads / `0` stateful fallbacks).
- **Gemini Web Chat Manager (`MaZiqc` / `MUAZcd` / `GzXR5e`):** Browse, search, filter pinned chats, inline-rename (updated to live `MUAZcd` RPC), and bulk-delete conversations with isolated background CDP tab fallback.
- **Self-Healing SQLite WAL Cache (`geminiwebproxy_cache.db`):** Persistent per-profile telemetry (TTFT, TPS, token counters), discovery snapshots, and `Prune` / `Vacuum WAL` / `Clear` maintenance controls — zero collision with sibling proxies.
- **Headless Mode (`--headless`) & Dual-Mode Web Studio:** Run GGSP headlessly with loopback-only CSRF-guarded Web Studio served at `http://127.0.0.1:8000/ui/` (`GET /ui` → `308 /ui/`).
- **Non-Clobbering Goose & T3 Code Multi-Instance Sync:** Preserves global `active_provider` (opt-in toggle only) and updates strictly `gemini_web_pro` files and T3 Code scoped caches without touching sibling providers.

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10/11 (64-bit) with WebView2 (pre-installed on modern Windows) **or** macOS 13+ Apple Silicon (`arm64` / M1–M4), plus Google Chrome or Microsoft Edge for isolated profile sign-in and headless CDP transport.

### Windows 10 / 11 (`x64`)
1. Download **`gemini-web-proxy.exe`** from [**GitHub Releases → `v1.3.0`**](https://github.com/T77GHOIB/ggsp/releases/tag/v1.3.0) and place it in any folder.
2. Double-click **`gemini-web-proxy.exe`** and choose your storage mode on first launch (`OS AppData`, `Portable ./data/`, or `Custom Folder`).
3. Open **Accounts & Chrome CDP**, create a profile (or import-copy an existing isolated profile), sign in to [gemini.google.com/app](https://gemini.google.com/app) inside the isolated browser window, then click **Full Auto Launch**.

### macOS Apple Silicon (`arm64`)
1. Download **`GGSP_1.3.0_macos-arm64.dmg`** from [**GitHub Releases → `v1.3.0`**](https://github.com/T77GHOIB/ggsp/releases/tag/v1.3.0), open it, and drag **Gemini Web Proxy.app** into **Applications**.
2. Clear the macOS quarantine attribute once in Terminal before first launch *(required for unsigned/unnotarized community builds)*:
   ```bash
   xattr -cr "/Applications/Gemini Web Proxy.app"
   ```
3. Launch **Gemini Web Proxy.app**, select your storage mode, sign in inside **Accounts & Chrome CDP**, and click **Full Auto Launch**.

### 🔒 Verify Binary Integrity

| Release | Platform | File | Size | SHA-256 | Checksum Lookup |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`v1.3.0`** *(Latest)* | **Windows 10/11 (`x64`)** | [`gemini-web-proxy.exe`](https://github.com/T77GHOIB/ggsp/releases/download/v1.3.0/gemini-web-proxy.exe) | `30,203,392` bytes (`28.80 MiB`) | `F43CF295A6A04307E7043EC69CE3A19F6C10B97EEF576CCA89CFE43DC9C3F7EA` | [Verify SHA-256 on VirusTotal](https://www.virustotal.com/gui/file/f43cf295a6a04307e7043ec69ce3a19f6c10b97eef576cca89cfe43dc9c3f7ea) |
| **`v1.3.0`** *(Latest)* | **macOS Apple Silicon (`arm64`)** | [`GGSP_1.3.0_macos-arm64.dmg`](https://github.com/T77GHOIB/ggsp/releases/download/v1.3.0/GGSP_1.3.0_macos-arm64.dmg) | `10,401,116` bytes (`9.92 MiB`) | `1639A085BAB8DDA695B664FDCA37A300473CC6735F8CD970F121B1BE4F57750B` | [Verify SHA-256 on VirusTotal](https://www.virustotal.com/gui/file/1639a085bab8dda695b664fdca37a300473cc6735f8cd970f121b1be4f57750b) |
| **`v1.3.0`** | **Checksums** | [`SHA256SUMS.txt`](https://github.com/T77GHOIB/ggsp/releases/download/v1.3.0/SHA256SUMS.txt) | `180` bytes | — | — |

Verify locally before running:

```powershell
# Windows (PowerShell)
Get-FileHash .\gemini-web-proxy.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 GGSP_1.3.0_macos-arm64.dmg
```

> [!NOTE]
> Both `v1.3.0` artifacts are compiled natively in release mode via **Rust + Tauri v2** (with remapped build paths so zero host-local paths survive inside the shipped binaries) and verified via offline Rust unit suites (`94/94` tests, `0` Clippy warnings across Windows x64 and macOS `aarch64-apple-darwin`) plus `--smoke-test`. Always confirm your local SHA-256 matches [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **🧠 Dual-Tier Stealth Transport** | Routes turns through authentic headless Chrome CDP or pure-Rust HTTP/2 | Configurable `auto` / `cdp` / `http` modes, BotGuard real-UA launch, silent startup CDP cookie auto-resync (single-Chrome reuse), HTTP/2 fallback |
| **🔗 Stateful Multi-Turn Delta** | Resumes active conversations incrementally instead of resending history | SHA-256 prefix matching (`LRU 4`, `1800s` TTL, max `50` turns), in-place post-stop wind-down & tab reuse (`0` reloads), automatic stateless fallback |
| **💎 Dynamic Gemini Web Skills** | Offloads system prompts & tool schemas to Gemini Web `/customize/skills` | `full` + `tools_only` fallback, cuts Turn-1 inline composer payload up to **85.7%**, never modifies global Saved Info/Memory, cooldown circuit-breaker |
| **💬 Gemini Web Chat Manager** | Lists, searches, renames, and bulk-deletes Gemini Web chats from Studio | Live `MaZiqc` / `MUAZcd` / `GzXR5e` RPCs with isolated background CDP tab fallback, pinned filter, confirmation modal |
| **📎 `.txt` Context Fallback** | Prevents editor DOM freezes and oversized `f.req` stalls in stateless mode | Splits prompts above threshold (default `20,000` chars, configurable `>= 1,000`) into `conversation_context.txt` staged after Vision images |
| **🛠️ Hardened Tool & Stall Engine** | Streams reliable OpenAI tool calls for Goose, T3 Code, OpenCode & Cline | `Malformed function call:` Variants 1 & 2 rescue, 32-char boundary holdback, `<1 ms` disconnect abort, zero-retry on `429`/`AUTH_REQUIRED`, `<5 ms` local titles |
| **👁️ Native 4K Vision Pipeline** | Forwards multi-image screenshots cleanly across CDP and HTTP turns | `64 MB` proxy body limit, up to 4 images (`<= 10 MB` each), SHA-256 upload dedup (`30 min` TTL), CDP paste tracking, `[cite: <filename>]` mapping |
| **📊 Pro-NOC Studio & SQLite WAL** | Real-time ECharts telemetry, Doctor, Playground & persistent cache DB | Bundled `geminiwebproxy_cache.db`, 5h/Weekly quota cards, 1-Click Readiness Test, 1-Click Live CDP Self-Check, `LiveLogViewer`, Dark/Light + 5 Accents |
| **🦢 Goose, T3 Code & Tailscale QR** | Non-clobbering multi-proxy harness sync + private mobile QR bridge | 6 Goose launch modes, opt-in global default toggle, scoped T3 Code cache refresh (`<id>.json` + `acp-model-options-<sha256>.json`), `100.x.x.x` QR |

---

## 💻 Fresh-Laptop Portability & Self-Healing Cache

GGSP `v1.3.0` is built to run cleanly on any fresh Windows or macOS machine without manual setup:
- **Zero External Database or Runtime Dependencies:** SQLite (`rusqlite` `bundled`) and TLS (`rustls`) are statically compiled into the binary — no Python, Node.js, or system `sqlite3.dll` required.
- **Automatic First-Run Provisioning:** On first launch, GGSP creates its storage root automatically (`%APPDATA%\GeminiWebProxy` on Windows, `~/Library/Application Support/GeminiWebProxy` on macOS, or portable `./data/`) along with `bootstrap_config.json`, rotated logs, and `geminiwebproxy_cache.db`.
- **Self-Healing SQLite WAL Cache:** If `geminiwebproxy_cache.db` is ever missing, corrupted, or placed on a read-only path, GGSP automatically recreates a fresh WAL database or falls back gracefully to in-memory SQLite (`:memory:`) with zero startup crash. The cache stores **only** non-secret telemetry metadata and discovery snapshots — never cookies, tokens, API keys, or raw prompts.

---

## 🧠 Architecture & Anti-Stall Engine

```mermaid
flowchart LR
    C["Client / Goose / T3 Code / IDE"] -->|"OpenAI HTTP / SSE (127.0.0.1:8000)"| P["Loopback Proxy Router (64 MB Limit)"]
    P -->|"Hash Prefix & Threshold Check"| A["Anti-Stall Engine (Delta / Skills / .txt)"]
    A -->|"Primary: auto or cdp"| CDP["Headless Chrome CDP Bridge (WebChannel)"]
    A -->|"Fallback or http mode"| HTTP["Pure-Rust HTTP/2 Client (rustls)"]
    CDP -->|"Allowlisted Hosts"| G["Gemini Web App"]
    HTTP -->|"Allowlisted Hosts + hNvQHb Probes"| G
    G -->|"Frames + Vision / Tool Calls"| R["SSE Tool-Call Rescue & Secret Redactor"]
    R -->|"Redacted Stream + Usage"| C
    P -.->|"Non-Secret Telemetry Metadata"| DB["Bundled SQLite WAL (geminiwebproxy_cache.db)"]
```

1. **Stateful Multi-Turn Delta Sessions (`Delta`):** Hashes canonical message prefixes (`system + tools` & prior conversation turns). Matching continuations reuse the active HTTP `ChatSession` or keep the CDP browser tab on `/app/<cid>` in place (with automatic in-place post-stop wind-down), transmitting only the newest user message or tool output.
2. **Dynamic Gemini Web Skills (`Skills`):** Keeps repetitive system prompts and tool schemas inside a workspace-managed Gemini Web Skill (`/customize/skills`) cached by SHA-256 hash (`full` or `tools_only` fallback). Never modifies global Gemini *Saved Info*, and drops back cleanly to inline instructions via cooldown circuit-breaker if restricted.
3. **`.txt` Long-Context Attachment Fallback (`Txt`):** When running stateless above `20,000` characters, GGSP moves the large flattened history into a temporary `conversation_context.txt` upload staged after any Vision images, preventing composer DOM lag while keeping `[cite: 1..N]` image indices intact.

---

## 🦢 Goose, T3 Code & Tailscale Orchestration

Select your preferred workflow in **OpenAI Proxy & Harness** and click **Full Auto Launch**:

| Launch Mode | Target Process & Network Bind | Best For |
| :--- | :--- | :--- |
| **`desktop`** | Launches **Goose Desktop** against `127.0.0.1:8000/v1` | Local workstation coding sessions |
| **`web-local`** | Starts **Goose Web Bridge** strictly on `127.0.0.1` | Local browser UI access |
| **`web-tailscale`** | Binds strictly to private Tailnet IPv4 (`100.x.x.x`) + QR code *(optional opt-in `tailscale serve`)* | Controlling your PC agent securely from a phone or tablet |
| **`desktop+web-local`** | Launches Goose Desktop + local Web Bridge together | Dual desktop + browser monitoring |
| **`desktop+web-tailscale`** | Launches Goose Desktop + private Tailnet Web QR Bridge | Seamless desk-to-mobile handoff over private Tailscale VPN |
| **`none`** | Runs the OpenAI-compatible proxy server only | T3 Code, OpenCode, Cursor, Cline, Continue, or custom SDK scripts |

> [!IMPORTANT]
> Remote web modes bind strictly to your private Tailscale VPN IP (`100.x.x.x`) or loopback (`127.0.0.1`). GGSP rejects `0.0.0.0` binds and **never** invokes `tailscale funnel` to expose your machine to the public internet. Multi-proxy setups (e.g. parallel T3 Code Goose instances) are protected by non-clobbering sync and scoped cache invalidation.

---

## 🔌 OpenAI API Compatibility, `--headless` & `--smoke-test`

Point **Goose**, **T3 Code**, **OpenCode**, **Cline**, **Continue**, or any OpenAI SDK client to:

```text
Base URL   : http://127.0.0.1:8000/v1
Web Studio : http://127.0.0.1:8000/ui/
API Key    : <Your Local Proxy API Key shown in GGSP Studio>
Endpoints  : GET /v1/models | POST /v1/chat/completions | GET /health | POST /admin/shutdown
```

- **`GET /health`** reports `"version": "1.3.0"`, active transport state (`transport_mode`, `active_transport`, `cdp_bridge_active`), masked account email, SQLite WAL cache status, and live anti-stall telemetry counters (`stateful_delta_hits`, `stateful_fallbacks`, `custom_gem_status`, `txt_context_fallbacks_used`).
- **`--headless` CLI Mode:** Boots the local proxy, CDP bridge, and loopback Web Studio API without opening a native desktop window (ideal for background daemon or remote T3 Code workflows).
- **`--smoke-test` Verification:** Boots the local proxy cleanly, verifies `/health`, enforces fail-closed `401` on unauthorized `/v1/models`, checks `<5 ms` local title generation, and exits cleanly:

```powershell
# Windows
cmd /c ".\gemini-web-proxy.exe --smoke-test"
```

```bash
# macOS
"/Applications/Gemini Web Proxy.app/Contents/MacOS/gemini-web-proxy" --smoke-test
```

---

## 🛡️ Security, OPSEC & Privacy Guarantees

- **Strict Loopback Binding (`127.0.0.1` Only):** Both the OpenAI HTTP proxy and CSRF-guarded Studio API refuse wildcard (`0.0.0.0`, `::`) and non-loopback peer connections.
- **Outbound Host Allowlist Firewall:** Validates every outbound request and HTTP redirect hop against official Google domains and loopback before leaving the process.
- **Zero Personal Browser SQLite Scraping:** Uses dedicated isolated Chrome/Edge profiles (`--user-data-dir`) and loopback-only CDP WebSockets; Win32 Job Objects ensure only the exact spawned headless Chrome PID tree is terminated (never touching your personal browser).
- **User-Only File ACLs:** Locks down local `.env` session snapshots, profile folders, and Goose `secrets.yaml` using `icacls` (Windows) and `chmod 0600` / `0700` (macOS).
- **Automatic Runtime Secret Redaction & Email Masking:** Masks authentication cookies, bearer tokens, `SNlM0e`/`at` tokens, API keys (`<REDACTED:len=N>`), and account emails (`ab***@gmail.com`) across UI logs, `proxy_lastrun.log`, `/health`, and diagnostics.
- **Binary-Only Distribution:** This repository distributes only verified compiled release binaries, checksums, and documentation — zero source code, bundled credentials, cookies, telemetry, or personal paths.

---

## 📄 License & Disclaimer

Licensed under the [MIT License](./LICENSE).

GGSP is an independent personal productivity tool built to bridge your own authenticated Gemini Web session into local OpenAI-compatible developer tools. It is **not affiliated with, endorsed by, or sponsored by Google LLC or Block, Inc. (Goose)**. Use responsibly in accordance with your account's terms of service.
