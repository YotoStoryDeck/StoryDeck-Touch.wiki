# PIN-Protected Settings Menu

The **Settings Menu** on StoryDeck Touch (and Tablet Kiosk) is protected by a 4-digit **Settings PIN** so listeners can browse and play freely without accidentally changing Wi-Fi networks, target speakers, sleep schedules, or screen brightness.

---

## 🔒 1. Opening the Settings Menu

- **On StoryDeck Touch Hardware:** Press and hold the gear icon (`⚙`) in the top-right corner for **2.5 seconds**, then enter the 4-digit **Settings PIN** (default: `1234`).
- **Lockout Protection:** Three wrong PIN attempts trigger a brief 10-second cooldown before another try.

---

## ⚙️ 2. Available Settings

1. **🌙 Sleep Timers & Bedtime:** Choose preset sleep timers (`15`, `30`, `45`, or `60` minutes, or `Off`). When a timer finishes, playback stops and the screen transitions to the Night Clock.
2. **🎯 Target Player (Profile vs. Locked):**
   - **Follow Profile (Default):** Plays audio on whichever Yoto Player is assigned to the active Listener Profile.
   - **Locked Speaker:** Binds the display permanently to one specific room speaker regardless of which Listener Profile is browsing.
3. **💡 Display, Night Clock & Wake Color:** Set screen brightness (`10%–100%`), idle timeout, Night Clock hours, clock size, and timezone (with optional morning color transition for visual wake cues).
4. **📶 Network, Mode & Firmware Updates:** View Wi-Fi strength, switch between **StoryDeck Core Mode** and **Standalone Mode**, open Wi-Fi setup, or re-pair with Core. Under `http://storydeck-touch.local/settings`, you can also toggle automatic boot/daily update checks on or off; the 4-digit **Settings PIN** is required before installing wireless OTA updates from `/ota-web` or `/settings`.

---

## 🔑 3. Recovering a Forgotten PIN

You can reset the 4-digit Settings PIN at any time using any of these options:
1. **Device Web Settings:** Open `http://<device-ip>/settings` (or `http://storydeck-touch.local/settings`) in a browser on your LAN and update the PIN under **Security & PIN**.
2. **StoryDeck Core Admin:** Open `/admin` → **Hardware Displays**, select the display, and click **Reset PIN**.
3. **USB Recovery (ESP32 Hardware):** Hold the physical **BOOT** button on the controller board for 10 seconds to restore the default PIN (`1234`).
