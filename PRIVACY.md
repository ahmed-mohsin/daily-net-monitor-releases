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

- **Automatic Update Checks (when enabled):** The app periodically fetches `latest.json` from this public GitHub releases repository to check if a newer version is available. No personal data, usage metrics, or device identifiers are sent.
- **Speed Test (user-initiated):** Runs the built-in macOS `networkQuality` tool when you start a test.
- **Live Browser Connections GeoIP:** Resolves remote server country codes/providers only when you inspect active connections.
- **No Telemetry or Analytics:** Daily Net Monitor contains zero third-party analytics, ads, crash trackers, or cloud syncing.

## Data Control

You can export a backup or delete your local database (`~/Library/Application Support/DailyNetMonitor/`) and Keychain item at any time.

## Contact

For privacy questions or feedback, reach out via [LinkedIn](https://www.linkedin.com/in/amohsin90/).
