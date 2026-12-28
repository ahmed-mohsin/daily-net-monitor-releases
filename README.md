<div align="center">
  <img src="assets/app_icon.png" width="112" height="112" alt="Daily Net Monitor icon" />
  <h1>Daily Net Monitor</h1>
  <p><strong>Monitor your networks and device connections effortlessly to protect your data and privacy.</strong></p>
  <p>A lightweight, native macOS menu bar network monitor with per-app tracking, smart Wi-Fi quotas, browser insights, AES-256-GCM encrypted local storage, and a built-in 24-tool MCP server.</p>

  <p>
    <a href="https://github.com/ahmed-mohsin/daily-net-monitor-releases/releases/latest">
      <img src="https://img.shields.io/badge/Download-macOS%20(Apple%20Silicon)-0071E3?style=for-the-badge&logo=apple&logoColor=white" alt="Download Latest Release" />
    </a>
    <a href="FEATURES.md">
      <img src="https://img.shields.io/badge/Explore-Full%20Features-10B981?style=for-the-badge" alt="Full Features" />
    </a>
  </p>
</div>

---

## Download & Install

1. Download the latest **`Daily-Net-Monitor-1.0.0-arm64.dmg`** from the [Releases page](https://github.com/ahmed-mohsin/daily-net-monitor-releases/releases/latest).
2. Open the `.dmg` and drag **Daily Net Monitor.app** into **Applications**.
3. Launch **Daily Net Monitor** and complete the quick 5-slide onboarding tour.

> **Requirements:** macOS 13.0+ (Apple Silicon / `arm64`).  
> Checksums are published in `SHA256SUMS.txt` on every release.

### Silent Automatic Updates

Daily Net Monitor checks [`latest.json`](latest.json) silently in the background every 6 hours, downloads new releases in the background, verifies both **SHA-256** and the **Apple code signature**, and applies updates automatically on quit — or anytime via **Restart & Update**.

---

## Key Features

- **Menu Bar Live Monitor:** Real-time download/upload speeds (`KB/s` default, `Auto`, `MB/s`), customizable today's counter, and an optional live mini speed graph right beside the macOS clock.
- **Per-App & Category Breakdown:** Automatically groups traffic by app and category (`Development`, `Browsers`, `System`, `Updates`, `Media`, `Cloud Sync`, `Communication`) with interactive Donut & bar charts.
- **Per-Wi-Fi Monthly Quotas:** Track every network separately with monthly caps, renewal dates, mid-month resets, metered flags, and pace forecasts.
- **Browser Insights & Country Flags:** Live breakdown of **Streaming**, **Social Media**, and **Browsing**, plus active browser connections with vector country flags and provider badges.
- **Built-in Diagnostics:** Native macOS `networkQuality` speed test, adaptive ping & jitter monitor, per-app memory inspector, and shareable TXT/CSV reports.
- **24-Tool Built-in MCP Server:** Connect AI coding assistants in one click via dropdown to query traffic, diagnose alerts, and apply recommendations.
- **Smart Alerts & Sound Notifications:** Quota thresholds (80%/95%), bandwidth spikes, connection drops, and selectable alert sounds.
- **Interactive Onboarding & Localization:** 5-slide setup tour with a live animated speed graph, **3 themes** (`Neumorphism`, `Neon`, `Glass`), and **15 languages** (including English & Arabic).
- **Minimal Footprint:** Native Rust binary running in ~40 MB RAM.

See the complete catalog in [FEATURES.md](FEATURES.md).

---

## Privacy & Security

- **100% Local Encrypted Storage:** Stored in SQLite (`WAL`) encrypted with **AES-256-GCM** and `HMAC-SHA256` blind indexes.
- **macOS Keychain Key Management:** The master encryption key is stored securely in your local macOS Keychain — never synced or uploaded.
- **Minimal Permissions:** Location Services is used solely to read the active Wi-Fi network name (SSID).
- **Zero Telemetry:** Update checks fetch only `latest.json` from this repository.

Read the full [Privacy Policy](PRIVACY.md).

---

## Support & Feedback

- **Buy Me a Coffee:** https://buymeacoffee.com/ahmedmohsin
- **Request a Feature / Connect:** https://www.linkedin.com/in/amohsin90/
