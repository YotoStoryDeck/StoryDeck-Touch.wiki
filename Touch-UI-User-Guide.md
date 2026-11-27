# Touch UI & Screen Navigation Guide

**StoryDeck Touch** is designed for quick, distraction-free browsing with large, high-contrast cover art and touch-friendly controls.

---

## 📱 1. Screen Overview

```mermaid
flowchart TD
    Catalog["Catalog Grid View\n(All, Series & Recently Played)"] --> Detail["Card Detail & Chapters"]
    Detail --> NowPlaying["Now Playing Screen"]
    NowPlaying --> NowBar["Bottom NowBar Mini-Player"]
    NowBar --> Catalog
    Catalog -.-> NightClock["Night Clock Screensaver"]
    Catalog --> SettingsMenu["PIN-Protected Settings Menu\n(4-Digit Settings PIN)"]
```

---

## ⚖️ 2. StoryDeck Touch vs. Tablet Kiosk

| Feature | StoryDeck Touch (Bedside Hardware) | Tablet Kiosk (`/kiosk/`) |
| :--- | :--- | :--- |
| **Best For** | Dedicated bedroom or room nightstand controller | Shared iPads, Android/Fire tablets, or wall mounts |
| **Start Screen** | Opens straight into its assigned Listener Profile catalog | Opens to a shared **Listener Profile Switcher** |
| **Switching Profiles** | Locked to one profile (change only in Core Admin or PIN-protected Device Settings) | Switch anytime from the top-left profile badge |
| **Navigation Tabs** | **Catalog**, **Series**, **Recently Played** | **Catalog**, **Series**, **Recently Played** (+ live search & source filters) |
| **Settings Lock** | 2.5s hold on gear icon + 4-digit **Settings PIN** | Tap gear icon + 4-digit **Settings PIN** |

---

## 🎧 3. Walking Through Each Screen

### 1. Catalog, Series & Recently Played
- **Top Bar:** Shows the active Yoto Player status dot (`🟢 Online`, `🟠 Idle`, `⚫ Offline`, `✈️ AWAY`), **Catalog / Series / Recently Played** tabs, and the **Settings** gear (`⚙`).
- **Catalog Tab:** Shows the curated library rotation (`60` cards by default on Touch), keeping recently listened items and pinned favorites (`★`) easy to reach and keeping multi-book series ordered from Book #1.
- **Recently Played Tab:** Lists stories listened to in the past 7 days newest-first, plus pinned favorites.
- **Series Tab:** Groups multi-book series under a single cover card; tap any series to browse all books in numbered sequence.

### 2. Card Detail & Chapters
- Displays large cover artwork, author/series details, a shortcut to the full series, and a scrollable chapter list with custom 16×16 icons.
- Tap **Play**, **Resume**, or any individual chapter row to start listening right from that spot.

### 3. Now Playing & Bottom Mini-Player
- **Now Playing:** Large cover art with progress bar, `±30s` skip, previous/next chapter buttons, play/pause, and a volume slider capped automatically at your Yoto Player's configured volume limit.
- **Bottom NowBar:** Stays pinned across Catalog and Detail screens whenever audio is active for 1-tap play/pause or opening the full player.
