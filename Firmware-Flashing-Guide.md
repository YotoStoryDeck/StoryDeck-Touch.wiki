# Firmware Flashing & Provisioning Guide

This guide covers building, flashing, and provisioning the **StoryDeck Touch** firmware onto the **Waveshare ESP32-S3-Touch-LCD-4.3B** hardware. It provides step-by-step setup workflows for both operating models:
1. **☁️ Standalone Mode:** Direct-to-Cloud with zero local server infrastructure.
2. **🏠 StoryDeck Core Mode:** Managed satellite connected to your local homelab Docker server.

---

## 🚀 1. Flashing Pre-Built Binaries (Recommended)

No C++ toolchain or PlatformIO installation is needed to flash release builds:

### Web Browser Flashing (Chrome / Edge)
The easiest way to flash your StoryDeck Touch is directly through your web browser using the official Web Installer:

1. Connect your Waveshare ESP32-S3 board to your computer using a quality USB-C data cable.
2. Open the **[StoryDeck Touch Web Installer](https://yotostorydeck.github.io/StoryDeck-Touch/)** in Google Chrome or Microsoft Edge.
3. Choose your hardware target from the target selector and select a release channel (`Stable Release` recommended for daily bedside use, or `Pre-Release / Beta`) and version from the historical version dropdown (`releases.json` v2).
4. Click **Connect & Install StoryDeck Touch**.
5. In the browser popup, select the serial COM port corresponding to your ESP32-S3 (typically labeled *USB JTAG/serial debug unit* or *CP210x*) and click **Connect**.
6. Select **Install StoryDeck Touch**, check **Erase device**, and click **Next**.
7. The browser will automatically flash the bootloader, partition table, boot_app0, and application firmware in under 60 seconds!

### CLI Flashing via `esptool.py`
If you prefer the command line:
```bash
pip install esptool

# Flash combined factory release binary at flash offset 0x0:
esptool.py -p COM3 -b 921600 write_flash 0x0 firmware.factory.bin

# Or flash individual build partitions:
esptool.py -p COM3 -b 921600 write_flash \
  0x0000  bootloader.bin \
  0x8000  partitions.bin \
  0xe000  boot_app0.bin \
  0x10000 firmware.bin
```

---

## 🛠️ 2. Building from Source via PlatformIO & Build Skill

For developers customizing LVGL layouts, network routines, or adjusting driver configurations:

### 1. Prerequisites
- [Visual Studio Code](https://code.visualstudio.com/) with the **PlatformIO IDE** extension.
- Git.
- Python 3.10+.

### 2. Supported Target Environments
PlatformIO defines three distinct build environments in `platformio.ini`:
- **`waveshare-s3-43b`**: Production USB-C build with USB-CDC serial logging enabled.
- **`waveshare-s3-43b-ota`**: Production build configured for wireless Over-The-Air deployment (`upload_protocol = espota`).
- **`wokwi`**: Desktop web browser simulation target (headless simulation, virtual SD, core URL loopback).

### 3. Over-The-Air (OTA) Updates
> [!IMPORTANT]
> **Minimum Version & Hardware Requirement:** Wireless OTA updates via the Web Installer and the built-in update checker require **StoryDeck Touch `v0.1.0+`** initially flashed over USB-C on a **Waveshare ESP32-S3-Touch-LCD-4.3B** and connected to Wi-Fi. (Earlier pre-release firmware must update once via USB-C or `/update` first.) OTA updates preserve your saved Wi-Fi credentials, settings, and Yoto login.

#### Option A: StoryDeck Core Web Admin Remote OTA & 1-Click Rollback *(With StoryDeck Core)*
1. Open **Web Admin (`http://<core-ip>:5055/admin`) → Hardware Displays**.
2. In the **Firmware Repository (Remote OTA)** card, click **🔄 Check Upstream Releases** to download official releases from `YotoStoryDeck/StoryDeck-Touch`, or click **📦 Upload Firmware (.bin)** to upload a custom compiled `firmware.bin`.
3. Open a Touch device's menu and select **🚀 Push Firmware / Rollback** (or click **🚀 Update All Touch** in the toolbar). Core pushes the update, verifies its SHA-256 checksum, and automatically rolls back if startup self-tests fail.

#### Option B: Web Installer OTA & Built-In Update Checker *(Without StoryDeck Core / Standalone Mode)*
Works in **Standalone Mode** or **Core Mode** using any browser on the same Wi-Fi network—no server or build tools required:
1. **Via the Web Installer (Wireless Update Tab):** Open the **[StoryDeck Touch Web Installer](https://yotostorydeck.github.io/StoryDeck-Touch/)**, switch to **Wireless Update (OTA)**, enter `storydeck-touch.local` (or your board's IP), and click **Send Update to Device**. Your browser opens the device's confirmation page—enter your 4-digit **Settings PIN** and click **Install Update Now**.
2. **Via the Device's Settings Page:** StoryDeck Touch checks for new releases automatically on boot and once every 24 hours. Open `http://storydeck-touch.local/settings` (or `http://<device-ip>/settings`), click **Check for Updates**, and click **Install** when an update is available (prompts for your 4-digit **Settings PIN**).
3. **Manual `.bin` Upload (Fallback for Older Firmware):** Download `firmware.bin` (the application binary—**not** `firmware-merged.bin` or `firmware.factory.bin`) from [Releases](https://github.com/YotoStoryDeck/StoryDeck-Touch/releases), open `http://storydeck-touch.local/update` (or `http://<device-ip>/update`), select **Firmware**, and upload `firmware.bin`.

#### Option C: PlatformIO CLI (`ArduinoOTA` — Without StoryDeck Core)
```bash
pio run -e waveshare-s3-43b-ota -t upload --upload-port storydeck-touch.local
# Or target the device's IP directly:
pio run -e waveshare-s3-43b-ota -t upload --upload-port <DEVICE_IP>
```

> [!TIP]
> If a flash ever fails or bricks USB enumeration, unplug the USB-C cable, hold the board's physical **BOOT** button, plug the cable back in, release the button, and re-flash over USB-C via the Web Flasher or `pio run -e waveshare-s3-43b -t upload`.

---

## 4. Setup Workflow: Standalone Mode (Direct-to-Cloud)

In Standalone Mode, StoryDeck Touch connects straight to Yoto's developer APIs over your home Wi-Fi with zero local servers or Docker containers.

```mermaid
flowchart LR
    Flash["1. Flash Firmware"] --> WiFi["2. Connect 2.4 GHz Wi-Fi\n(On-Screen or Hotspot)"]
    WiFi --> ModeSelect["3. Select 'Standalone Mode'\non Display"]
    ModeSelect --> OAuth["4. Authorize Yoto Cloud\n(QR Code / OAuth Script)"]
    OAuth --> Ready["5. Ready: Live Library & MQTT Controls"]
```

### Step 1: Connect Wi-Fi
- On initial boot, the board scans 2.4 GHz networks and displays visible SSIDs.
- Tap your home Wi-Fi SSID and enter your password using the on-screen touch keyboard.
- *Fallback:* If Wi-Fi fails to connect after 3 attempts, the board broadcasts a setup hotspot named `StoryDeck-Setup` (`192.168.4.1`) with a mobile setup portal.

### Step 2: First-Boot Onboarding: Phone Bridge Setup (Public Client + PKCE)

Under the **Public Client with PKCE** architecture:
- **No Client Secret is ever required or stored on the board.**
- Release firmware binaries contain **zero pre-compiled vendor credentials**.
- The hardware stores only your `Client ID` and rotating `refresh_token` in non-volatile flash (`NVS`).

#### The Phone Bridge Onboarding Flow:
1. **Register a Public App at [yoto.dev](https://dashboard.yoto.dev):**
   - Application Type: **Public Client**.
   - Allowed Callback: `http://127.0.0.1:8787/callback`.
   - Copy your **Client ID**.
2. **Scan Setup QR Code:**
   - On boot, the Touch screen displays an on-screen Setup QR Code pointing to its local web portal (`http://<board-ip>/settings`).
   - Scan the QR code with your smartphone camera.
3. **Authenticate via Phone:**
   - In the web portal on your phone, paste your **Client ID** and tap **`[Authenticate with Yoto]`**.
   - Your phone redirects to `login.yotoplay.com`. Log in and tap **Approve**.
   - Yoto redirects back, and the controller captures the authorization code via PKCE and acquires the rotating `refresh_token`.
4. **Instant Activation:**
   - The board writes the tokens to NVS (`yoto` namespace), reboots, and immediately begins loading your listener's card library!

---

## 5. Setup Workflow: StoryDeck Core Mode (Managed Homelab)

In Core Mode, all cloud authentication, Audiobookshelf streaming, and listener profile curation are delegated to your self-hosted StoryDeck Core server (`:5055`). The Touch display operates as a zero-credential, high-speed thin client.

```mermaid
flowchart LR
    Flash["1. Flash Firmware"] --> WiFi["2. Connect 2.4 GHz Wi-Fi\n(On-Screen or Hotspot)"]
    WiFi --> ModeSelect["3. Select 'StoryDeck Core'\non Display"]
    ModeSelect --> Discover["4. Auto-Discover Core Server\n(mDNS / LAN Announcement)"]
    Discover --> Pair["5. Admin Approval\n(/admin Hardware Tab)"]
    Pair --> Ready["6. Ready: Multi-Profile & ABS Library"]
```

### Step 1: Connect Wi-Fi
- Select your Wi-Fi SSID from the on-screen scan list and enter the password.

### Step 2: Select Operational Mode
- On the mode selection screen, tap **StoryDeck Core (Recommended)**.

### Step 3: Discovery & Pairing Gate
1. **Auto-Discovery & Announce:** The controller searches your local subnet for StoryDeck Core via mDNS (`_storydeck-core._tcp.local`) or uses the configured Core URL (default: `http://<core-ip>:5055`). The device self-announces its MAC address, IP address, and friendly name to `POST /api/devices/register`.
2. **Quarantine State:** Core enters the device into the database in quarantine (`is_approved = 0`) and returns `HTTP 202 Pending Approval`.
3. **Pairing Screen & QR Code:** The Touch display presents the dedicated Pairing Screen showing its MAC address, connection status, and a QR code pointing directly to `http://<core-ip>:5055/admin/settings#hardware`.
4. **Admin Approval in Portal:**
   - Open your browser to the StoryDeck Core Web Admin (`http://<core-ip>:5055/admin`).
   - Navigate to the **Hardware Displays** tab.
   - You will see the pending display listed under **Quarantined / Unpaired Devices** with its MAC address and IP.
   - Select the listener profile to assign (e.g. *Alex*), assign a friendly room name, and click **Approve Display**.
5. **Instant Activation:** The display polls every 10 seconds. Upon approval (`HTTP 200`), StoryDeck Core issues a rotating JWT access token. The display automatically dismisses the pairing screen and loads the listener's personalized catalog, including both Yoto Cards and self-hosted Audiobookshelf titles!

---

## 6. Switching Modes Later

You can switch between Standalone Mode and Core Mode at any time without connecting a USB cable or reflashing:

### Via Local Web Portal (`/settings`)
1. Open `http://<device-ip>/settings` on a computer or phone connected to the same Wi-Fi.
2. In the **StoryDeck Integration** section, choose between `StoryDeck Core` and `Standalone Yoto Cloud`.
3. Enter the required connection parameters (Core URL for Managed, or Yoto OAuth tokens for Standalone) and click **Save Settings**, then click **Reboot now**.