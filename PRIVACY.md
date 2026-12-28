# Privacy Policy — Daily Net Monitor

**Last updated:** December 28, 2026

Daily Net Monitor is designed to keep your network data private and strictly on your Mac.

## Data Storage & Encryption

- All usage history, per-app statistics, Wi-Fi network names, quotas, speed tests, and alerts are stored locally on your device inside `~/Library/Application Support/DailyNetMonitor/usage_data.db`.
- Sensitive records are encrypted locally with **AES-256-GCM** and queried using **HMAC-SHA256** blind indexes.
- The master encryption key is stored solely in your **macOS Keychain** (`com.ahmed.dailynetmonitor.dbkey`).

## Permissions

- **Location Services (optional):** Used exclusively by macOS to read the currently connected Wi-Fi network name (SSID) so traffic can be grouped per network. Location coordinates are never read, stored, or transmitted.

## Network Requests

- **Automatic Update Checks (when enabled):** The app periodically fetches `latest.json` from the public GitHub releases repository to check if a newer version is available. No personal data, usage metrics, or device identifiers are sent.
- **Anonymous Usage Analytics (TelemetryDeck — Opt-out in Settings):** When enabled, the app sends at most **1 anonymous signal per day** (`TelemetryDeck.Session.started`) containing only:
  - A salted **SHA-256 hash** of a randomly generated local install ID
  - App version, macOS version, and CPU architecture
  - Selected UI language, theme, and whether MCP is connected
  - Country inferred server-side without storing your IP address
  - **Never collected:** IP addresses, Wi-Fi SSIDs, browsed domains, app lists, or bandwidth/usage totals. You can disable this anytime under **Settings → General → Share anonymous usage stats**.
- **Speed Test (user-initiated):** Runs the built-in macOS `networkQuality` tool when you start a test.
- **Live Browser Connections GeoIP:** Resolves remote server country codes/providers only when you inspect active connections.

## Data Control

You can export a backup, disable anonymous analytics, or delete your local database (`~/Library/Application Support/DailyNetMonitor/`) and Keychain item at any time.

## Contact

For privacy questions or feedback, reach out via [LinkedIn](https://www.linkedin.com/in/amohsin90/).
