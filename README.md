# Rogue Device / MAC Presence Scanner

[![Platform](https://img.shields.io/badge/platform-ESP32-blue.svg)](https://www.espressif.com/en/products/socs/esp32)
[![Language](https://img.shields.io/badge/language-C%2B%2B%20(Arduino)-orange.svg)](https://www.arduino.cc/)
[![Level](https://img.shields.io/badge/level-Intermediate-green.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)
[![Made by SaieshwarTech](https://img.shields.io/badge/made%20by-SaieshwarTech-black.svg)](https://github.com/SaieshwarTech)

> Scans BLE/Wi-Fi MACs, flags unknown devices entering a room.

An **ESP32 IoT security** project focused on asset tracking, unauthorized-device detection.
Part of a 131-project IoT & hardware-security collection by **SaieshwarTech**.

---

## 🧠 Concept
Scans BLE/Wi-Fi MACs, flags unknown devices entering a room.

## 🔐 Security Angle
Asset tracking, unauthorized-device detection.

## 🛠️ Hardware
`ESP32`

## 🧭 Architecture & Data Flow

```mermaid
flowchart LR
    A["BLE/Wi-Fi scan<br/>(Input)"] --> B["ESP32<br/>(Controller)"]
    B --> C["Dashboard alert<br/>(Output)"]
    B --> D["Wi-Fi / TLS / MQTT"]
    D --> E["Backend (Node/Express)"]
    E --> F[("MongoDB")]
    F --> G["Dashboard"]
```

## 📂 Project Structure
```
06-Rogue-Device-Scanner/
├── main.ino       # ESP32 starter firmware
├── diagram.txt    # ASCII block / wiring diagram
└── README.md      # this file
```

## 🚀 Getting Started
1. Open `main.ino` in the **Arduino IDE** or **PlatformIO**.
2. Select board **ESP32 Dev Module** and the correct serial port.
3. Wire the hardware per `diagram.txt` (⚠️ ESP32 GPIO is **3.3 V** logic — share a common GND).
4. Upload and open the Serial Monitor at **115200 baud**.

## ⚠️ Security Notes
- Never hardcode Wi-Fi / API secrets — load them securely at runtime.
- Hash any UIDs/PINs; use **TLS** or **signed payloads** for telemetry.
- Attack-style tooling (scanning, jamming/deauth detection, honeypots) — **authorized networks only**.

## 🏷️ Topics
`esp32` `iot` `iot-security` `embedded` `arduino` `cybersecurity` `hardware-security` `firmware` `rogue` `device` `scanner`

---

### 👤 Author
**Saieshwar** · [SaieshwarTech](https://github.com/SaieshwarTech)

### 📜 License
Released under the **MIT License** — see [LICENSE](LICENSE). © 2026 Saieshwar.
