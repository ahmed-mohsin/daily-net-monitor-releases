# Daily Net Monitor — Features Overview

A lightweight, native macOS network monitoring, quota management, diagnostics, and AI-connected (`MCP`) desktop application built in Rust (`eframe`/`egui` + `wgpu`).

---

## 1. Overview & Real-Time Traffic Dashboard (`Overview` Tab)

- **Hero Usage Card:**
  - Displays today's total consumption, separate `↓ Download` and `↑ Upload` totals, and real-time speeds.
  - **Live 60-second Speed Sparkline** with peak speed indicator.
- **Compact 2-Column Quotas Footer (inside Hero Card):**
  - **Daily Limit:** slim color-coded progress bar (blue → orange at `75%` → red at `95%`), percentage, and `used / limit GB`.
  - **Monthly Quota (active network):** progress bar, remaining balance, cycle start date, and depletion forecast badge (`● Safe` / `● Risk`) with detailed hover tooltip.
  - **Collapsible `⚙` Quick-Edit Drawer:** inline controls to adjust Daily Limit, Monthly Quota, reset the monthly cycle, or jump directly to Network Details (`↗`).
- **Browser Activity Breakdown (Est.):**
  - Interactive **Donut / Pie Chart** estimating **Streaming**, **Social Media**, and **Browsing** traffic across Chrome and other browsers (using CIDR ranges, reverse-DNS lookups, and sustained download-heavy stream heuristics), persisted daily.
- **Live Browser Connections by Country:**
  - Crisp full-color vector country flags (`35+` countries) displaying each country's open connection count.
  - Click any flag to expand live socket details: protocol (`TCP`/`UDP`), provider badge (`Google`, `Meta`, `AWS`, `Cloudflare`, `Apple`, `Microsoft`, `Fastly`, `Akamai`, `Netflix`, etc.), reverse-DNS hostname/domain, `IP:port`, browser name, and connection state.
- **Traffic by Category (Today):**
  - Groups traffic across **8 categories**: `Updates`, `Development`, `System`, `Browsers`, `Communication`, `Media`, `Cloud Sync`, and `Other` — with expandable per-app rows.
- **Top 5 Apps Summary & Quick Share:**
  - Real-time active indicators (`●`) with download/upload totals, live speeds, and quick-share menu (`Copy Text`, `Export CSV`, `Export TXT`).

---

## 2. Per-App Network Monitor (`Apps` Tab)

- **Live Browser Connections (Top Section):**
  - Automatically appears at the top when any browser (Chrome, Safari, etc.) is open.
  - Includes expand/collapse toggle, total connection pill, browser names, `↻` manual refresh, and interactive **country flag filter chips** (`All`, `EG (N)`, `US (N)`, ...).
- **Interactive Category Donut / Pie Chart:**
  - Hover any slice for exact `%`, bytes, app count, and top apps; click a slice or legend row to filter the app list below (click the center circle to clear).
  - Companion category filter pills (`All`, `Updates`, `Development`, `System`, `Browsers`, `Communication`, `Media`, `Cloud Sync`, `Other`).
- **Flexible Views, Sorting & Filtering:**
  - View modes: **`Today (By Network)`** vs **`Since Process Start`**.
  - Sort modes: **`Total`** vs **`Live Speed`**.
  - Search bar + per-network dropdown filter.
- **Per-App Details & Live Sockets:**
  - Inline breakdown per network and inline Browser Activity bar for browsers.
  - Expandable live `TCP`/`UDP` connections panel (`lsof` + reverse DNS + provider badge + vector country flags).

---

## 3. Networks & Monthly Quotas (`Networks` Tab)

- **Automatic Network Identification:**
  - Native macOS Wi-Fi SSID detection via **CoreLocation / CoreWLAN** (with Ethernet / VPN / Gateway fallback) and custom friendly network labels.
- **Per-Network Monthly Quotas:**
  - Track monthly consumption independently per network.
  - Configurable **auto-renew day (`1–28`)**, **Metered Network** flag, and mid-month **`Reset`** (resets the quota cycle without deleting historical usage).
  - **Depletion Forecast:** daily usage pace, safe daily budget, estimated days remaining, and `Safe` / `Risk` indicator.
- **Dedicated 3-Tab Network Details View:**
  - **`Usage & Quota`:** all-time total, daily average, active days, peak day, latest speed test, quota progress/forecast, and collapsible `⚙` settings card.
  - **`Wi-Fi & IP`:** signal strength (`dBm`, `%`, noise, SNR), link rate, Wi-Fi generation (`Wi-Fi 4/5/6/6E/7`), channel/band/width, security, local/public IP, gateway, DNS, MAC address, country with vector flag, and **Live Connection Stability** (ping latency, jitter, packet loss %, outage log).
  - **`Top Apps`:** per-network app rankings with Browser Activity breakdown.

---

## 4. Usage History & Reports (`History` Tab)

- **4 Horizontal Navigation Modes:** **Day**, **Week**, **Month**, and **Custom Date Range** (capped at today so future zero-usage days are excluded), plus an expandable calendar picker.
- **Range Analytics:** total consumption, download/upload split, daily average, active days, peak day, daily bar chart, Browser Activity donut chart, Traffic by Category breakdown, and per-network / per-app tables.
- **One-Click Share & Export:** available across **Overview**, **Apps**, **History**, and **Speed Tests** (`Copy Text`, `Export CSV`, `Export TXT` with automatic Finder reveal).

---

## 5. Native macOS Speed Test (`Speed Test` Tab)

- Powered by Apple's built-in **`networkQuality`** tool — zero third-party speed test servers or ads.
- Measures **Download (`Mbps`)**, **Upload (`Mbps`)**, **Ping (`ms`)**, and **Responsiveness (`RPM`)** along with the active interface and network.
- Supports optional notes, persistent saved history, record deletion, and Share/Export.

---

## 6. Live Memory Monitor (`Memory` Tab)

- Real-time macOS system RAM breakdown via `vm_stat`: **Used**, **Available**, **App**, **Wired**, **Compressed**, and **Cached** memory.
- Searchable list of running apps ranked by RAM usage, automatically grouped by `.app` bundle.

---

## 7. Notifications Center & AI Recommendations (`🔔` Bell)

- **Smart Local Alerts:**
  - **Daily & Monthly Quota** warnings at `80%` and `95%`.
  - **App Bandwidth Spikes** (threshold automatically halved on metered networks, with cooldown deduplication).
  - **Connection Stability:** internet outage and high packet loss transitions.
  - **Metered Network** switch alerts.
- **Native macOS Notification Sounds:**
  - Built-in system `.aiff` alert sounds via `/usr/bin/afplay`: `Glass` (default), `Ping`, `Pop`, `Hero`, `Submarine`, `Basso`, or `Off` — with live preview button in Settings.
- **Human-in-the-Loop AI Recommendations:**
  - Connected AI agents can propose actions for 1-click **`Apply`** or **`Dismiss`**:
    - Adjusting Daily Limit or Monthly Quota.
    - Updating alert thresholds.
    - Renaming a network.
    - Gracefully quitting a high-usage user app (system daemons are protected).
    - Opening macOS **Software Update**, **Wi-Fi Low Data Mode**, or **App Store** shortcuts.
    - General optimization advice.
- **Management Controls:** filter bar (`All`, `Unread`, `Quota`, `Spikes`, `Stability`), `Test Alert`, `Mark All Read`, `Clear`, and `✨ Ask AI` context prompt generator.

---

## 8. Connect AI — Built-in MCP Server (`Connect AI` Tab)

- Built-in JSON-RPC stdio **MCP Server** (`--mcp` flag) with **24 tools** synced live to the running app via SQLite revision tracking.
- **Compact Dropdown 1-Click Setup for 10 AI Clients:**
  `Antigravity`, `Claude Desktop`, `Claude Code`, `Cursor`, `Windsurf`, `VS Code` (GitHub Copilot), `Gemini CLI`, `Codex CLI` (TOML), `Cline`, and `Kiro`.
- Includes copyable manual JSON config snippet, **Web AI Context Prompt** generator, built-in **MCP Self-Test**, and optional **Alert Webhook Push** (`POST` JSON on alerts).

### All 24 MCP Tools

| Category | Tools |
|---|---|
| **Usage & Analytics** | `get_today_summary`, `get_usage_range`, `get_top_apps`, `get_category_breakdown`, `get_browser_breakdown`, `compare_periods`, `get_usage_insights` |
| **Networks & Quotas** | `get_networks_usage`, `get_network_details`, `get_monthly_quotas`, `set_monthly_quota`, `reset_monthly_quota`, `rename_network`, `set_daily_limit` |
| **Live & Diagnostics** | `get_live_status`, `get_connection_stability`, `get_app_connections`, `get_speed_tests`, `run_speed_test`, `get_memory_usage` |
| **Alerts & AI Recommendations** | `get_notifications`, `acknowledge_notifications`, `propose_recommendation`, `get_recommendations` |

---

## 9. macOS Menu Bar Experience

- **Theme-Colored Live Speeds:** monospaced-digit `NSAttributedString` text tinted to match the active theme on both light and dark macOS menu bars.
- **Optional Retina Live Mini Sparkline** (`88×36` RGBA graph).
- **Independent Display Toggles:** Download speed, Upload speed, Today's usage (`Total` / `Download` / `Upload`), speed unit (`Auto` / `KB/s` / `MB/s`), and sparkline graph — with a **1:1 live preview** inside Settings.
- **Persistent Position:** `⌘ + Drag` position saved via `autosave_name`.
- **Background Menu Bar Mode:** closing the window hides the Dock icon while keeping monitoring, alerts, and the menu bar active.
- **Quick Menu:** Today's networks submenu, Monthly quotas submenu, Pause/Resume monitoring, and Quick Monthly Quota Reset.

---

## 10. Security, Encrypted Storage & Privacy

- **Embedded Encrypted SQLite Database (`usage_data.db`):**
  - Powered by `rusqlite` (`bundled`) in **`WAL` mode** for fast, safe concurrency between the GUI app and `--mcp` server.
  - **AES-256-GCM** authenticated encryption (random 12-byte nonce per blob) protects all stored payloads: Wi-Fi SSIDs, IPs, app names, browser activity, quotas, speed tests, alerts, recommendations, webhook URL, and live status.
  - **HMAC-SHA256 Blind Indexes** allow indexed relational queries and updates without storing plaintext identifiers.
- **macOS Keychain Master Key:** encryption key is generated securely and stored inside macOS Keychain (`com.ahmed.dailynetmonitor.dbkey`).
- **Owner-Only Permissions:** data directory enforced to `0700` (`drwx------`) and database/WAL/SHM/backup files enforced to `0600` (`-rw-------`).
- **SSD-Friendly Incremental Writes:** periodic 10-second saves upsert only today's rows instead of rewriting full history.
- **Zero-Data-Loss Automatic Migration:** transparently migrates legacy `usage_data.json` / `live_status.json` into `usage_data.db`, verifies integrity, and removes plaintext copies. Legacy `--data .../usage_data.json` MCP paths automatically route to the encrypted DB.
- **Backup & Restore:** export `0600`-protected backups to `Downloads` and restore from either `.json` or encrypted `.db` backups.

---

## 11. Customization, Localization & Architecture

- **3 Visual Themes:** **Liquid Glass** (macOS vibrancy), **Neon Dark**, and **Light Neumorphism**.
- **15 Supported Languages:**
  English (`en`), Arabic (`ar`), Chinese (`zh`), Danish (`da`), Dutch (`nl`), French (`fr`), German (`de`), Italian (`it`), Japanese (`ja`), Korean (`ko`), Norwegian Bokmål (`nb`), Portuguese (`pt`), Spanish (`es`), Swedish (`sv`), and Vietnamese (`vi`).
- **Launch at Login:** native `LaunchAgent` plist (enabled by default, toggleable in Settings).
- **Clean Feature-Based Rust Architecture:**
  - `src/core/`: `alerts`, `categories`, `db`, `i18n`, `report`, `storage`, `theme`, `tray`, `wifi_macos`.
  - `src/features/`: `overview`, `apps`, `networks`, `history`, `speedtest`, `memory`, `notifications`, `ai_connect`, `settings`.
- **Signed Native Bundle:** built with `opt-level = "s"`, thin LTO, and stripped release binary (`target/Daily Net Monitor.app`), running with a minimal memory footprint (~40 MB RAM).
- **Interactive 5-Slide Onboarding Tour:** full-window setup guide with a live animated network speed graph on Slide 1 (showing real Download/Upload speeds & daily total), Theme & Language selection, Menu Bar customization with live preview, Wi-Fi permission & Daily Limit setup, optional MCP quick-connect & AES-256-GCM encryption overview, and Browser Insights / Alerts / Launch at Login. Replayable anytime from **Settings → Welcome Tour**.
- **Silent Background Auto-Updates (`v1.0.1`, behind `self-update` feature flag):** silently checks the public releases manifest 12 seconds after launch and every 6 hours, downloads the new archive in the background, verifies **SHA-256** and **Apple code signature** (`codesign --verify --deep --strict`), and applies the swap atomically on quit or immediately via **Restart & Update** / header `⬇ vX.Y.Z` pill. Can be disabled at compile time via `--no-default-features` for Setapp builds.
- **Privacy-First Anonymous Analytics (Opt-out in Settings):** sends at most 1 anonymous daily session signal to **TelemetryDeck** containing a salted SHA-256 hashed install ID, app/macOS version, language, theme, MCP status, and server-derived country. Never sends IP addresses, Wi-Fi names, app lists, or usage/traffic data. Toggleable anytime in **Settings → General**.
