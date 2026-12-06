# 📡 Remington32 — Handheld Wi-Fi / BLE Analysis Tool

> A pocket-sized, menu-driven 2.4 GHz analysis tool built from scratch on an **ESP32-S3**. It scans nearby Wi-Fi networks and Bluetooth Low Energy devices, shows them on a color touchscreen, and can ask an AI model to explain what it sees.

**Status:** 🟡 In active development · **Platform:** ESP32-S3 (Arduino framework, C++) · **Scope:** Passive scanning and analysis only, on my own networks and devices

> 🔒 **Overview only.** The firmware is private. This page explains the hardware, architecture and design decisions so you can see how it works and build something similar.

<!-- 📸 Add a photo of the device here: images/remington32.jpg -->

> 🤖 **How this was built:** All of the firmware was written by AI (Claude). I'm not presenting myself as the programmer. My part was coming up with the idea, choosing the parts, wiring and debugging the hardware, deciding what features to build and in what order, and testing every step on the real board.

---

## Features

| Module | Status | Description |
|---|---|---|
| **Wi-Fi Scanner** | ✅ Built | Live list of nearby networks with sorting and a detail view (signal strength, channel, security type) |
| **BLE Scanner** | ✅ Built | Discovers nearby Bluetooth Low Energy devices |
| **AI Analysis** | ✅ Built | From any scan, press a button to send a summary to Google Gemini over Wi-Fi and read the explanation on screen |
| **Touch keyboard** | ✅ Built | On-screen keyboard (capacitive touch) for typing questions to the AI |
| **Settings** | ✅ Built | Stored in on-chip flash (NVS) so they survive reboots |
| Channel Analyzer | 🔜 Next | Signal-strength-per-channel bar graph to pick the least crowded channel |
| SD logging & browser | 🔜 Planned | Save scan logs to microSD |

---

## Hardware

| Part | Why I chose it |
|---|---|
| **ESP32-S3 N16R8** dev board | Dual-core 240 MHz, built-in Wi-Fi + BLE, 16 MB flash and 8 MB PSRAM for screen buffers and logs |
| **Adafruit 2.8" ILI9341 TFT shield** | 320×240 color display, FT6206 capacitive touch and microSD slot on one board |
| **8 tactile push buttons** | D-pad (UP/DOWN/LEFT/RIGHT) plus A/B/MENU/START, like a game controller |

### System diagram

```mermaid
flowchart TB
    subgraph ESP32-S3
      UI[Menu / UI layer] --> F1[Wi-Fi scan module]
      UI --> F2[BLE scan module]
      UI --> F3[AI client]
      IN[Input layer<br/>debounced buttons + touch] --> UI
      NVS[(NVS flash<br/>settings + credentials)] --> F3
    end
    BTN[8 push buttons] -->|GPIO, internal pull-ups| IN
    TCH[FT6206 touch] -->|I²C| IN
    UI -->|SPI| TFT[ILI9341 2.8&quot; display]
    F3 -->|HTTPS over Wi-Fi| AI[Gemini API]
    SD[microSD] -.->|SPI, shared bus - planned| UI
```

### Wiring approach
- **Display on hardware SPI** (MOSI/SCK/MISO). The microSD card shares the same bus with its own chip-select pin.
- **Buttons wired to ground** with the ESP32's internal pull-up resistors, so no external resistors are needed. A pressed button reads `LOW`.
- **Touch controller on I²C**.
- I mapped and verified every pin on the bench before writing features. Because the panel is mounted rotated 180°, the touch axes had to be remapped in software.

---

## Build process: one layer at a time

The firmware was written in small steps. After each one, I compiled it, flashed it to the real board and tested it before moving on:

1. **Bare boot**: initialize the display and print "hello" to prove the wiring and toolchain
2. **Input layer**: debounced buttons and touch, tested with an on-screen readout
3. **Menu engine**: a reusable, scrolling, nested menu where adding a feature is one function plus one line in the menu tree
4. **Feature modules**: each tool is its own file and plugs into the menu

### Design decisions
- **Adafruit_ILI9341 instead of TFT_eSPI.** TFT_eSPI had crash issues on the ESP32-S3 with Arduino core 3.x, so I switched to a library that worked reliably.
- **No secrets in the code.** Wi-Fi and API credentials are entered over serial at runtime and stored in the chip's flash, so nothing sensitive can end up in git.
- **Large partition scheme** (3 MB app / ~10 MB filesystem) leaves room for the app plus on-device storage.

---

## Build something similar

1. Get an ESP32-S3 board with PSRAM, an SPI TFT (ILI9341 is well-documented) and a handful of buttons.
2. In Arduino IDE, select **ESP32S3 Dev Module**, enable **USB CDC On Boot** and **OPI PSRAM**, and set the flash size to match your board.
3. Start with the display "hello world", then the buttons, then a menu. Add features one at a time.
4. Use the built-in `WiFi.scanNetworks()` and the ESP32 BLE library for scanning. Both are passive and part of the board package.

> ⚠️ Only scan and analyze networks and devices you own or have permission to test.

## What I learned
- Reading datasheets and pinouts, and debugging SPI/I²C wiring on real hardware
- Structuring embedded firmware into layers (input → UI → features)
- Handling secrets safely on embedded devices
- RF basics: 2.4 GHz channels, RSSI and BLE advertising

---

