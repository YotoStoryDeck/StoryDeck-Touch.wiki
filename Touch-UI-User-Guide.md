# Touch UI & Screen Navigation Guide

StoryDeck Touch is designed from the ground up for toddlers and young children. Every screen uses large, high-contrast touch targets, joyful animations, and zero commercial distractions.

---

## 📱 1. Core Screen Hierarchy (Physical Appliance)

On the physical StoryDeck Touch bedside display, the user interface boots directly into the assigned child's catalog with zero friction, eliminating complicated login screens or multi-step navigation for bedtime:

```mermaid
flowchart TD
    Catalog["Catalog Grid View\n(160×254 Card Covers, All & Series Tabs)"] --> Detail["Card Detail & Chapter Browser\n(210×333 Art, Tracklist & 16×16 Pixel Icons)"]
    Detail --> NowPlaying["Now Playing Screen\n(Cover Art, Progress, Transport & Volume Ceiling)"]
    NowPlaying --> NowBar["Persistent Bottom NowBar\n(Quick 1-Tap Play/Pause Toggle)"]
    NowBar --> Catalog
    Catalog -.-> NightClock["Night Clock Screensaver\n(Low-Glare Bedside Clock)"]
    Catalog --> GrownUps["Grown-Ups Portal\n(4-Digit PIN Security Modal)"]
```

---

## ⚖️ 2. Hardware Touch vs. Tablet Kiosk Differentiators

While the physical ESP32-S3 Touch controller and the browser-based Tablet Kiosk share the same visual design language and theme, their landing workflows are tailored for their specific physical environments:

| Feature | Physical StoryDeck Touch (ESP32-S3) | Tablet Kiosk (`/kiosk/`) |
| :--- | :--- | :--- |
| **Primary Placement** | Dedicated bedside / nightstand appliance in a child's bedroom | Shared communal tablet (playroom, kitchen, living room wall) |
| **Landing Workflow** | **Direct to Catalog Grid:** Boots straight to the assigned child's curated library (zero taps required). | **Interactive Profile Picker:** Greets children with time-aware greetings and circular avatar bubbles. |
| **Profile Management** | Centrally provisioned & locked by parents in Core Admin (`/admin/settings#hardware`). | Dynamically switched on-screen by siblings tapping their avatar portraits. |
| **Navigation Header** | Displays target **Player Status Pill** (connection dot + Yoto player name). | Displays active **Child Avatar Badge** (tap to switch active profile). |
| **Category Tabs** | **`Catalog`**, **`Series`**, and **`Recently Played`** top navigation pills | **`Catalog`**, **`Series`**, and **`Recently Played`** top navigation pills |
| **Security & Settings** | On-screen 4-digit Parent PIN modal (`open_pin_modal`) | Web admin authentication / PIN modal |

> [!NOTE]
> For complete documentation on the communal multi-child profile landing screen and tablet setup, see the [Tablet Kiosk & Browser Companion](https://github.com/YotoStoryDeck/StoryDeck-Core/wiki/Tablet-Kiosk) guide.

---

## 👶 3. Physical Touch Screen Walkthroughs

### 1. Curated Rotating Catalog Grid & Two-Level Series Navigation
The catalog screen is the primary hub of the bedside appliance:
- **Top Navigation Bar:**
  - **Player Status Pill (Top-Left):** A 240×38 px pill displaying a live connection status dot (🟢 Online, 🟠 Idle/Streaming, ⚫ Offline) alongside the target Yoto player name (e.g., *Nursery Mini*).
  - **Category Pills (Top-Right):** Quick-filter tabs for **`Catalog`** (96×38 px), **`Series`** (82×38 px), and **`Recently Played`** (164×38 px). The active tab highlights with an energetic red pill (`#E5352B`). Switching tabs resets any active series drill-down.
  - **Grown-Ups Settings Gear (Far-Right):** Tapping the gear icon prompts for the 4-digit Parent PIN to access Wi-Fi, audio output target, night clock, and diagnostic settings.

- **Curated Rotating Library Mix (`Catalog` Tab):**
  - **60-Card Managed Limit:** Replaces flat, unmanageable 150+ card lists with a focused 60-card rotating library (configurable in settings/admin) to prevent toddler choice paralysis and keep PSRAM usage lean.
  - **Last Played at Top:** The child's most recently listened audiobooks sort directly to the top of the grid for effortless one-touch resumption.
  - **Sticky Favorites:** Pinned favorites and seasonal highlights (tagged by parents) always remain sticky in the grid with a cheerful ⭐ badge.
  - **Series Book #1 Discovery Prioritization:** When introducing series in the daily discovery pool, Book #1 (or the lowest unplayed book) is prioritized so children never encounter late sequels before the first book.
  - **Physical Card Ownership Awareness:** Cards marked as physically owned receive a reduced discovery weighting, allowing digital-only cards to shine on the touchscreen.

- **Dedicated `Recently Played` Tab:**
  - **Past 7-Day Window:** Aggregates and displays audiobooks played within the past 7 days based on ISO-8601 timestamps (`last_played_at`).
  - **Chronological Resumption:** Sorts recent listens in reverse chronological order (newest first) for seamless one-tap playback resumption.
  - **Pinned Favorites Inclusion:** Pinned highlight favorites (`is_highlight`) are automatically included alongside the synthetic "Yoto Daily" card.
  - **Graceful Empty State:** Displays `"No audiobooks played in the past 7 days."` if no items were listened to in the active window.

- **Two-Level Series & Group Collection Browser (`Series` Tab):**
  - **Level 1 (Series Browser):** Renders one collection card tile per series/group, displaying the cover art of Book #1, a clean number-only count badge (e.g. `(7)`), and the series title. Single-book singles can be excluded via settings.
  - **Level 2 (Tracklist View):** Tapping a series collection card opens its dedicated sequence view with a full-width header featuring a **`⬅ Back to Series`** button, series title, and sequence-ordered cards (with `#1`, `#2`, `#3` badges).
  - **Multi-Membership Support:** "Series" encompasses both Audiobookshelf Series and Yoto Groups; books belonging to multiple series appear seamlessly across all appropriate collections.

- **High-Performance Blit Engine:**
  - Viewport-pooled 160×254 px card tiles blit without polygon corner clipping, delivering rock-solid 60 FPS scrolling. MicroSD cover reads are strictly synchronized to scroll completion (`LV_EVENT_SCROLL_END`), completely eliminating bus contention with the ST7262 RGB panel.

### 2. Card Detail & Chapter Browser
Tapping any card in the catalog opens the detail screen:
- **High-Resolution Artwork:** Displays the 210×333 px book cover with full title, author, and series index.
- **Direct Series Navigation:** If the book belongs to a series, an interactive **`Series: [Series Name] ›`** button appears beneath the title, jumping directly to the Level 2 series tracklist.
- **Chapter Tracklist:** Lists all tracks with custom 16×16 pixel art icons matching the physical Yoto player display.
- **Play & Resume Buttons:** Large, easy-to-tap buttons to start playback from the beginning or resume the last saved listening position.
- **Direct Chapter Scrubbing:** Children can tap any individual chapter in the tracklist to start playback directly from that chapter!

### 3. Now Playing Screen & Volume Ceiling
When audio is actively playing, tapping the bottom mini-bar opens the full player view:
- **Full Display Artwork:** Shows high-contrast artwork (170×170 px) with ambient blurred backdrop.
- **Transport Controls:** Tactile, kid-friendly buttons for Previous Track, 30-Second Rewind, Play/Pause, 30-Second Fast-Forward, and Next Track.
- **Parent-Enforced Volume Slider:** The on-screen volume slider dynamically honors the device volume ceiling (`volume_max`) configured natively in the official Yoto smartphone app, preventing toddlers from cranking bedtime stories too loud.
- **Live Playback Sync:** Bi-directional sync with the physical Yoto player; pause/play commands from the physical Yoto knobs reflect on the touchscreen within milliseconds.

### 4. Persistent Bottom Mini Player Bar (NowBar)
- Appears persistently across both the Catalog Home and Detail screens whenever a story is playing.
- Displays the current book thumbnail, track title, and an instant **1-Tap Play/Pause Toggle** without forcing the child onto the full player screen.
- Tapping anywhere outside the pause button smoothly expands into the full **Now Playing** screen.

### 5. Bedside Night Clock Screensaver
- Automatically activates during evening and bedtime hours after a period of inactivity (configurable in settings, default 2 minutes).
- **Low-Glare Night Display:** Dim digital clock against a warm, deep black backdrop with configurable Red (Bedtime) and Green (OK-to-wake) indicators.
- **Date Display:** Displays day of week and full date (e.g. `Friday, November 6, 2026`) directly beneath the digital clock.
- **Burn-In Protection (Orbital Pixel Shifting):** Subtle 8-point orbital pixel shifting (±4 to ±6 px radius) shifts the clock container periodically to prevent static OLED/LCD retention.
- **Instant Wake on Tap:** Touching anywhere on the screen immediately wakes the display and returns directly to the catalog grid.
