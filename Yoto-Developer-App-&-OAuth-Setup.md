# Yoto Developer App & OAuth Setup (Standalone Touch)

> [!NOTE]
> **Only Required for Standalone Mode:**  
> This guide is strictly for running **StoryDeck Touch in Standalone Mode** (direct connection from the ESP32-S3 hardware to Yoto Cloud without a local server). If you run StoryDeck Touch paired with **StoryDeck Core**, the hardware requires zero developer credentials; Core handles all authentication via one-click approval in the Core Web Admin.

When operating in Standalone Mode, the ESP32-S3 controller acts as an autonomous hardware client. To allow the board to query your family's card library, download cover art, and send playback commands to your bedroom Yoto Player, you must register a free developer app with Yoto and perform a one-time OAuth authorization to seed your initial refresh token.

---

## 🔒 1. Architecture: Public Client + PKCE with Phone Bridge Onboarding

StoryDeck Touch uses a **Public Client with PKCE (RFC 7636)** architecture. In accordance with OAuth 2.0 best practices for embedded consumer hardware:
- **No Client Secret is stored on the physical device.**
- Release firmware binaries contain **zero pre-baked vendor keys**.
- The ESP32 hardware stores only your **Client ID** and the single-use rotating **`refresh_token`** in non-volatile storage (`NVS`).

```mermaid
flowchart LR
    subgraph S1["Phase 1: Boot & Scan"]
        direction TB
        Boot["1. Controller Boots\n(Release Firmware)"] --> Hotspot["Connects to Wi-Fi / AP\nShows QR Code on LCD"]
        Hotspot --> PhoneScan["2. Phone Scans QR\nOpens /settings portal"]
    end

    subgraph S2["Phase 2: Mobile Auth"]
        direction TB
        Form["3. Enter Client ID on Phone\nTap [🔑 Login with Yoto]"] --> YotoAuth["4. Yoto Auth0 Approval\n(login.yotoplay.com)"]
        YotoAuth --> Callback["5. Redirect to Controller\nhttp://<board-ip>/callback"]
    end

    subgraph S3["Phase 3: Activation"]
        direction TB
        TokenExchange["6. PKCE Token Exchange\nCode -> Rotating Token"] --> NVS["7. Store ONLY Tokens in NVS\n(Zero secrets stored)"]
        NVS --> Ready["8. Controller Reboots\nLoads Card Catalog!"]
    end

    S1 --> S2 --> S3
```

---

## 🛠️ 2. Step 1: Register Developer App at yoto.dev

1. Navigate to the **[Yoto Developer Dashboard](https://dashboard.yoto.dev)** and sign in with the primary Yoto listener account managing your household players.
2. Click **Create Application**.
3. Choose **Public Client**.
   > [!IMPORTANT]
   > Always select **Public Client**. Public clients use standard PKCE (Proof Key for Code Exchange) and do not use client secrets.
4. Set the **Application Name** (e.g., `StoryDeck Touch Standalone` or `Yoto Bedroom Controller`).
5. Under **Allowed Callback URLs**, enter:
   ```text
   http://127.0.0.1:8787/callback
   ```
   *(RFC 8252 requires loopback addresses for local non-HTTPS redirects)*.
6. Under **Scopes**, select:
   - ✅ `family:library:view` (*Required* – View the library of commercial and family Yoto cards)
   - ✅ `user:content:view` (*Required* – Read MYO card tracks and chapter markers)
   - ✅ `family:devices:view` (*Required* – Discover players linked to your family and online status)
   - ✅ `family:devices:control` (*Required* – Remotely command player playback, start tracks, and volume)
   - ✅ `offline_access` (*Required* – Retain persistent access via rotating Refresh Tokens)
   - ℹ️ `openid` & `profile` (*Included automatically by Yoto*)
   - ❌ `family:device-status:view` (*Do NOT check – triggers access_denied on unapproved developer accounts*)
7. Click **Save Changes**.
8. Copy your **Client ID** (e.g., `a1b2c3d4e5f6...`).

---

## 📱 3. Step 2: Phone Bridge Setup & Onboarding (Primary Workflow)

Because Yoto API tokens are long cryptographic strings, **they are never typed on the touchscreen**. First-boot provisioning is completed via your phone:

1. **Boot into Setup Mode:**
   - Power up your flashed Waveshare ESP32-S3 board.
   - If Wi-Fi is unconfigured, the display automatically shows the Wi-Fi scan list, or broadcasts a setup hotspot named `StoryDeck-Setup` (`192.168.4.1`).
   - The screen renders an on-screen **Setup QR Code** pointing to its local web server.
2. **Scan with Your Phone:**
   - Point your phone camera at the screen to open the web portal at `http://<board-ip>/settings` (or `http://192.168.4.1/settings`).
3. **Enter Client ID & Authorize:**
   - In the **Yoto Account** section, paste your **Client ID**.
   - Tap **`[🔑 Authenticate with Yoto]`**.
4. **Approve on Yoto Cloud:**
   - Your phone redirects to `login.yotoplay.com`.
   - Log in with your Yoto account and tap **Approve**.
5. **Automated Handshake:**
   - Yoto redirects back to the controller with an authorization code.
   - The ESP32 executes the PKCE token exchange directly, acquires the rotating `refresh_token`, and saves it into NVS flash (`yoto` namespace).
   - The screen updates immediately: `✅ Linked! Re-starting...` and transitions into your family's card library!

---

## 💻 4. Developer Alternative: CLI Token Minting (`oauth_login.py`)

If you are developing firmware modifications on a bench or testing on a headless development board before assembling the display:

1. Open your terminal in the `touch` development workspace.
2. Set your Client ID at the top of `oauth_login.py`:
   ```python
   CLIENT_ID = "YOUR_YOTO_CLIENT_ID"
   REDIRECT = "http://127.0.0.1:8787/callback"
   ```
3. Run:
   ```bash
   python oauth_login.py
   ```
4. Log into Yoto in the opened browser window. The script exchanges tokens and saves `.yoto_tokens.json`.
5. Open `http://<board-ip>/settings` on your phone/PC, paste the `"refresh_token"` string into **Refresh Token**, and click **Save & Reboot**.

---

## 🔍 5. On-Device Status Messages & Diagnostics

The firmware reports initialization state and diagnostic messages directly on the 800×480 touchscreen and over USB serial (115200 baud).

### On-Screen Display Boot Sequence:
1. `"Connecting to WiFi..."`
2. `"WiFi OK: 192.168.1.xxx\nFetching library..."`
3. If MicroSD is present: `"SD SDHC 30436 MB (cache ready)"`
4. The screen loads the **My Cards** cover thumbnail grid.

### Fallback Hotspot Behavior:
If the board fails to join your Wi-Fi network after 20 seconds, the display transitions to:
```text
WiFi not connected (2.4GHz only).

Join WiFi "StoryDeck-Setup" on a phone, open
http://192.168.4.1/settings
and enter your network + password.
```
While in hotspot mode, the background loop (`net_retry_cb`) continues attempting to join your home network every 30 seconds. Once connected and the library is fetched, the board automatically shuts down the setup hotspot (`WiFi.softAPdisconnect(true)`).

### Common Authentication Errors & Fixes:
- **`Fetching library...` loops indefinitely:** The refresh token has expired or is invalid. Open `http://<board-ip>/settings`, re-authenticate via your phone or paste a fresh refresh token, and reboot.
- **`access_denied: scopes that have not been pre-approved`:** An unapproved scope was requested. Ensure `family:device-status:view` is removed from your app registration at `yoto.dev`.
- **Target Player Does Not Respond to Play / Volume:** Ensure `device_id` matches your physical player's ID from `GET /device-v2/devices/mine`.
