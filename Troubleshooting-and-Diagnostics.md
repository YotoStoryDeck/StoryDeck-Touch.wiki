# Display, Touch & Hardware Troubleshooting

This guide provides diagnostic procedures and non-obvious engineering solutions for hardware, display, touch calibration, and network issues encountered on the **Waveshare ESP32-S3-Touch-LCD-4.3B** controller board.

---

## 🖥️ 1. Display & Visual Artifact Diagnostics

```mermaid
flowchart TD
    Issue["Display Problem Detected"]
    Issue --> SolidWhite{"Solid White Screen\n(Backlight on, no graphics)?"}
    Issue --> LeftFlicker{"Left-Edge Scanline Flicker\nDuring Network Traffic?"}
    Issue --> DimBacklight{"Backlight Does Not Turn On?"}

    SolidWhite -- Yes --> WhiteFix["Clock or sync porch mismatch.\nFix: set pclk_hz = 12 * 1000 * 1000 with 16-line vertical porches."]
    LeftFlicker -- Yes --> FlickerFix["PSRAM DMA underrun.\nFix: set dma_burst_size = 64 & bb_invalidate_cache = 1."]
    DimBacklight -- Yes --> ExpanderFix["CH422G I2C Expander failed.\nCheck EXIO2 pin write to register 0x24."]
```

### 1.1 Solid White Screen (No UI Renders)
- **Symptom:** Display backlight illuminates bright white, but no text, boot logo, or LVGL UI appears.
- **Root Cause:** Panel clock frequency or porch timing mismatch. On the ST7262 Waveshare 4.3" panel, running at 16 MHz causes memory contention, whereas running at 12 MHz without expanded porches can cause sync failures.
- **Resolution:** Verify your `rgb_panel_init` parameters in `include/hal_display.h` match the stabilized configuration:
  ```c
  esp_lcd_rgb_panel_config_t panel_conf = {
      .clk_src = LCD_CLK_SRC_DEFAULT,
      .timings = {
          .pclk_hz = 12 * 1000 * 1000, // 12 MHz eliminates PSRAM DMA contention
          .h_res = 800,
          .v_res = 480,
          .hsync_pulse_width = 4,
          .hsync_back_porch = 8,
          .hsync_front_porch = 8,
          .vsync_pulse_width = 4,
          .vsync_back_porch = 16,
          .vsync_front_porch = 16,
          .flags = {
              .pclk_active_neg = 1,
          },
      },
      ...
  };
  ```

### 1.2 Left-Edge Scanline Tearing & Jitter
- **Symptom:** A 2-to-8 pixel band along the left edge of the screen flickers or tears whenever a card thumbnail is downloading over Wi-Fi.
- **Root Cause:** PSRAM DMA underrun. The RGB peripheral constantly reads scanlines from the PSRAM framebuffer. When the Wi-Fi stack makes bursts of memory calls, the DMA FIFO runs dry mid-scanline.
- **Resolution:** Ensure the DMA burst flag and bounce buffer cache invalidation are enabled:
  ```c
  cfg.dma_burst_size = 64;               // Wider bursts keep scanline FIFO full
  cfg.flags.bb_invalidate_cache = 1;     // Relieves DCache pressure on PSRAM
  ```

### 1.3 Backlight Fails to Turn On
- **Symptom:** Serial logs indicate normal boot and Wi-Fi connection, but the screen remains completely black.
- **Root Cause:** The backlight is not driven directly by an ESP32 GPIO; it is driven by pin `EXIO2` of the onboard **CH422G I²C I/O expander** at address `0x24`.
- **Resolution:** Confirm that the CH422G expander init sequence runs in `include/hal_i2c.h` prior to panel initialization:
  ```c
  // Configure EXIO2 HIGH on CH422G (0x24) to enable backlight
  Wire.beginTransmission(0x24);
  Wire.write(0x01); // EXIO output register
  Wire.write(0x04); // Assert EXIO2 (Bit 2)
  Wire.endTransmission();
  ```

---

## 👆 2. Touchscreen & GT911 Calibration

### 2.1 Touch Input "Snaps Back" or Stutters During Scrolling
- **Symptom:** Swiping down through cards starts scrolling, but releases prematurely and snaps back to the top of the grid.
- **Root Cause:** The Goodix GT911 controller does not return fresh coordinate packets on every single poll cycle. If your input driver interprets "no new touch packet" as finger released, LVGL registers an immediate `LV_INDEV_STATE_RELEASED` event mid-drag.
- **Resolution:** Hold the previous touch coordinate state between polls and only register a release after a 60ms timeout with zero coordinates detected.

### 2.2 Inverted Touch Coordinates
- **Symptom:** Tapping the bottom-left corner of the screen triggers a button in the top-right corner.
- **Resolution:** Ensure coordinate translation matches the native landscape panel mapping:
  ```c
  void gt911_read(lv_indev_drv_t *drv, lv_indev_data_t *data) {
      if (touch_has_contact()) {
          data->point.x = raw_touch_x; // Top-left origin: 0 to 799
          data->point.y = raw_touch_y; // Top-left origin: 0 to 479
          data->state = LV_INDEV_STATE_PRESSED;
      } else {
          data->state = LV_INDEV_STATE_RELEASED;
      }
  }
  ```

---

## 📶 3. Network, Wi-Fi & Pairing Troubleshooting

### 3.1 Device Enters `StoryDeck-Setup` Hotspot on Boot
- If the ESP32 fails to connect to its saved Wi-Fi SSID after 3 attempts, it safely falls back to Access Point mode:
  1. Connect your phone or laptop to Wi-Fi network `StoryDeck-Setup`.
  2. A captive portal should automatically open. If not, browse to `http://192.168.4.1/settings`.
  3. Re-enter your home 2.4 GHz Wi-Fi SSID and password (note: the ESP32-S3 does not support 5 GHz Wi-Fi).
  4. Tap **Save & Reboot**.

### 3.2 Standalone Mode: Cards Fail to Load / 401 Unauthorized
- **Symptom:** In Standalone Mode, the grid displays "Syncing library..." and fails to load card covers.
- **Root Cause:** Expired or invalid Yoto OAuth refresh token in NVS memory.
- **Resolution:**
  1. Generate a new refresh token using `python oauth_login.py` on your computer.
  2. Open the device settings portal at `http://<board-ip>/settings`.
  3. Paste the new refresh token into the **Refresh Token** field and click **Save & Restart**.

### 3.3 Core Mode: Discovery Fails (mDNS Timeout)
- **Symptom:** Touch display reports `"Searching for StoryDeck Core..."` indefinitely.
- **Common Fixes:**
  - **Multicast Reflection:** If your Core server is on a management VLAN (`<mgmt-vlan-cidr>`) and your Touch controller is on an IoT VLAN (`<iot-vlan-cidr>`), verify that **mDNS reflection / Avahi** is enabled on your router.
  - **Static IP Override:** Access the Grown-Ups Portal or `http://<device-ip>/settings` and manually enter the Core server IP: `http://<core-server-ip>:5055`.

---

## 🔍 4. Serial Console Diagnostic SOP

To inspect live boot logs and crash traces, connect the USB-C cable to your computer and launch the PlatformIO serial monitor:

```bash
pio device monitor -b 115200
```

### Healthy Boot Sequence Checklist
```text
[BOOT] ESP32-S3 booting StoryDeck Touch v1.2.0 (Waveshare S3-4.3B)
[PSRAM] 8388608 bytes total Octal PSRAM initialized
[EXPANDER] CH422G found at 0x24. Backlight asserted on EXIO2.
[PANEL] 800x480 RGB parallel initialized at 16.0MHz (1 FB + bounce buffer)
[TOUCH] GT911 detected at 0x5D (Resolution: 800x480)
[WIFI] Connected to HomeIoT (IP: <touch-device-ip>, RSSI: -54 dBm)
[MDNS] Found StoryDeck Core at <core-server-ip>:5055
[BOOTSTRAP] Authenticated. Token valid. Child Profile: Alex
[UI] Catalog loaded: 24 Yoto cards, 18 ABS audiobooks. Rendering home grid.
```

