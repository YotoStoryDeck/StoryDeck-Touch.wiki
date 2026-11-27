# Dual-Mode Operation: Core vs. Standalone

StoryDeck Touch is designed with dual-personality firmware: it functions as a lightweight hardware satellite in the **StoryDeck Core Homelab Ecosystem**, but can also operate as a 100% **Standalone Direct-to-Cloud Appliance** requiring zero local servers, containers, or self-hosted infrastructure.

---

## ⚖️ 1. Architecture Comparison Matrix

```mermaid
flowchart LR
    subgraph CoreMode["StoryDeck Core Mode (Managed)"]
        TouchCore["StoryDeck Touch\n(ESP32-S3)"]
        CoreServer["StoryDeck Core Hub\n(Local Docker :5055)"]
        ABS["Audiobookshelf\n(Local Library)"]
        YotoCloudCore["Yoto Developer Cloud"]
        YotoPlayerCore["Yoto Player / Mini"]

        TouchCore -->|"Plain HTTP / Fast JWT"| CoreServer
        CoreServer <-->|"Local API"| ABS
        CoreServer <-->|"OAuth2 / REST"| YotoCloudCore
        YotoCloudCore -.->|"Audio Stream"| YotoPlayerCore
    end

    subgraph StandaloneMode["Standalone Mode (Direct Cloud)"]
        TouchSolo["StoryDeck Touch\n(ESP32-S3)"]
        YotoCloudSolo["Yoto Developer Cloud\n(Auth0 + REST)"]
        AWSIoT["AWS IoT MQTT\n(WSS Live Status)"]
        YotoPlayerSolo["Yoto Player / Mini"]

        TouchSolo -->|"HTTPS TLS"| YotoCloudSolo
        TouchSolo <-->|"WSS TLS MQTT"| AWSIoT
        YotoCloudSolo -.->|"Audio Stream"| YotoPlayerSolo
    end
```

| Dimension | StoryDeck Core Mode (Recommended) | Standalone Mode (Direct Cloud) |
| :--- | :--- | :--- |
| **Server Requirement** | StoryDeck Core Docker container on LAN (`:5055`) | **None** (zero homelab infrastructure) |
| **Media Sources** | Audiobookshelf audiobooks, podcasts, and Yoto Cards | Official physical & Make-Your-Own (MYO) Yoto Cards only |
| **Listener Profiles** | Centrally provisioned listener profile with age curation & room lock | Single household account-wide card library |
| **ESP32 Memory Budget** | Light: plain HTTP REST to local IP; internal SRAM free | Tight: 2 concurrent TLS connections (mbedTLS in PSRAM) |
| **Network Footprint** | Local LAN only (`192.168.1.xxx`) | Direct internet access to `api.yotoplay.com` & AWS IoT |
| **Cover Art Caching** | Pre-cached 160×254 RGB565 card tiles (81,280 B) & 210×333 detail covers | Large 638×1011 PNGs downscaled locally to MicroSD |
| **Credentials on Device** | Ephemeral rotating JWT issued by Core upon Admin UI approval | Yoto Client ID and OAuth Refresh Token in NVS (Zero Client Secret; Public Client PKCE) |
| **Travel & Roaming** | Subnet proximity interlock stops ghost timers | Operates anywhere with standard Wi-Fi / hotspot |

---

## 🏠 2. StoryDeck Core Mode (Managed Homelab)

In Core Mode, the ESP32-S3 acts as a dedicated thin client. All heavy compute, cloud token rotation, and media synthesis tasks are handled by your local Docker server.

### Key Architectural Strengths:
1. **Audiobookshelf Streaming Integration:**
   - Listener can browse and stream your family's self-hosted audiobook collection directly to their bedroom Yoto Player without purchasing retail cards.
2. **RAM & CPU Efficiency:**
   - The ESP32 does not manage heavy TLS buffers. HTTP calls directly target `http://<core-server-ip>:5055`, keeping internal SRAM open for smooth 60fps LVGL touchscreen animations.
3. **Proximity & Travel Protection:**
   - StoryDeck Core verifies whether the bedroom player is physically present on the home Wi-Fi via WAN egress IP matching. If a listener takes their Yoto Mini on a car trip, bedtime sleep timers at home will not kill playback in the car.

---

## ☁️ 3. Standalone Mode (Direct Yoto Cloud)

Standalone Mode derives directly from Jay Heavner's upstream `yoto-esp32-controller`. The ESP32-S3 connects directly to Yoto's developer cloud APIs over Wi-Fi without needing a computer or Docker host running in the house.

### Key Architectural Strengths:
1. **Zero-Server Simplicity:**
   - Perfect for grandparents' houses, vacation cabins, or families who do not run a 24/7 homelab server.
2. **Direct AWS IoT MQTT Telemetry:**
   - Connects to `device/{id}/data/events` over WebSockets (WSS). Playback started from the physical buttons on the Yoto or the Yoto smartphone app reflects on the touchscreen within milliseconds.
3. **Automated Token Self-Refresh:**
   - Holds Yoto Developer credentials in encrypted NVS flash and automatically exchanges refresh tokens hourly.
4. **Local MicroSD Artwork Pipeline:**
   - Downloads original card art, downscales covers to disk, and warms the offline cache during idle bedtime hours.

---

## 🔄 4. Switching Modes On-The-Fly

You can switch an assembled Touch unit between Core Mode and Standalone Mode at any time without reflashing firmware:

### Via Local Web Portal (`/settings`)
1. Open `http://<device-ip>/settings` on a computer or phone connected to the same Wi-Fi.
2. In the **StoryDeck Integration** section, choose between `StoryDeck Core` and `Standalone Yoto Cloud`.
3. Enter the required connection parameters (Core URL for Managed, or Yoto OAuth tokens for Standalone) and click **Save Settings**, then click **Reboot now**.

