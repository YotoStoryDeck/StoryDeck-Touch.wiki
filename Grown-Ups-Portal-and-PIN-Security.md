# Grown-Ups Portal & PIN Security

The **Grown-Ups Portal** is a hidden, PIN-protected administrative menu embedded directly within StoryDeck Touch. It prevents curious toddlers and young children from accidentally tampering with bedtime curfews, sleep timers, target audio players, display brightness, or Wi-Fi network settings.

---

## 🔒 1. Accessing the Grown-Ups Portal

To prevent accidental taps from invoking settings during story browsing, the portal uses a tactile long-press gesture followed by a security gate:

```mermaid
flowchart TD
    ChildNav["Normal Child Browsing"] -->|"Hold Gear Icon for 2.5s"| Challenge["4-Digit PIN Security Gate"]
    Challenge -->|"Enter Correct PIN"| GrownUps["Grown-Ups Settings Portal"]
    Challenge -->|"Invalid PIN 3x"| Lockout["10-Second Delay / Return to Home"]
    GrownUps -->|"Save & Exit / 60s Idle"| ChildNav
```

### 1.1 The Long-Press Gesture
- **Trigger Location:** The gear/settings icon situated in the navigation header bar (top-right on widescreen layouts, or upper menu bar).
- **Hold Duration:** Press and hold continuously for **2.5 seconds** (or 5 seconds in older prototype firmware builds).
- **Haptic/Visual Cue:** A subtle radial progress indicator animates around the icon. Releasing early aborts the trigger and returns immediately to the catalog.

### 1.2 The 4-Digit PIN Security Gate
- Upon releasing after 2.5 seconds, the UI transitions to an on-screen numeric keypad.
- **Default PIN:** The factory default PIN is `1234`.
- **PIN Customization:** Parents can define a custom 4-digit PIN in the portal settings or inherit the Master Admin PIN provisioned via StoryDeck Core.
- **Anti-Brute Force Protection:** Entering an incorrect PIN three consecutive times introduces an exponential 10-second penalty delay before allowing another attempt.

---

## ⚙️ 2. Portal Configuration Sections

The Grown-Ups Portal is organized into four clean tabs:

```
┌─────────────────────────────────────────────────────────────┐
│ 🔒 GROWN-UPS SETTINGS                              [✕ EXIT] │
├───────────────┬────────────────┬───────────────┬────────────┤
│ 🌙 Sleep/Bed  │ 🎯 Audio Target│ 💡 Display/Dim│ 📶 Network │
└───────────────┴────────────────┴───────────────┴────────────┘
```

### 2.1 🌙 Sleep & Bedtime Timers
Provides direct physical control over playback curfews without needing to open the official Yoto smartphone app:
- **Sleep Timer Presets:** `15 Minutes`, `30 Minutes`, `45 Minutes`, `60 Minutes`, or `Off / Continuous`.
- **Active Countdown Indicator:** When a sleep timer is active, an unobtrusive moon badge appears in the bottom status bar displaying the remaining minutes.
- **Sleep Action:** Upon expiration, audio gracefully fades out over 10 seconds, and the hardware display transitions immediately to the low-glare Night Clock.

### 2.2 🎯 Audio Target Player (Roaming vs. Locked)
StoryDeck Touch supports two player targeting models:

| Mode | Behavior | Ideal Use Case |
| :--- | :--- | :--- |
| **Profile Roaming (Default)** | Touch dynamically sends audio playback commands to whichever physical player is assigned to the currently active child profile in StoryDeck Core. | Shared household controllers (e.g. living room or playroom table). When Alex logs in, it plays on Alex's Yoto; when Sam logs in, it plays on Sam's Yoto. |
| **Hardware Locked** | Binds this physical Touch unit permanently to a specific Yoto Player or Mini by device ID (e.g. `nursery-yoto-mini`), regardless of which profile is browsing. | Fixed bedside or nursery installations where playback must never accidentally fire in another sibling's bedroom. |

> [!TIP]
> When locked to a specific player, changing child profiles changes the **catalog curation and cards shown**, but playback commands will **always target the room's physical bedside speaker**.

### 2.3 💡 Display, Sleep & OK-to-Wake Night Clock
- **Daytime Brightness:** 10% to 100% backlight PWM control (driven via CH422G `EXIO2`).
- **Inactivity Timeout:** Set display sleep delay (`1 min`, `2 min`, `5 min`, `15 min`, or `Never`).
- **Bedtime Night Clock:**
  - Automatically activates after inactivity timeout during bedtime hours (default: `19:00` to `07:00`).
  - Displays large 7-segment digital time with dim red/amber color palette to preserve dark adaptation and melatonin production.
  - Includes live date display (day of week and full date) beneath the time digits.
  - Implements 8-point orbital pixel shifting (±4 to ±6 px) for hardware burn-in protection.
- **OK-to-Wake Indicator:**
  - Configurable morning wake time (e.g. `06:45 AM`).
  - When the clock strikes the wake time, the display transitions to a soft green glow, providing young toddlers who cannot read clocks a clear visual indicator that it is okay to get out of bed.
- **Global Timezone & UTC Offset Configuration:**
  - Configured via Web Settings (`http://<device-ip>/settings`).
  - Features an expanded global timezone catalog grouped by world region (North America, Central & South America, Europe & UK, Africa & Middle East, Asia, Australia & Pacific).
  - Includes fixed standard UTC offsets (`UTC-12` through `UTC+14`) and a manual input field supporting friendly UTC offsets (e.g. `UTC+2`, `+05:30`, `-8`) or raw POSIX timezone strings. Changes update the clock in real-time via NTP.

### 2.4 📶 Network, Pairing & Diagnostics
- **Network Status:** Displays current SSID, local IP address (`192.168.1.xxx`), MAC address, and Wi-Fi signal strength (RSSI dBm).
- **Core Server Link:** Displays status of connection to StoryDeck Core (`http://<core-server-ip>:5055`), ping latency, and JWT token expiry.
- **Proximity Status:** Shows whether the device is in `🏠 HOME (Local Subnet)` or `✈️ AWAY (Remote Travel)` state.
- **Change Wi-Fi:** Opens the on-screen Wi-Fi network scanner and touch keyboard to connect to a new router or travel hotspot.
- **Reboot / Re-pair:** Re-triggers mDNS Core discovery handshake or restarts the ESP32.

---

## 🔑 3. Emergency PIN Reset Procedure

If the custom 4-digit PIN is forgotten, parents can recover access through three fail-safe methods:

### Method 1: Web Settings Portal (Local LAN)
If the device is connected to your local network:
1. Navigate to `http://<device-ip>/settings` or `http://yoto-controller.local/settings` in a web browser.
3. Under **Security & PIN**, view or change the 4-digit Parent PIN.

### Method 2: StoryDeck Core Admin Override
In Core-managed mode:
1. Open the StoryDeck Core Web Admin (`http://<core-server-ip>:5055/admin`).
2. Navigate to the **Hardware Displays** tab.
3. Select the Touch unit and click **Reset PIN**. Core will push a new PIN over the local REST API.

### Method 3: Hardware NVS Reset via Serial Monitor
Connect the board to a computer via USB-C:
```bash
pio device monitor -b 115200
```
Hold the physical **BOOT** button on the Waveshare board for 10 seconds. The console will report:
```text
[CONFIG] Factory PIN reset triggered via BOOT button. Default restored to: 1234
```

