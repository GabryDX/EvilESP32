# EvilESP32 – Multi-Brand BLE Advertisement Broadcaster (Multi-Protocol Popup Trigger)

> **Security Research & Bluetooth Protocol Learning Tool** – Demonstrates BLE advertising packet construction and parsing, and tests device responses to various advertising protocols.

[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP32-orange)](https://platformio.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![Arduino](https://img.shields.io/badge/Arduino-2.0.17-blue)](https://www.arduino.cc/)

---

## 📖 Project Overview

`EvilESP32` is an ESP32-based BLE advertisement simulator capable of generating proprietary advertising packets for major vendors including **Apple Continuity**, **Google Fast Pair**, **Samsung Easy Setup**, **Microsoft Swift Pair**, and **Lovespouse**. When target devices such as smartphones or PCs scan these advertisements, they trigger system-level popups (e.g., AirPods connection prompts, Fast Pair pairing notifications, Windows Swift Pair, etc.).

This project is **intended solely for security research, Bluetooth protocol education, and authorized penetration testing**. By analyzing commercial BLE advertising protocols, developers can gain a deeper understanding of vendor popup trigger mechanisms and support device compatibility testing and enterprise security drills.

---

## 🚀 Key Features

- **Full Protocol Support**  
  Built-in support for 15 device categories, covering mainstream popups across Apple, Android, and Windows ecosystems.

- **Large Device Library**  
  Pre-loaded with 500+ real device models (including color variants), infinitely extensible.

- **Smart Broadcast Scheduling**  
  Interleaved round-robin across four device categories (Apple → Android → PC → Other), alternating multi-brand popups.

- **Dynamic MAC Addresses**  
  Randomly generates a BLE-compliant static random MAC per packet (64 valid prefixes) to avoid blocklist detection.

- **Realistic Device Name Spoofing**  
  Built-in pool of 100+ common earphone/wearable names, rotating GATT device names per packet to counter iOS anti-spoofing mechanisms.

- **Tiered Power Control**  
  Dynamically adjusts TX power per protocol (lower power for Apple, higher power for Fast Pair), balancing range and stealth.

- **LED Status Indicators**  
  Two LEDs (left and right) indicate the currently broadcast device category (Apple / Android / Other) for easy on-site debugging.

- **Lightweight & Efficient**  
  Uses a fast Xorshift32 PRNG, precomputes and caches all packets, and schedules in O(1) lookup time to meet embedded real-time requirements.

---

## 📦 Supported Advertising Protocols

| Protocol Category         | Triggered Devices                             | Popup Effect                                 |
|---------------------------|-----------------------------------------------|----------------------------------------------|
| **Apple Audio**           | AirPods, full Beats lineup                    | "Connect this AirPods" popup                 |
| **Apple Setup**           | AppleTV, HomePod, iPhone setup                | "Set Up New AppleTV" / "Transfer Number"     |
| **Apple Action Modal**    | Various Continuity actions                    | NFC scan-style popup (AutoFill, etc.)        |
| **Apple iOS17 Crash**     | Specific actionId combinations                | May cause brief freezes on iOS 17 devices    |
| **Apple Airtag**          | Airtag / Hermes Airtag                        | "Find My" popup                              |
| **Apple Not Your Device** | 80+ color/model variants                      | "Not Your Device" tracking alert             |
| **Google Fast Pair**      | 467 mainstream headphones/speakers (Bose/Sony/JBL) | Android Fast Pair popup                 |
| **Fast Pair Debug**       | Virtual test devices (Flipper Zero, etc.)     | Debug popup                                  |
| **Fast Pair Phone Setup** | Phone-to-phone data transfer                 | "Set Up New Phone" popup                     |
| **Samsung Easy Setup**    | Galaxy Buds / Watch series                    | Samsung phone quick pairing popup            |
| **Lovespouse**            | Bluetooth speakers (Play/Stop commands)       | Speaker control popup                        |
| **Microsoft Swift Pair**  | Surface / Xbox / mainstream headphones        | Windows 10/11 Swift Pair notification        |

> For the detailed device list, please refer to the array definitions in [`devices.cpp`](devices.cpp).

---

## 🧪 Use Cases

- **Security Testing**: Test employee device awareness against spoofed popups in authorized environments.
- **Protocol Analysis**: Learn BLE advertising packet construction and reverse-engineer vendor-proprietary protocols.
- **Compatibility Verification**: Verify whether mobile devices correctly parse specific vendor advertising formats.
- **Educational Demos**: Demonstrate how the BLE advertising layer works in wireless communication courses.

---

## 🛠️ Hardware Requirements

- **Dev Board**: Any ESP32 series (ESP32-C3 / ESP32-S3 recommended)
- **LEDs**: Two GPIO pins (default GPIO12 and GPIO13 in code), can be disabled
- **USB Power**: 5V/500mA or higher

---

## ⚙️ Build & Flash

### 1. Install PlatformIO

This project uses [PlatformIO](https://platformio.org/) for dependency management and compilation. Please install the PlatformIO extension in VSCode first.

### 2. Clone the Repository

```bash
git clone https://github.com/yourusername/EvilESP32.git
cd EvilESP32
```

### 3. Configure the Platform

Select the target board in [`platformio.ini`](platformio.ini) (default `airm2m_core_esp32c3`):

```ini
[platformio]
default_envs = airm2m_core_esp32c3   # Change to your board
```

### 4. Build & Upload

```bash
pio run -t upload
```

The first upload may automatically install dependencies; ensure an active internet connection.

### 5. Serial Monitor (Optional)

```bash
pio device monitor -b 115200
```

> **Note**: If using a USB-CDC virtual serial port, add `-D ARDUINO_USB_CDC_ON_BOOT=1` to `build_flags` (already included by default).

---

## 🔧 Configuration Options

All core parameters are centralized at the top of [`main.cpp`](main.cpp) and can be adjusted as needed:

```cpp
#define ENABLE_LOG 1                     // Serial logging switch
#define BROADCAST_DELAY_MIN_MS 100       // Minimum delay between devices (ms)
#define BROADCAST_DELAY_MAX_MS 200       // Maximum delay between devices (ms)
#define ROUND_DELAY_MS 3000              // Rest time after each broadcast round
#define MAX_DEVICES 1000                 // Maximum device list capacity
#define LED_ENABLE 0                     // LED feature switch
```

- **Delay Tuning**: Increasing `BROADCAST_DELAY_MIN/MAX_MS` reduces broadcast frequency and lowers power consumption.
- **Device Count**: To load more than 1000 devices, modify `MAX_DEVICES` and ensure sufficient Flash memory.
- **LED Indicators**: Set to `0` to disable LEDs to save GPIOs or reduce power consumption.

---

## 🧠 How It Works

1. **Initialization**: PRNG seed, BLE controller, and GATT service (for Fast Pair).
2. **Device Loading**: Uniformly converts all built-in devices into `DeviceDesc` structs and precomputes advertising packets.
3. **Round-Robin Scheduling**: Polls categories in "Apple → Android → PC → Other" order, incrementing the index within each category.
4. **Broadcast Execution**:
   - Generate random MAC and device name
   - Populate advertising data (Service Data / Manufacturer Data)
   - Set PDU type (connectable / non-connectable)
   - Execute protocol-specific transmission strategy (single / multiple bursts)
   - Insert random inter-device delay
5. **Round Reset**: After all devices are transmitted, LEDs blink to indicate completion, then rest for `ROUND_DELAY_MS` before the next round.

---

## ⚠️ Legal & Ethical Disclaimer

> **This tool is strictly for legal and authorized use only**. Please read and understand the following terms before use:

1. **Educational Purpose**: This project is intended to help security researchers and developers understand BLE advertising protocols and must not be used for any illegal activities.
2. **Authorized Testing**: Triggering popups on others' devices requires prior explicit permission; otherwise, it may be considered disrupting normal use or invading privacy.
3. **Use at Your Own Risk**: The author assumes no responsibility for any direct or indirect damages resulting from the use of this project. Users must assess legal risks themselves and comply with local laws and regulations.
4. **No Malicious Use**: Prohibited from use in fraud, phishing, harassment, or similar activities. Any consequences arising from violations are solely the user's responsibility.

**Using this project constitutes agreement to the above terms.**

---

## 📄 License

This project is licensed under the [MIT License](LICENSE), permitting free modification and distribution provided the copyright notice and disclaimer are retained.

---

## 🙏 Acknowledgments

- Apple Continuity protocol analysis references open-source projects such as [AppleJuice](https://github.com/ECTO-1A/AppleJuice)
- Google Fast Pair data sourced from the official device database
- Portions of the device name pool were collected from community contributions

---

**⚠️ Reminder**: Please use responsibly and in compliance with applicable laws to help maintain a secure wireless environment.
