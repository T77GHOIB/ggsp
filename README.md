# 🚀 GGSP — Turn Your Google AI Pro Subscription Into a Local OpenAI Agentic API (Zero Extra API Bills!)

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20arm64-0078D6?style=for-the-badge)](https://github.com/T77GHOIB/ggsp/releases/latest)
[![Built With](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-DEA584?style=for-the-badge&logo=rust)](#why-ggsp)
[![API](https://img.shields.io/badge/API-OpenAI%20Compatible-10A37F?style=for-the-badge)](#quick-start-60-seconds)
[![Security](https://img.shields.io/badge/Bind-127.0.0.1%20Loopback%20Only-16A34A?style=for-the-badge)](#security--opsec-guarantees)
[![Release](https://img.shields.io/badge/Release-v1.2.0-6366F1?style=for-the-badge)](https://github.com/T77GHOIB/ggsp/releases/latest)
[![VirusTotal Windows](https://img.shields.io/badge/VirusTotal%20Win64-0%2F68%20Clean-16A34A?style=for-the-badge)](https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45)
[![VirusTotal macOS](https://img.shields.io/badge/VirusTotal%20macOS-0%2F60%20Clean-16A34A?style=for-the-badge)](https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5)

> **Stop burning $100+/month on per-token LLM API bills when you already pay for Google AI Pro.**
>
> **GGSP (Gemini Goose Studio Proxy)** is a blazing-fast, single-executable **Rust + Tauri v2** desktop studio that turns your existing Gemini Web session into a rock-solid, local **OpenAI-compatible Agentic API (`http://127.0.0.1:8000/v1`)** — with **full tool-calling, native 4K Vision, anti-stall stateful multi-turn delta sessions, live quota tracking, and 1-click Goose Desktop + Mobile Web/Tailscale orchestration.**

<p align="center">
  <img src="assets/dashboard-preview.png" alt="GGSP Dashboard & Quota Preview" width="100%" />
</p>
<p align="center">
  <em>Live Dashboard: Dual-tier CDP WebChannel transport, anti-stall session telemetry, real-time 5-hour &amp; weekly quota metrics, redacted activity feed, and 1-click Goose Desktop + Web QR Bridge.</em>
</p>

---

## ✨ What's New in `v1.2.0` (Anti-Stall & System Instructions Upgrade)

- **Stateful Multi-Turn Delta Sessions (Auto-Fallback):** Tracks conversation prefix hashes across turns; on matching continuations, HTTP resumes `ChatSession` (`cid`/`rid`/`rcid`/context token) and CDP reuses the active `/app/<cid>` tab in-place, sending only the newest user/tool delta. History edits, compaction, model/effort changes, or session errors automatically reset cleanly to stateless full-prompt mode.
- **Dynamic Custom Gem System Instructions (Safe Inline Fallback):** Offloads repetitive system prompts and tool definitions into a SHA-256 cached Custom Gem (`CNgdBe`/`oMH3Zd`/`kHv0Vd`) without polluting global Saved Info/Memory, and automatically enters a non-destructive inline fallback cooldown if restricted or over size caps.
- **`.txt` Long-Context Attachment Fallback:** When stateless prompts exceed `20,000` characters (configurable in UI), offloads the full conversation payload into a temporary `conversation_context.txt` attachment (staged cleanly after any Vision images) so editor DOM and payload limits do not stall generation.
- **Live Anti-Stall Telemetry & Controls (`v1.2.0`):** Dashboard displays real-time **Anti-Stall Engine** pills (`Delta`, `Gem`, `Txt`), **Model, Extensions & Goose** adds hot-synced toggles & `.txt` threshold configuration, and `GET /health` exposes `"version": "1.2.0"` along with stateful/Gem/`.txt` counters.

---

## ⚡ Why GGSP?

Most web-to-API proxies break mid-stream, choke on long histories, leak cookies, or require messy Python environments. **GGSP is compiled to a native Rust + Tauri desktop binary** built specifically for heavy autonomous agent workflows:

- 🧠 **Dual-Tier Stealth Transport (`auto` / `cdp` / `http`)**
  Uses a persistent headless Chrome **CDP WebChannel (`processSession`)** bridge leveraging your machine's authentic browser TLS/HTTP2 fingerprint, paired with a pure-Rust `rustls` HTTP/2 control plane and automatic fallback.
- 🛠️ **Battle-Tested Agentic Tool-Calling & Anti-Stall Engine**
  Stateful multi-turn delta continuation, Dynamic Custom Gem system instructions, `.txt` long-context attachment fallback, SSE `<tool_call>` holdback with inline-backtick prose protection, hallucinated post-tool turn cutoff, MCP tool-name normalization, malformed JSON repair, 3-tier 1M-context compaction, and `<5 ms` local title generation.
- 👁️ **Native Multimodal Vision (Up to 64 MB Payloads)**
  Feed 1080p/4K screenshots directly from **Goose** (`read_image`) or OpenAI vision clients with pure-Rust SHA-256 upload deduplication and filename citation mapping.
- 🦢 **1-Click Goose Studio + Control Your PC Agent From Your Phone**
  Auto-configures **Goose Desktop** and **Goose Web UI** across **6 launch modes** (`desktop`, `web-local`, `web-tailscale`, `desktop+web-local`, `desktop+web-tailscale`, `none`) with instant **Tailscale private VPN QR code pairing** — zero public port forwarding, zero `tailscale funnel`.
- 📊 **Live Quota, Multi-Account & Reasoning Effort Control**
  Monitor 5-hour & weekly usage windows in real time, switch between multiple isolated Google AI Pro profiles, and tune **3-level reasoning effort** (`low` / `medium` / `high`) on supported models.
- 🪶 **Zero Dependencies, Truly Portable**
  No Python, no Node.js, no Docker, no system-wide clutter. Runs straight out of the box on Windows 10/11 and macOS Apple Silicon (M1–M4 / arm64).

---

## 📦 Download (`v1.2.0`)

> **Note:** This repository distributes **compiled release binaries via [GitHub Releases](https://github.com/T77GHOIB/ggsp/releases) only** (source code is kept private).

| Platform | Asset | Size | SHA-256 | VirusTotal (`v1.2.0`) |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10/11 (x64)** | [`gemini-web-proxy.exe`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/gemini-web-proxy.exe) | `23,867,392` bytes (`22.76 MiB`) | `958C50D974DA4A3809B46B738C2772134E713E04D648C46A4AD1E3EBD1B6EB45` | **`0/68`** ([Report](https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45)) |
| **macOS Apple Silicon (M1–M4 / `arm64`)** | [`GGSP_1.2.0_macos-arm64.dmg`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/GGSP_1.2.0_macos-arm64.dmg) | `8,640,928` bytes (`8.24 MiB`) | `8EF247F7320364D266D9E8A783ABF888B9E98DAC5AE9CCFA4EBE728A57424AE5` | **`0/60`** ([Report](https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5)) |

### Verify Integrity & VirusTotal Results (`v1.2.0`)

**Windows (PowerShell):**
```powershell
Get-FileHash .\gemini-web-proxy.exe -Algorithm SHA256
```

**macOS (Terminal):**
```bash
shasum -a 256 GGSP_1.2.0_macos-arm64.dmg
```

Expected checksums (also in [`SHA256SUMS.txt`](SHA256SUMS.txt) and [GitHub Release `v1.2.0`](https://github.com/T77GHOIB/ggsp/releases/tag/v1.2.0)):
```text
958C50D974DA4A3809B46B738C2772134E713E04D648C46A4AD1E3EBD1B6EB45  gemini-web-proxy.exe
8EF247F7320364D266D9E8A783ABF888B9E98DAC5AE9CCFA4EBE728A57424AE5  GGSP_1.2.0_macos-arm64.dmg
```

- **VirusTotal Windows (`v1.2.0`):** `0/68` security vendors flagged `gemini-web-proxy.exe` as malicious ([View Full VirusTotal Report](https://www.virustotal.com/gui/file/958c50d974da4a3809b46b738c2772134e713e04d648c46a4ad1e3ebd1b6eb45)).
- **VirusTotal macOS `arm64` (`v1.2.0`):** `0/60` security vendors flagged `GGSP_1.2.0_macos-arm64.dmg` as malicious ([View Full VirusTotal Report](https://www.virustotal.com/gui/file/8ef247f7320364d266d9e8a783abf888b9e98dac5ae9ccfa4ebe728a57424ae5)).

---

## 🚀 Quick Start (60 Seconds)

### Windows
1. **Download** [`gemini-web-proxy.exe`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/gemini-web-proxy.exe) and place it anywhere on your Windows 10/11 PC.
   *(WebView2 Runtime is already built into Windows 11 and modern Windows 10.)*
2. **Double-click `gemini-web-proxy.exe`** and choose your storage mode on first launch (`OS AppData`, `Portable ./data/`, or `Custom Folder`).
3. **Sign In Safely (No Cookie Scraping):**
   Go to **Accounts & Profiles**, create a profile, and sign in to [gemini.google.com/app](https://gemini.google.com/app) inside the isolated browser window. GGSP captures the session locally over loopback CDP — it never touches your personal browser's SQLite cookie database.
4. **Hit `Full Auto Launch`:**
   - Starts the local OpenAI-compatible proxy on `http://127.0.0.1:8000/v1`
   - Auto-configures and launches **Goose Desktop** and/or **Goose Web UI** (plus an instant QR code if using **Tailscale**)

### macOS (Apple Silicon / `arm64`)
1. **Download & Open** [`GGSP_1.2.0_macos-arm64.dmg`](https://github.com/T77GHOIB/ggsp/releases/download/v1.2.0/GGSP_1.2.0_macos-arm64.dmg) and drag **Gemini Web Proxy.app** into **Applications**.
2. **Clear Unsigned Quarantine Flag (First Launch Only):**
   Because this community release is unsigned/unnotarized, run once in Terminal:
   ```bash
   xattr -cr "/Applications/Gemini Web Proxy.app"
   ```
3. **Launch GGSP** and choose your storage mode (`OS AppData`, `Portable ./data/`, or `Custom Folder`).
4. **Sign In Safely & Launch:**
   Create a profile under **Accounts & Profiles**, sign in to [gemini.google.com/app](https://gemini.google.com/app) in the isolated Chrome window, and hit **Full Auto Launch**.

### Connect Any OpenAI-Compatible Client

Point your favorite IDE, CLI, or agent client (Goose, Cline, Open WebUI, Continue, custom scripts, etc.) to:

```text
Base URL : http://127.0.0.1:8000/v1
API Key  : <Your Local Proxy API Key shown in GGSP Dashboard>
Endpoints: GET /v1/models | POST /v1/chat/completions | GET /health
```

### Optional: Headless CLI Smoke Test
Verify the binary boots cleanly, passes `/health` (`"version": "1.2.0"`), enforces auth (`401`), and shuts down gracefully without opening a GUI:

**Windows:**
```cmd
gemini-web-proxy.exe --smoke-test
```

**macOS:**
```bash
"/Applications/Gemini Web Proxy.app/Contents/MacOS/gemini-web-proxy" --smoke-test
```

---

## 🛡️ Security & OPSEC Guarantees

GGSP was engineered with strict local-first security invariants:

- **Strict Loopback Binding (`127.0.0.1` Only):** The OpenAI proxy never binds to `0.0.0.0`.
- **Outbound Host Allowlist Firewall:** Every outbound request and HTTP redirect hop is validated against an official Google + loopback allowlist before leaving the process.
- **Zero Browser SQLite Scraping:** Uses isolated browser profiles (`--user-data-dir`) and loopback-only CDP.
- **User-Only File ACLs:** Local `.env` session snapshots and Goose `secrets.yaml` are locked down with user-only permissions (`icacls` on Windows / `chmod 0600` on macOS).
- **Automatic Secret Redaction:** Cookies, bearer tokens, CSRF/session tokens, and API keys are masked (`<REDACTED:len=N>`) across UI logs, exported `.txt` logs, and rotated `proxy_lastrun.log` files.
- **Private Tailscale VPN by Default:** Remote Goose Web mode binds strictly to your private Tailnet IPv4 (`100.x.x.x`) and never invokes `tailscale funnel`.
- **Clean Binary Distribution:** Zero hardcoded personal paths, cookies, or keys bundled inside the executable.

---

## 📋 Requirements

- **OS:** Windows 10/11 (64-bit) or macOS 13+ (Apple Silicon / `arm64`)
- **Browser:** Google Chrome or Microsoft Edge installed (for isolated profile sign-in & Level 3 CDP transport)
- **Account:** Active Google account with Gemini Web access (Google AI Pro recommended for higher limits & Pro/effort models)
- **Optional:** [Goose](https://block.github.io/goose/) (Desktop/CLI) & [Tailscale](https://tailscale.com/) for remote mobile/laptop access

---

## 📄 License & Disclaimer

Licensed under the [MIT License](LICENSE).

GGSP is an independent personal productivity tool designed to interface with your own authenticated Gemini Web session locally. It is **not affiliated with, endorsed by, or sponsored by Google LLC or Block, Inc. (Goose)**. Use responsibly and in accordance with your account's terms of service.
