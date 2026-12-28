<div align="center">
  <img src="assets/app_icon.png" width="112" height="112" alt="Daily Net Monitor icon" />
  <h1>Daily Net Monitor</h1>
  <p><strong>Monitor your AI agents, apps, and network bandwidth effortlessly from your macOS menu bar — with a built-in 24-tool MCP server and AES-256-GCM encrypted local storage.</strong></p>
  <p>A lightweight, native Rust app (~40 MB RAM) built to keep you in full control of Download &amp; Upload traffic, Wi-Fi quotas, and live connections — ready to plug straight into your AI coding assistants.</p>

  <p>
    <a href="https://github.com/ahmed-mohsin/daily-net-monitor-releases/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.0.2%20Apple%20Notarized-0071E3?style=for-the-badge&logo=apple&logoColor=white" alt="Download Latest Release" />
    </a>
    <a href="FEATURES.md">
      <img src="https://img.shields.io/badge/Explore-Full%20Features-10B981?style=for-the-badge" alt="Full Features" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Built%20with-Native%20Rust-DEA584?style=flat-square&logo=rust&logoColor=white" alt="Built with Rust" />
    <img src="https://img.shields.io/badge/Size-~7%20MB%20DMG-6366F1?style=flat-square" alt="7 MB DMG" />
    <img src="https://img.shields.io/badge/RAM-~40%20MB-0EA5E9?style=flat-square" alt="40 MB RAM" />
    <img src="https://img.shields.io/badge/Security-AES--256--GCM%20%2B%20Apple%20Notarized-10B981?style=flat-square" alt="AES-256-GCM and Apple Notarized" />
  </p>

  <p>
    <img src="assets/screenshots/01-menubar-live.png" alt="Daily Net Monitor live macOS menu bar sparkline and speed counter" />
  </p>
  <p>
    <img src="assets/screenshots/02-overview-hero.png" width="760" alt="Daily Net Monitor Overview showing live speeds, daily limit, and monthly quota" />
  </p>
</div>

---

## Built in Native Rust — Tiny, Fast &amp; Secure

| | Why it matters |
| :--- | :--- |
| **Pure Native Rust** | Zero Electron, zero Chromium bloat — compiled natively for Apple Silicon (`opt-level = "s"`, thin LTO, stripped symbols). |
| **Tiny Footprint** | Only **7.0 MB `.dmg`** (`6.5 MB .zip`) download and **~40 MB RAM** while open — stays even lighter in the menu bar when the window is closed. |
| **Encrypted &amp; Private** | Local SQLite (`WAL`) database encrypted with **AES-256-GCM** + **HMAC-SHA256** blind indexes, owner-only `0600` file permissions, and master key stored exclusively in **macOS Keychain**. |
| **Apple Notarized &amp; Verified** | Signed with **Developer ID Application** + **Hardened Runtime** + **Apple Notarization**. Silent updates verify **SHA-256** and **`codesign --verify --deep --strict`** before installing. |

---

## 1. Connect Your AI Agents — Built-in 24-Tool MCP Server

Give your AI assistants real-time visibility into your Mac's network health, bandwidth spikes, quotas, and speed tests in **one click**.

- **One-Click Setup** for popular AI clients via a compact dropdown (Antigravity, Claude, Cursor, VS Code, Codex, and more) — plus manual JSON config, copyable AI prompt, and built-in **Test MCP**.
- **24 Ready-to-Use MCP Tools** to query today's usage, inspect top apps and categories, check Wi-Fi/IP profiles, forecast monthly quotas, run speed tests, and adjust limits directly through your agent.
- **Agent & Webhook Push** — automatically POST JSON alert payloads to a local AI Agent, n8n, Slack, or Discord webhook whenever quotas, spikes, or connection drops occur.

<p align="center">
  <img src="assets/screenshots/03-mcp-connect.png" width="760" alt="One-click MCP setup and manual JSON config" />
</p>

<p align="center">
  <img src="assets/screenshots/04-mcp-tools.png" width="760" alt="Built-in MCP tools list" />
</p>

<p align="center">
  <img src="assets/screenshots/05-agent-webhook.png" width="760" alt="Agent and Webhook Push configuration" />
</p>

---

## 2. Monitor AI Agent & App Bandwidth (Download & Upload)

Spot heavy background uploads, runaway AI agent loops, CLI tools, and system updates instantly — broken down by exact **Download (`↓`)** and **Upload (`↑`)** usage per app and per category.

- **See what your AI agents & dev tools actually use** (e.g., `agy`, `gh`, `nsurlsessiond`, browsers, and IDEs) on every Wi-Fi network.
- **Interactive Category Donut** groups traffic across `Development`, `System`, `Browsers`, `Communication`, `Updates`, `Cloud Sync`, `Media`, and `Other`.

<p align="center">
  <img src="assets/screenshots/06-top-apps-agents.png" width="720" alt="Top apps on the network highlighting AI agent Download and Upload usage" />
</p>

<p align="center">
  <img src="assets/screenshots/07-category-donut.png" width="720" alt="Interactive Traffic by Category Donut chart" />
</p>

---

## 3. Customize Your Menu Bar & Track Browser Activity

Configure exactly what appears beside your macOS clock — Download, Upload, unit (`KB/s`, `Auto`, `MB/s`), today's counter mode, and live mini speed graph — with a real-time preview.

<p align="center">
  <img src="assets/screenshots/08-menubar-settings.png" width="720" alt="Menu bar counter customization with live preview" />
</p>

Break down browser usage into **Streaming**, **Social Media**, and **Browsing** — with Download/Upload splits and live browser connections grouped by vector country flags.

<p align="center">
  <img src="assets/screenshots/09-browser-activity.png" width="720" alt="Browser activity breakdown donut chart" />
</p>

---

## 4. History, Built-in Speed Test & Smart Alerts

Explore daily, weekly, monthly, and custom date ranges, run native macOS `networkQuality` speed tests, and receive sound alerts for quota limits (80% / 95%), bandwidth spikes, or connection drops.

<p align="center">
  <img src="assets/screenshots/10-history-calendar.png" width="720" alt="History calendar view and daily summary" />
</p>

<p align="center">
  <img src="assets/screenshots/11-speed-test.png" width="720" alt="Built-in macOS networkQuality speed test" />
</p>

<p align="center">
  <img src="assets/screenshots/12-smart-alerts.png" width="720" alt="Smart alerts thresholds and sound settings" />
</p>

---

## 5. Multi-Language, Custom Themes &amp; Daily Limits

### 15 Built-in Languages
Switch live with zero restart between English, العربية, Deutsch, Français, Español, Português, Italiano, Nederlands, Svenska, Norsk Bokmål, Dansk, 日本語, 中文, 한국어, and Tiếng Việt.

<p align="center">
  <img src="assets/screenshots/13-language-15.png" width="720" alt="Language selector supporting 15 built-in languages" />
</p>

### 3 Native macOS Themes
Pick your favorite look instantly: **Glass** (native macOS vibrancy), **Neon** (high-contrast dark), or **Neumorphism**.

<p align="center">
  <img src="assets/screenshots/14-themes-3.png" width="720" alt="Theme switcher with Glass, Neon, and Neumorphism" />
</p>

### Custom Daily Bandwidth Limit
Set your daily GB target with color-coded progress and automatic 80% / 95% warnings — alongside independent per-Wi-Fi monthly quotas.

<p align="center">
  <img src="assets/screenshots/15-daily-limit.png" width="720" alt="Custom daily bandwidth limit setting" />
</p>

---

## Download & Install

1. Download the latest **`Daily-Net-Monitor-1.0.2-arm64.dmg`** from the [Releases page](https://github.com/ahmed-mohsin/daily-net-monitor-releases/releases/latest).
2. Open the `.dmg` and drag **Daily Net Monitor.app** into **Applications**.
3. Launch **Daily Net Monitor** and complete the quick 5-slide onboarding tour.

> **Signed & Apple Notarized:** Signed with **Developer ID Application**, **Hardened Runtime**, and notarized/stapled by Apple (`Gatekeeper: accepted`).  
> **Requirements:** macOS 13.0+ (Apple Silicon / `arm64`).  
> Checksums are published in `SHA256SUMS.txt` on every release.

### Silent Automatic Updates

Daily Net Monitor checks [`latest.json`](latest.json) silently in the background every 6 hours, downloads new releases in the background, verifies both **SHA-256** and the **Apple code signature**, and applies updates automatically on quit — or anytime via **Restart & Update**.

---

## Privacy & Security

- **100% Local Encrypted Storage:** Stored in SQLite (`WAL`) encrypted with **AES-256-GCM** and `HMAC-SHA256` blind indexes.
- **macOS Keychain Key Management:** The master encryption key is stored securely in your local macOS Keychain — never synced or uploaded.
- **Optional Location Permission:** Used solely by macOS to read the active Wi-Fi network name (SSID). Skip it anytime and networks are tracked cleanly as `Wi-Fi (en0 • 192.168.1.1)` with manual renaming available.
- **Privacy-First Anonymous Stats (Opt-out):** At most 1 anonymous daily ping to TelemetryDeck (hashed ID, app/macOS version, language, theme, country). Never sends IPs, network names, app lists, or traffic data.

Read the full [Privacy Policy](PRIVACY.md) and [complete feature catalog](FEATURES.md).

---

## Support & Feedback

- **Buy Me a Coffee:** https://buymeacoffee.com/ahmedmohsin
- **Request a Feature / Connect:** https://www.linkedin.com/in/amohsin90/
