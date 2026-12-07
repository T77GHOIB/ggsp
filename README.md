<div align="center">

# 🚀 GGSP — Gemini Goose Studio Proxy

### **Turn Your Google AI Pro Subscription Into a Fast Local OpenAI Agentic API — 1-Click 8-Step Workflow Automation, Standby-on-Launch Control, Pro-NOC 3-Pillar Studio, Dual-Tier Headless CDP, Self-Healing SQLite Cache & Multi-Instance Goose / T3 Code Orchestration.**

[![Download v1.4.0](https://img.shields.io/badge/Download-v1.4.0_(Win64_%7C_macOS_arm64)-1f6feb?style=for-the-badge)](https://github.com/T77GHOIB/ggsp/releases/tag/v1.4.0)
[![Platform](https://img.shields.io/badge/Platform-Windows_x64_%7C_macOS_arm64-0078D6?style=for-the-badge)](#-download--installation)
[![Built With](https://img.shields.io/badge/Built_With-Rust_%2B_Tauri_v2-DEA584?style=for-the-badge&logo=rust)](#-architecture--anti-stall-engine)
[![Workflow](https://img.shields.io/badge/Automation-8--Step_Workflow_Engine-8B5CF6?style=for-the-badge)](#-1-click-workflow-automation-8-step-pipeline)
[![Storage](https://img.shields.io/badge/Cache-Self--Healing_SQLite_WAL-0EA5E9?style=for-the-badge)](#-cross-laptop-portability--self-healing-cache)
[![Bind](https://img.shields.io/badge/Bind-127.0.0.1_Loopback_Only-16A34A?style=for-the-badge)](#-security-opsec--privacy-guarantees)
[![License](https://img.shields.io/badge/License-MIT-64748B?style=for-the-badge)](#-license--disclaimer)

**Native Rust + Tauri v2 Standalone Binaries (`v1.4.0`) · Standby-on-Launch · Automatic Browser Fallback · Zero External Runtime Dependencies · Zero Cloud Telemetry**

[⬇️ Download v1.4.0](https://github.com/T77GHOIB/ggsp/releases/tag/v1.4.0) · [What's New](#-whats-new-in-v140) · [Workflow Automation](#-1-click-workflow-automation-8-step-pipeline) · [Capabilities](#-key-capabilities-at-a-glance) · [Anti-Stall Architecture](#-architecture--anti-stall-engine) · [SHA-256 Verification](#-verify-binary-integrity)

</div>

---

## 🔥 Why GGSP?

Most web-to-API bridges stall mid-stream, resend bloated ~15–65 KB tool prompts on every turn, auto-start background daemons unexpectedly on launch, break when copied to another laptop, or require fragile Python/Node runtimes. **GGSP (Gemini Goose Studio Proxy)** delivers a **single-file, zero-dependency Rust + Tauri v2 desktop studio and local OpenAI-compatible proxy** engineered for reliable autonomous coding workflows:

- 🔀 **1-Click 8-Step Workflow Automation:** Visual animated DAG pipeline with live per-step status (`Pending` / `Running` / `Waiting Sign-In` / `Completed` / `Failed` / `Skipped`), Human-in-the-Loop Google Sign-In pause/resume, and an expandable **Per-Step Status & Error Log Inspector** holding up to 40 secret-redacted diagnostic lines per step.
- ⏸️ **Strict Standby-on-Launch Control:** Opening GGSP **never** starts the local OpenAI proxy (`127.0.0.1:8000`), Chrome CDP, or Goose automatically. Services stay cleanly in Standby until you explicitly trigger **Workflow Automation**, **Start Proxy**, or **Full Auto Launch**.
- 🧠 **Dual-Tier Stealth Transport (`auto` / `cdp` / `http`):** Runs a persistent headless Chrome **CDP WebChannel (`processSession`)** bridge using your machine's authentic browser TLS/HTTP2 fingerprint, paired with a pure-Rust `rustls` HTTP/2 control plane, silent cookie auto-resync, and automatic fallback.
- ⚡ **3-Pillar Anti-Stall Engine (`Delta` + Dynamic Gemini Web `Skills` + `.txt`):** Combines **Stateful Multi-Turn Delta Sessions** (`60%–91%` per-turn payload savings with in-place tab reuse), **Dynamic Gemini Web Skills** (`/customize/skills`, cutting Turn-1 inline composer payload by up to **85.7%**), and **`.txt` Long-Context Attachment Fallback** (`> 20,000` chars).
- 🧭 **Standalone Embedded UI, WebView2 Upgrade Stamp Purge & Automatic Browser Fallback:** Compiles the entire Studio frontend directly into the binary with deterministic cache-stamp purging on upgrades — and automatically falls back to your default web browser (`http://127.0.0.1:<port>/ui/` or explicit `--browser` flag) if Edge WebView2 is unavailable.
- 🛡️ **Cross-Laptop Ready & Local-First OPSEC:** Self-healing bundled SQLite cache (`WAL -> DELETE -> Temp -> :memory:`), automatic missing-drive/read-only path recovery, loopback-only binding (`127.0.0.1`), outbound host allowlist firewall, OS file ACL hardening (`icacls` / `chmod 0600`), and runtime secret redaction.

---

## 🆕 What's New in `v1.4.0`

- **1-Click Workflow Automation Menu (`Workflow Automation` Page):** New 8-step automated orchestration pipeline (`01 Profile & Browser` → `02 Chrome CDP & Auth` → `03 Proxy Engine Start` → `04 Live CDP Self-Check` → `05 Loopback & ACL Guard` → `06 Readiness Verification` → `07 Harness Sync` → `08 Launch Target`) featuring an interactive SVG graph, collapsible 4-section configuration drawer, Human-in-the-Loop Sign-In resume, clean cancellation, and an expandable **Per-Step Status & Error Log Inspector** with copy/filter actions for every step.
- **Strict Standby-on-Launch Behavior:** Removed automatic proxy/CDP/Goose launch on GUI startup (`auto_launch_on_startup` permanently enforced to `false`). Opening GGSP lands cleanly in Standby until explicitly triggered by the user.
- **Cross-Laptop Self-Healing Storage & Cache (`geminiwebproxy_cache.db`):** Hardened for copying across laptops, exFAT/SMB/OneDrive folders, and read-only directories — validates drive-root accessibility & write permissions on startup, migrates legacy cache schemas automatically, sets `PRAGMA busy_timeout = 5000` before `WAL -> DELETE -> Temp -> :memory:` fallback, and redirects logs to OS Temp when the preferred folder is unwritable.
- **3-Layer WebView2 Upgrade Stamp Purge & Automatic Browser Fallback:** Embedded `dist/` UI directly inside the executable with a deterministic FNV-1a build fingerprint (`GGSP_UI_BUILD_ID`), strict `Cache-Control: no-store` HTML headers, automatic `.ggsp_ui_build_stamp` stale WebView2 HTTP/Code/GPU/ServiceWorker cache purge (preserving `Local Storage`/`IndexedDB`), automatic default-browser fallback on WebView2 startup failure, explicit `--browser` CLI launch mode, and redirection-safe Win32 console attachment for CLI flags.
- **Refreshed GGSP Emblem Icon:** Updated Windows `.ico`, macOS `.icns`, desktop window icons, and Web Studio favicon/logo with the new high-contrast GGSP metallic squircle emblem.

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10/11 (64-bit) — *uses built-in Edge WebView2 or automatically falls back to your default browser* — **or** macOS 13+ Apple Silicon (`arm64` / M1–M4), plus Google Chrome or Microsoft Edge for isolated profile sign-in and headless CDP transport.

### Windows 10 / 11 (`x64`)
1. Download **`gemini-web-proxy.exe`** from [**GitHub Releases → `v1.4.0`**](https://github.com/T77GHOIB/ggsp/releases/tag/v1.4.0) and place it in any folder (zero `.bat` wrappers or extra DLLs needed).
2. Double-click **`gemini-web-proxy.exe`** — GGSP opens cleanly in **Standby** mode without starting the proxy automatically. *(Optional: run `gemini-web-proxy.exe --browser` to open Web Studio directly in your default browser.)*
3. Open **Workflow Automation** (for 1-click guided setup with per-step status & error logs) or **Accounts & Chrome CDP** to sign in to [gemini.google.com/app](https://gemini.google.com/app) inside the isolated profile, then trigger the proxy whenever you are ready.

### macOS Apple Silicon (`arm64`)
1. Download **`GGSP_1.4.0_macos-arm64.dmg`** from [**GitHub Releases → `v1.4.0`**](https://github.com/T77GHOIB/ggsp/releases/tag/v1.4.0), open it, and drag **Gemini Web Proxy.app** into **Applications**.
2. Clear the macOS quarantine attribute once in Terminal before first launch *(required for unsigned/unnotarized community builds)*:
   ```bash
   xattr -cr "/Applications/Gemini Web Proxy.app"
   ```
3. Launch **Gemini Web Proxy.app** (starts cleanly in **Standby** mode), then run **Workflow Automation** or configure your profile under **Accounts & Chrome CDP**.

### 🔒 Verify Binary Integrity

| Release | Platform | File | Size | SHA-256 | Checksum Lookup |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`v1.4.0`** *(Latest)* | **Windows 10/11 (`x64`)** | [`gemini-web-proxy.exe`](https://github.com/T77GHOIB/ggsp/releases/download/v1.4.0/gemini-web-proxy.exe) | `33,254,912` bytes (`31.71 MiB`) | `4AC29009D36A582E6107C8DD4BAFDE0FBA43D622354A5FD9F6A252A17A78E6CF` | [Verify SHA-256 on VirusTotal](https://www.virustotal.com/gui/file/4ac29009d36a582e6107c8dd4bafde0fba43d622354a5fd9f6a252a17a78e6cf) |
| **`v1.4.0`** *(Latest)* | **macOS Apple Silicon (`arm64`)** | [`GGSP_1.4.0_macos-arm64.dmg`](https://github.com/T77GHOIB/ggsp/releases/download/v1.4.0/GGSP_1.4.0_macos-arm64.dmg) | `16,870,842` bytes (`16.09 MiB`) | `E8DCE97A7414B0931A24B75A78848CEB797435EFBA785070EA98D6E845CD7133` | [Verify SHA-256 on VirusTotal](https://www.virustotal.com/gui/file/e8dce97a7414b0931a24b75a78848ceb797435efba785070ea98d6e845cd7133) |
| **`v1.4.0`** | **Checksums** | [`SHA256SUMS.txt`](https://github.com/T77GHOIB/ggsp/releases/download/v1.4.0/SHA256SUMS.txt) | `180` bytes | — | — |

Verify locally before running:

```powershell
# Windows (PowerShell)
Get-FileHash .\gemini-web-proxy.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 GGSP_1.4.0_macos-arm64.dmg
```

> [!NOTE]
> Both `v1.4.0` artifacts are compiled natively in release mode via **Rust + Tauri v2** with `--remap-path-prefix` (zero host-local build paths survive inside the shipped binaries) and verified across **99/99 Rust unit tests**, **9/9 Vitest UI tests**, **0 Clippy warnings** on both Windows `x86_64-pc-windows-msvc` and macOS `aarch64-apple-darwin`, plus native `--smoke-test` verification on both platforms. Always confirm your local SHA-256 matches [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## 🔀 1-Click Workflow Automation (8-Step Pipeline)

Instead of manually stepping through profile setup, sign-in, proxy boot, CDP checks, and harness syncing, **Workflow Automation** runs and tracks every stage transparently:

```mermaid
flowchart LR
    S1["01 Profile & Browser Check"] --> S2["02 Chrome CDP & Auth"]
    S2 --> S3["03 Proxy Engine Start"]
    S3 --> S4["04 Live CDP Self-Check"]
    S4 --> S5["05 Loopback & ACL Guard"]
    S5 --> S6["06 Readiness Verify"]
    S6 --> S7["07 Harness Sync"]
    S7 --> S8["08 Launch Target"]
```

- **Human-in-the-Loop Sign-In Pause:** If your isolated Chrome profile needs Google authentication, Step `02` pauses cleanly (`Waiting User`), opens the isolated browser window, and lets you click **Resume After Sign-In** without restarting the pipeline.
- **Per-Step Status & Isolated Error Logs:** Every step (`01`–`08`) exposes its live status badge, elapsed duration, summary message, and an expandable **Error Log Inspector** (`<= 40` secret-redacted diagnostic lines per step) with 1-click **Copy Error Log** and **Filter Main Log** controls.
- **Configurable Fail-Fast or Continue-on-Error:** Toggle individual optional stages (Live CDP Self-Check, ACL Audit, Readiness Test, Goose / T3 Code Sync, Auto-Launch target) and choose whether to halt immediately on the first error or continue remaining stages while capturing full per-step diagnostics.

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **🔀 1-Click Workflow Automation** | Orchestrates all 8 setup, verification & launch steps automatically | Interactive SVG DAG, Human-in-the-Loop Sign-In pause/resume, Per-Step Status & Error Log Inspector, cancel-safe PID cleanup |
| **⏸️ Standby-on-Launch & Browser Fallback** | Keeps services stopped until triggered & guarantees UI access anywhere | Zero surprise background proxy on open, 3-layer WebView2 upgrade stamp purge, compiled-in embedded UI, automatic default-browser fallback (`--browser`) |
| **🧠 Dual-Tier Stealth Transport** | Routes turns through authentic headless Chrome CDP or pure-Rust HTTP/2 | Configurable `auto` / `cdp` / `http` modes, BotGuard real-UA launch, silent CDP cookie auto-resync, HTTP/2 fallback |
| **🔗 Stateful Multi-Turn Delta** | Resumes active conversations incrementally instead of resending history | SHA-256 prefix matching (`LRU 4`, `1800s` TTL, max `50` turns), in-place post-stop wind-down & tab reuse (`0` reloads), automatic stateless fallback |
| **💎 Dynamic Gemini Web Skills** | Offloads system prompts & tool schemas to Gemini Web `/customize/skills` | `full` + `tools_only` fallback, cuts Turn-1 inline composer payload up to **85.7%**, never modifies global Saved Info/Memory, cooldown circuit-breaker |
| **💬 Gemini Web Chat Manager** | Lists, searches, renames, and bulk-deletes Gemini Web chats from Studio | Live `MaZiqc` / `MUAZcd` / `GzXR5e` RPCs with isolated background CDP tab fallback, pinned filter, confirmation modal |
| **📎 `.txt` Context Fallback** | Prevents editor DOM freezes and oversized `f.req` stalls in stateless mode | Splits prompts above threshold (default `20,000` chars, configurable `>= 1,000`) into `conversation_context.txt` staged after Vision images |
| **🛠️ Hardened Tool & Stall Engine** | Streams reliable OpenAI tool calls for Goose, T3 Code, OpenCode & Cline | `Malformed function call:` Variants 1 & 2 rescue, 32-char boundary holdback, `<1 ms` disconnect abort, zero-retry on `429`/`AUTH_REQUIRED`, `<5 ms` local titles |
| **👁️ Native 4K Vision Pipeline** | Forwards multi-image screenshots cleanly across CDP and HTTP turns | `64 MB` proxy body limit, up to 4 images (`<= 10 MB` each), SHA-256 upload dedup (`30 min` TTL), CDP paste tracking, `[cite: <filename>]` mapping |
| **📊 Pro-NOC Studio & SQLite Cache** | Real-time ECharts telemetry, Doctor, Playground & persistent cache DB | 10 modular pages, bundled `geminiwebproxy_cache.db`, 5h/Weekly quota cards, Dependency Doctor (incl. WebView2/WKWebView), `LiveLogViewer`, Dark/Light + 5 Accents |
| **🦢 Goose, T3 Code & Tailscale QR** | Non-clobbering multi-proxy harness sync + private mobile QR bridge | 6 Goose launch modes, opt-in global default toggle, scoped T3 Code cache refresh (`<id>.json` + `acp-model-options-<sha256>.json`), `100.x.x.x` QR |

---

## 💻 Cross-Laptop Portability & Self-Healing Cache

GGSP `v1.4.0` is engineered to run seamlessly even when moved to a brand-new Windows or macOS laptop, an external drive, or a restricted folder:
- **Zero External Database, Web Assets, or Runtime Dependencies:** SQLite (`rusqlite` `bundled`), TLS (`rustls`), and the entire React Studio frontend (`dist/`) are compiled directly into the standalone binary — no Python, Node.js, `.bat` wrapper, or system `sqlite3.dll` required.
- **Automatic Missing-Drive & Read-Only Path Recovery:** If a copied `bootstrap_config.json` points to a drive letter or directory that does not exist (or lacks write permissions) on the new laptop, GGSP detects it automatically (`is_path_root_accessible` + write probe) and recovers cleanly to a writable OS AppData / `%LOCALAPPDATA%` / Temp folder for storage, `goose_web_dir`, and rotated logs.
- **3-Tier Self-Healing SQLite Cache (`geminiwebproxy_cache.db`):** Configures `PRAGMA busy_timeout = 5000` before attempting `WAL` mode, falls back cleanly to `DELETE` journal mode on exFAT/SMB/OneDrive mounts, runs `PRAGMA quick_check(1)` + write probes, migrates legacy schemas automatically, and degrades safely across 3 tiers (`primary recreate -> OS Temp DB -> :memory:`) so cache errors can never block startup. Stores **zero** cookies, tokens, API keys, or raw prompts.
- **3-Layer WebView2 Upgrade Hygiene & Fallback Browser:** Automatically purges stale Edge WebView2 HTTP/Code/GPU/ServiceWorker disk caches when upgrading versions (preserving user settings in `Local Storage`/`IndexedDB`), serves HTML with `Cache-Control: no-store`, and automatically launches Web Studio in your default browser if Edge WebView2 fails to initialize.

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
    P -.->|"Non-Secret Telemetry Metadata"| DB["Self-Healing SQLite (geminiwebproxy_cache.db)"]
```

1. **Stateful Multi-Turn Delta Sessions (`Delta`):** Hashes canonical message prefixes (`system + tools` & prior conversation turns). Matching continuations reuse the active HTTP `ChatSession` or keep the CDP browser tab on `/app/<cid>` in place (with automatic in-place post-stop wind-down), transmitting only the newest user message or tool output.
2. **Dynamic Gemini Web Skills (`Skills`):** Keeps repetitive system prompts and tool schemas inside a workspace-managed Gemini Web Skill (`/customize/skills`) cached by SHA-256 hash (`full` or `tools_only` fallback). Never modifies global Gemini *Saved Info*, and drops back cleanly to inline instructions via cooldown circuit-breaker if restricted.
3. **`.txt` Long-Context Attachment Fallback (`Txt`):** When running stateless above `20,000` characters, GGSP moves the large flattened history into a temporary `conversation_context.txt` upload staged after any Vision images, preventing composer DOM lag while keeping `[cite: 1..N]` image indices intact.

---

## 🦢 Goose, T3 Code & Tailscale Orchestration

Trigger orchestration via **Workflow Automation** or select your target mode in **OpenAI Proxy & Harness**:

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

## 🔌 OpenAI API Compatibility & CLI Modes

Point **Goose**, **T3 Code**, **OpenCode**, **Cline**, **Continue**, or any OpenAI SDK client to:

```text
Base URL   : http://127.0.0.1:8000/v1
Web Studio : http://127.0.0.1:8000/ui/
API Key    : <Your Local Proxy API Key shown in GGSP Studio>
Endpoints  : GET /v1/models | POST /v1/chat/completions | GET /health | POST /admin/shutdown
```

| CLI Flag | Behavior |
| :--- | :--- |
| *(no flags)* | Launches native desktop Studio in **Standby** mode (auto-falls back to default browser if WebView2 fails) |
| `--browser` | Boots loopback Standby Web Studio (`127.0.0.1:<port>/ui/`) and opens it directly in your default web browser |
| `--headless` / `--proxy-only` | Runs local proxy, CDP bridge & CSRF-guarded Web Studio headlessly without opening a desktop window |
| `--smoke-test` | Runs offline loopback verification (`/health`, `401` auth guard, `<5 ms` local title, `/admin/shutdown`) and exits |
| `--version` / `--help` | Prints version, embedded UI build fingerprint (`ui-build=<hash>`), and CLI usage |

```powershell
# Windows verification
cmd /c ".\gemini-web-proxy.exe --version"
cmd /c ".\gemini-web-proxy.exe --smoke-test"
```

```bash
# macOS verification
"/Applications/Gemini Web Proxy.app/Contents/MacOS/gemini-web-proxy" --version
"/Applications/Gemini Web Proxy.app/Contents/MacOS/gemini-web-proxy" --smoke-test
```

---

## 🛡️ Security, OPSEC & Privacy Guarantees

- **Strict Loopback Binding (`127.0.0.1` Only):** Both the OpenAI HTTP proxy and CSRF-guarded Studio/Workflow API refuse wildcard (`0.0.0.0`, `::`) and non-loopback peer connections.
- **Outbound Host Allowlist Firewall:** Validates every outbound request and HTTP redirect hop against official Google domains and loopback before leaving the process.
- **Zero Personal Browser SQLite Scraping:** Uses dedicated isolated Chrome/Edge profiles (`--user-data-dir`) and loopback-only CDP WebSockets; Win32 Job Objects ensure only the exact spawned headless Chrome PID tree is terminated (never touching your personal browser).
- **User-Only File ACLs:** Locks down local `.env` session snapshots, profile folders, and Goose `secrets.yaml` using `icacls` (Windows) and `chmod 0600` / `0700` (macOS).
- **Automatic Runtime Secret Redaction & Email Masking:** Masks authentication cookies, bearer tokens, `SNlM0e`/`at` tokens, API keys (`<REDACTED:len=N>`), and account emails (`ab***@gmail.com`) across UI logs, Workflow per-step error logs, `proxy_lastrun.log`, `/health`, and diagnostics.
- **Binary-Only Distribution:** This repository distributes only verified compiled release binaries, checksums, and documentation — zero source code, bundled credentials, cookies, telemetry, or personal paths.

---

## 📄 License & Disclaimer

Licensed under the [MIT License](./LICENSE).

GGSP is an independent personal productivity tool built to bridge your own authenticated Gemini Web session into local OpenAI-compatible developer tools. It is **not affiliated with, endorsed by, or sponsored by Google LLC or Block, Inc. (Goose)**. Use responsibly in accordance with your account's terms of service.
