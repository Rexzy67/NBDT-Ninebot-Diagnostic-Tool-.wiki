# NBDTools / NBDT Wiki

Welcome to the official wiki for **NBDT (Ninebot Diagnostic Tool)**, an open-source, browser-based diagnostic utility for **Segway-Ninebot X3** electric scooters built with Rust, WebAssembly, and Web Bluetooth.

- **Repository:** https://github.com/Rexzy67/NBDT-Ninebot-Diagnostic-Tool-
- **Community & Support:** https://discord.gg/dQTxxHCexX

---

## Supported Scooters

NBDT supports X3-generation scooters only (`E3` and older generations are not supported):

| Model | HW ID | Supported SN Prefixes | Regions |
| :--- | :--- | :--- | :--- |
| Ninebot Max G3 | `258` | `1CGA`, `1CGB`, `1CGC`, `1CGD`, `1CGE`, `1CGI` | EU, DE, US, AUS |
| Ninebot ZT3 Pro | `256` | `1K1D`, `1K1E`, `1K1I`, `1K1U`, `1K1Z` | DE, EU, Italy, US, CN |
| Ninebot F3 / F3 Pro | `259` | `1EFA`, `1EFB`, `1EFC`, `1EFD`, `1EFE` | CN, US, DE, EU |

---

## Requirements

1. **Browser:** Chrome on Android, or Chrome / Edge on desktop. Safari and Firefox do not support Web Bluetooth.
2. **Secure origin:** Open NBDT over **HTTPS** (GitHub Pages) or `localhost`.
3. **Scooter state:** Powered on, display awake, and **disconnected from the official Segway Mobility app** (only one BLE central can connect at a time).

---

## First-Time Pairing & Connection

1. Power on your scooter and keep your phone or laptop within Bluetooth range.
2. On the Connect screen, click **Scan for scooters** (or **Show all devices** if the scooter name does not appear in the filtered list).
3. Select your scooter (for example, `1CGB...`).
4. When prompted with **Press the power button once**, tap the scooter's physical power button once to approve pairing.
5. Once authenticated, NBDT reads firmware versions, serial number, battery/power metrics, telemetry, and (if enabled in Settings) the 10 extended X3 VCU (`0x16`) feature and display registers.
6. If **Remember pairing keys** is enabled, subsequent connections reuse your saved key automatically without requiring a button press.

---

## Navigating the App

- **Overview:** Displays your scooter model, region, battery level, firmware versions (`BLE`, `VCU`, `MCU`, `TFT Display`, `BMS 1`, `BMS 2`), serial number (with Copy button), and an expandable **Hardware details** panel with **Read extended** and **Copy JSON**.
- **Dashboard:** Full battery/power stats and live telemetry readouts (automatically converted to Metric or Imperial units based on your Settings).
- **Toolkit & Flash:** Reserved for upcoming utilities and firmware workflows. Currently read-only safety posture is enforced.
- **Settings:** Available from the sidebar, topbar gear icon, and Connect screen footer. Includes scooter-specific actions, display units, transport options (`GATT write mode`, `ATT fragment size`), log redaction, and **Clear all remembered pairing codes**.
- **Demo mode:** Available in the Connect screen footer to explore the full UI without a physical scooter.

---

## Troubleshooting

### Connection attempt failed / Scooter not found
- Force-close the official Segway Mobility app and confirm no other phone is connected to the scooter.
- Toggle Bluetooth off and back on, then power-cycle the scooter.
- Use **Show all devices** in the Connect screen to bypass the name filter.

### Pairing confirmation timed out or rejected (`rc=1`)
- Wait for the **Press the power button once** screen before tapping the power button.
- Ensure **ATT fragment size** in **Settings** is set to **512 bytes (Single write)** and **GATT write mode** is set to **Auto (no response)**.
- If you previously paired with a different browser or cleared keys on another device, open **Settings** -> **Remembered Pairing Keys** and forget the scooter's saved key, then reconnect fresh.

### Extended Hardware Details shows `Not exposed`
- Standard BLE reads do not expose ST-Link/SWD-level metadata such as chip `uid`, `random_register`, or `flashing_unrestricted`. NBDT leaves those fields `Not exposed` / `null` rather than displaying placeholder data on live scooters.
- Click **Read extended** inside **Hardware details** or **Settings** to refresh the 10 verified X3 VCU (`0x16`) feature and display registers.

### Reporting a Bug
Open **Settings** -> **Open diagnostics drawer**, click **Copy log** and **Copy frames**, and share them on [Discord](https://discord.gg/dQTxxHCexX) or in a GitHub Issue. Auth challenges and pairing keys are redacted automatically.

---

## Credits

- [`sfw9/g3-connect`](https://github.com/sfw9/g3-connect) — reference for the verified Ninebot Max G3 Web Bluetooth `Encryption2` handshake.
- [`segway-ninebot-ble-cli`](https://nootnooot.codeberg.page/segway-ninebot-ble/) (NootNooot, Apache-2.0) — protocol and crypto reference.