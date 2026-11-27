# Hardware Specifications & Bill of Materials

This document provides complete hardware specifications, pinouts, display timing requirements, and assembly details for the **StoryDeck Touch** bedside controller.

---

## 🛠️ 1. Supported Development Board

StoryDeck Touch is engineered specifically for the **[Waveshare ESP32-S3-Touch-LCD-4.3B](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4.3B)** (Revision 1.1).

| Subsystem | Specification |
| :--- | :--- |
| **Microcontroller** | ESP32-S3-WROOM-1-N16R8 (Dual-core 32-bit Xtensa LX7 @ 240 MHz) |
| **Flash Memory** | 16 MB Quad SPI Flash (Dual OTA partition table support) |
| **PSRAM** | 8 MB Octal SPI PSRAM (Required for high-resolution 800×480 framebuffers) |
| **Display Panel** | 4.3-inch IPS LCD, 800×480 resolution, 16.7M colors, 16-bit RGB565 parallel interface |
| **Touch Controller**| Goodix GT911 capacitive multi-touch controller via I²C |
| **I/O Expander** | CH422G I²C expander (manages LCD reset, touch reset, SD card CS, and backlight PWM) |
| **Power Input** | 5V via USB Type-C connector |
| **Expansion Storage**| MicroSD card slot (supports FAT32 for local thumbnail caching) |

---

## ⚡ 2. Driver & Display Engineering Specifications

The 800×480 RGB parallel display interface requires precise timing and memory management to prevent scanline tearing and visual jitter:

### RGB Panel Timing Parameters:
- **Pixel Clock Frequency:** Stable at **12.0 MHz** (`pclk_active_neg = 1`). Throttled from 16 MHz to eliminate PSRAM bus contention during Wi-Fi streaming.
- **Horizontal Timings:**
  - Active width: `800`
  - Horizontal Front Porch (`hfp`): `8`
  - Horizontal Back Porch (`hbp`): `8`
  - Horizontal Sync Pulse (`hsync`): `4`
- **Vertical Timings:**
  - Active height: `480`
  - Vertical Front Porch (`vfp`): `16`
  - Vertical Back Porch (`vbp`): `16`
  - Vertical Sync Pulse (`vsync`): `4`

### Memory & Framebuffer Strategy:
- **Single PSRAM Framebuffer with SRAM Bounce Buffer:**  
  Because the ESP32-S3 memory bus experiences bandwidth contention during Wi-Fi packet processing, the display driver utilizes an internal SRAM bounce buffer (`cfg.dma_burst_size = 64`, `bounce_buffer_size_px = LCD_H_RES * 20`) to feed the LCD DMA controller without starvation.
- **LVGL Draw Buffer:**  
  LVGL uses a line-buffer in internal SRAM (typically 40–80 lines) to render widgets before blitting directly to the display buffer, keeping rendering speeds at a solid 30–35 FPS.

---

## 🖨️ 3. 3D Printable Bedside Enclosure

The repository includes open-source 3D printable desktop enclosure models in the `3d-models/` directory:

```
storydeck-touch/
  └── 3d-models/
        ├── Yoto-face.stl     # Front bezel faceplate (secures 4.3" panel)
        └── Yoto-base.stl     # Angled bedside desktop stand and rear enclosure
```

### Print Settings Recommendation:
- **Material:** PETG or PLA+ (PETG recommended for bedside durability).
- **Layer Height:** 0.20 mm standard.
- **Infill:** 20% Gyroid or Grid.
- **Supports:** Required only for USB-C cable cutouts and rear base stand overhangs.
- **Hardware Fasteners:**
  - 4× M2.5 × 6mm socket head cap screws (secures Waveshare PCB to front bezel).
  - 4× M2.5 brass heat-set threaded inserts (melted into mounting bosses).

---

## 💾 4. MicroSD Card Advisory & Storage Performance

> [!IMPORTANT]
> **A dedicated MicroSD card is strongly advisable for all StoryDeck Touch installations.** While the ESP32-S3 firmware can boot without one using LittleFS and NVS fallbacks, adding a MicroSD card transforms device performance and stability:

### Recommended Card Specifications:
- **Capacity:** 8 GB, 16 GB, or 32 GB.
- **Speed Class:** Class 10 / UHS-I (e.g. SanDisk Ultra, Kingston Canvas Select).
- **Filesystem Format:** **FAT32** (Single partition, MBR partition table, 32 KB cluster size recommended). Cards formatted as exFAT or NTFS must be reformatted to FAT32 before insertion.

### Why MicroSD Storage is Highly Advisable:
1. **Persistent High-Resolution Cover Cache:**  
   StoryDeck Touch stores decoded RGB565 bitmaps directly on the SD card (`/sd/covers/<card_id>_160.565` for 160×254 thumbnails and `_210.565` for 210×333 detail covers). Without an SD card, book covers must be downloaded and decoded on every boot and viewport scroll, placing load on your home Wi-Fi and causing visual loading delays.
2. **Flash Wear & NVS Exhaustion Protection:**  
   In Standalone Mode, listener curation settings, pinned sticky card IDs, and physical ownership tags are stored in `/sd/config/curation.json`. Without an SD card, configuration falls back to the ESP32 internal SPI Flash (NVS), which has restricted storage limits.
3. **Rock-Solid 60 FPS Viewport Scrolling:**  
   Cached MicroSD covers are blitted directly into the 32-slot LRU PSRAM pool (`THUMB_POOL_SIZE 32`) in under 12 ms per tile, completely eliminating network latency stalls during rapid scrolling.
