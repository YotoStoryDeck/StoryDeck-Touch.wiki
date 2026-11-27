<p align="center">
  <img src="images/storydeck-icon.svg" alt="StoryDeck Logo" width="96" height="96">
</p>

# Welcome to StoryDeck Touch

**StoryDeck Touch** is a dedicated touchscreen companion controller for **Yoto Players**. Built primarily for the **Waveshare 4.3" ESP32-S3 Touch Display**, it gives listeners a clean, responsive bedside jukebox to browse cover art, pick chapters, and play audio without a phone or tablet nearby.

---

## ⚡ Two Ways to Run: Standalone or with StoryDeck Core

Choose the setup that fits your environment, and switch anytime from the on-screen settings menu without reflashing:

```mermaid
flowchart TD
    Mode["Choose Mode"] --> Standalone["☁️ Standalone Mode\n(Direct to Yoto Cloud)"]
    Mode --> CoreMode["🏠 StoryDeck Core Mode\n(Managed Hub)"]
```

### 1. ☁️ Standalone Mode (Direct-to-Cloud)
- **No Server Needed:** Connects directly over Wi-Fi to your Yoto account.
- **Quick Setup:** Enter Wi-Fi details and link your Yoto account via the setup wizard to show your Yoto cards right away.
- **Great For:** Secondary rooms, travel, or simple Yoto-only setups.

### 2. 🏠 StoryDeck Core Mode (Recommended)
- **Audiobookshelf + Yoto Together:** Browse both your Yoto cards and self-hosted Audiobookshelf books.
- **Listener Profiles & Curation:** Switch between curated Listener Profiles with custom avatars, allowed libraries, and favorites.
- **Travel Safety:** Works with Core's proximity detection (`✈️ AWAY`) so scheduled sleep timers at home will not turn off a player traveling away.

> [!TIP]
> See **[Dual-Mode Operation: Core vs Standalone](Dual-Mode-Operation-Core-vs-Standalone)** for a full comparison.

---

## 🌟 Key Features

- **Time-Aware Welcome Screen:** Displays friendly time-of-day greetings (*"Good Morning!"*, *"Good Afternoon!"*, *"Good Evening!"*, *"Night Owl 🌙"*) and quick Listener Profile switching.
- **Rich Cover Art & Chapter Browsing:** High-contrast grids with favorites (`★`), source badges, and navigable chapter lists with 16×16 icons.
- **Now Playing Controls:** Real-time progress bar, `±30s` skip, chapter navigation, play/pause, and volume controls within your Yoto limits.
- **Sleep Timers & Night Clock:** Quick timer presets (`15m`, `30m`, `45m`, `60m`, `Off`) plus a dimmable Night Clock with optional color wake indicator.
- **Roaming or Locked Speaker:** Follow the active Listener Profile's player or lock the screen to a single room speaker.
- **PIN-Protected Settings Menu:** 4-digit **Settings PIN** prevents accidental changes to Wi-Fi, target speakers, or timers.

---

## 📚 Touch Wiki Pages

- **[Hardware Specifications](Hardware-Specifications)**: Supported display hardware, wiring, and 3D-printable enclosures.
- **[Firmware Flashing Guide](Firmware-Flashing-Guide)**: Installing pre-built firmware via Web Flasher or PlatformIO.
- **[Touch UI User Guide](Touch-UI-User-Guide)**: Browsing the catalog, chapters, and Now Playing controls.
- **[PIN-Protected Settings](PIN-Protected-Settings)**: Accessing the Settings Menu, sleep timers, Night Clock, and PIN reset steps.
- **[Dual-Mode Operation: Core vs Standalone](Dual-Mode-Operation-Core-vs-Standalone)**: Choosing between Core Mode and Standalone Mode.
- **[Yoto Developer App & OAuth Setup](Yoto-Developer-App-&-OAuth-Setup)**: Connecting Standalone Touch to Yoto.
- **[Tablet Kiosk (Core Web App)](https://github.com/YotoStoryDeck/StoryDeck-Core/wiki/Tablet-Kiosk)**: Running the browser-based Touch interface at `/kiosk/`.
- **[Troubleshooting & Diagnostics](Troubleshooting-and-Diagnostics)**: Resolving display, touch, Wi-Fi, and log issues.
