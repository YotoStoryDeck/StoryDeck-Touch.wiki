<p align="center">
  <img src="images/storydeck-icon.svg" alt="StoryDeck Logo" width="96" height="96">
</p>

# Welcome to StoryDeck Touch

**StoryDeck Touch** is the child-friendly touch-screen hardware client and browser-based companion appliance for the StoryDeck audio ecosystem. Designed primarily for the **Waveshare 4.3" ESP32-S3 Touch Display** (800×480 capacitive touch), StoryDeck Touch provides young children with a physical tactile jukebox to browse their audiobooks, podcasts, and music cards with intuitive controls, high-contrast visual cues, and zero commercial distractions.

---

## ⚡ Two Ways to Run: Standalone or with StoryDeck Core

StoryDeck Touch is engineered with **dual-personality firmware**: choose the topology that fits your home setup, and switch between them at any time from the on-screen settings menu without reflashing.

```mermaid
flowchart TD
    subgraph ModeChoice["Choose Your Operational Mode"]
        Standalone["☁️ Standalone Mode\n(Direct to Yoto Cloud)"]
        CoreMode["🏠 StoryDeck Core Mode\n(Managed Homelab)"]
    end

    subgraph StandaloneArch["1. Standalone Architecture (Zero Infrastructure)"]
        ESPStandalone["StoryDeck Touch\n(ESP32-S3 Display)"]
        YotoCloud["Yoto Developer Cloud & AWS IoT"]
        YotoDeviceA["Yoto Player / Mini"]
        ESPStandalone -->|"Direct HTTPS & WSS MQTT"| YotoCloud
        YotoCloud -.->|"Audio Stream"| YotoDeviceA
    end

    subgraph CoreArch["2. Core Managed Architecture (Homelab Server)"]
        ESPCore["StoryDeck Touch\n(ESP32-S3 Display)"]
        CoreHub["StoryDeck Core Hub\n(:5055 Docker / Python)"]
        ABS["Audiobookshelf\n(Local Audiobooks)"]
        YotoDeviceB["Yoto Player / Mini"]
        ESPCore -->|"Plain HTTP & Fast JWT"| CoreHub
        CoreHub <-->|"Local Streaming"| ABS
        CoreHub -.->|"Control Commands"| YotoDeviceB
    end

    Standalone --> StandaloneArch
    CoreMode --> CoreArch
```

### 1. ☁️ Standalone Mode (Direct-to-Cloud)
- **Zero Homelab / Server Needed:** Operates completely independently. No Docker containers, Raspberry Pis, or home servers required.
- **Direct Yoto Cloud Connection:** The ESP32-S3 connects directly over Wi-Fi to Yoto's developer REST APIs and AWS IoT MQTT broker using secure on-chip credentials.
- **Instant Setup:** Enter your Wi-Fi credentials and Yoto Developer keys via the built-in setup wizard or web portal (`http://yoto-controller.local/settings`), and your child's cards appear instantly.
- **Ideal For:** Grandparents' houses, secondary bedrooms, travel, or families wanting a simple, dedicated physical touch remote for official Yoto cards.

### 2. 🏠 StoryDeck Core Mode (Managed Homelab)
- **Audiobookshelf Streaming:** Extends beyond retail cards to stream your self-hosted audiobook collection directly to your child's Yoto Player.
- **Multi-Child Profiles:** Switch between personalized child accounts (e.g. Alex, Sam) with age-appropriate card curation, custom avatar badges, and separate favorites.
- **Lightweight & Fast:** Offloads heavy cloud TLS and image transcoding to the local StoryDeck Core server. The ESP32 communicates over fast, lightweight local HTTP with rotating per-device JWT security (paired via one-click approval in Core Web Admin).
- **Network Proximity Safety:** Interlocks with your home network so bedtime sleep timers running at home will not accidentally shut off playback if a child takes their Yoto Mini on a car trip.
- **Ideal For:** Homelabbers, multi-child families, and households integrating personal audiobook libraries with Yoto.

> [!TIP]
> Read the complete architectural comparison in **[Dual-Mode Operation: Core vs Standalone](Dual-Mode-Operation-Core-vs-Standalone)**.

---

## 🏛️ System Overview

```mermaid
flowchart TD
    subgraph Hardware["StoryDeck Touch Hardware"]
        ESP["ESP32-S3 Microcontroller\n(Waveshare 4.3-inch 800x480 Capacitive Touch)"]
        LVGL["LVGL GUI Engine / Webview Appliance"]
        LocalCache["SPI Flash / MicroSD Offline Cache"]
    end

    subgraph Companion["StoryDeck Tablet Kiosk"]
        Kiosk["Tablet Kiosk (/kiosk/)"]
    end

    subgraph Core["StoryDeck Core Hub (:5055)"]
        API["StoryDeck Core REST APIs\nBootstrap, Catalog, Player Control"]
    end

    subgraph Targets["Audio Target Players"]
        YotoPlayer["Yoto Player / Mini (Local Wi-Fi)"]
        DirectStream["Local Hardware DAC / Headphone Out"]
    end

    ESP -->|"HTTP REST Bootstrap & State"| API
    Companion -->|"HTTP REST Bootstrap & State"| API
    Core -.->|"Control Commands"| YotoPlayer
    ESP -.->|"Optional Direct Stream"| DirectStream
```

---

## 🌟 Key Features

- **Time-Aware Child Greetings:** Warm, personalized greeting screen displaying time of day (`"Good Morning!"`, `"Good Afternoon!"`, `"Good Evening!"`, `"Night Owl 🌙"`), current child profile, and quick-access profile switcher.
- **Card Aspect Ratios:** Optimized visual rendering for 160×254 book cards (matches real book covers) and 160×160 square podcast covers.
- **Persistent Now Playing Bar:** Slide-up mini-player with rapid 1-tap Play/Pause toggle, chapter progress indicators, and volume adjustments.
- **Bedtime Sleep Timers:** Direct sleep timer presets (15m, 30m, 45m, 60m, or Off) with dynamic countdown badges visible directly in the parent portal.
- **Target Player Roaming & Locking:** Flexible roaming mode (auto-selects player assigned to active profile) or locked player mode (binds touch display to a specific nursery or bedroom unit).
- **Subnet Proximity Awareness:** Real-time `✈️ AWAY` indicators when outside the home network to inform parents and children of remote connectivity mode.
- **PIN-Protected Grown-Ups Gate:** Secure 4-digit PIN lock keeping young children from altering Wi-Fi, audio targets, profile permissions, or sleep timers.

---

## 📚 Touch Wiki Pages

- **[Hardware Specifications](Hardware-Specifications)**: Bill of Materials, Waveshare 4.3" ESP32-S3 wiring, pinouts, 12MHz clock rules, and 3D enclosures.
- **[Firmware Flashing Guide](Firmware-Flashing-Guide)**: Flashing pre-built firmware binaries via Web Flasher or PlatformIO.
- **[Touch UI User Guide](Touch-UI-User-Guide)**: Navigating catalogs, chapter browsing, now-playing screen, and time-aware greetings.
- **[Grown-Ups Portal and PIN Security](Grown-Ups-Portal-and-PIN-Security)**: Entering the parent menu (2.5s gear hold + PIN), sleep timers, roaming vs locked players, and PIN reset SOP.
- **[Dual-Mode Operation: Core vs Standalone](Dual-Mode-Operation-Core-vs-Standalone)**: In-depth comparison of Core Managed mode (profiles, ABS, local caching) vs Standalone mode (direct Yoto Cloud, NVS tokens).
- **[Yoto Developer App & OAuth Setup (Standalone)](Yoto-Developer-App-&-OAuth-Setup)**: Registering a developer application at yoto.dev, generating PKCE tokens with `oauth_login.py`, and NVS flash provisioning for Standalone Touch.
- **[Tablet Kiosk (Core Web App)](https://github.com/YotoStoryDeck/StoryDeck-Core/wiki/Tablet-Kiosk)**: Deploying the browser-based touch interface on iPads, Android tablets, and wall mounts (served directly by StoryDeck Core at `/kiosk/`).
- **[Display, Touch & Hardware Troubleshooting](Troubleshooting-and-Diagnostics)**: Resolving white screens (12MHz pixel clock & ST7262 vertical porches), GT911 touch jitter, Wi-Fi setup fallback, and serial debug logs.
