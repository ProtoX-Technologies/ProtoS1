# ⚡ Proto S1 — Hardware Multi-Tool & Cyberdeck

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=0071E3&center=true&vCenter=true&width=720&lines=%E2%9A%A1+PROTO+S1+MULTI-TOOL+(v2.5);%F0%9F%94%97+Official+Portal%3A+https%3A%2F%2Fs1.protox.in%2F;%F0%9F%94%8C+24-Pin+Hardware+Expansion+Header+%26+Pinout;%F0%9F%93%A1+WiFi+%7C+BLE+HID+%7C+ESP-NOW+%7C+MQTT+%7C+Sensor+Lab;%F0%9F%8E%AE+4+UI+Themes+%7C+11+GPIO+Lab+Tools+%7C+MicroSD+Flasher" alt="Proto S1 Banner" />
</p>

<p align="center">
  <a href="https://s1.protox.in/"><img src="https://img.shields.io/badge/Official%20Portal-s1.protox.in-0071e3?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Official Portal" /></a>
  <a href="https://github.com/ProtoX-CREATION/ProtoS1"><img src="https://img.shields.io/badge/GitHub-ProtoX--CREATION%2FProtoS1-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="#-hardware-specifications"><img src="https://img.shields.io/badge/Hardware-ESP32%20Platform-red?style=for-the-badge&logo=espressif&logoColor=white" alt="Hardware" /></a>
  <a href="#-24-pin-expansion-header--wiring-guide"><img src="https://img.shields.io/badge/Expansion-24--Pin%20GPIO%20Bay-f59e0b?style=for-the-badge" alt="24-Pin Header" /></a>
  <a href="#-all-built-in-features"><img src="https://img.shields.io/badge/OS-Protoware%20v2.5-10b981?style=for-the-badge" alt="Protoware v2.5" /></a>
  <a href="https://wa.me/917338006528?text=Enquiry%20for%20the%20Proto%20S1%20hardware"><img src="https://img.shields.io/badge/Support-WhatsApp%20(+91%207338006528)-25d366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Support" /></a>
</p>

---

## 🌐 Official Links & Support

| Resource | Details |
| :--- | :--- |
| **Official Device Website** | [https://s1.protox.in/](https://s1.protox.in/) |
| **Product Repository** | [https://github.com/ProtoX-CREATION/ProtoS1](https://github.com/ProtoX-CREATION/ProtoS1) |
| **WhatsApp Sales & Activation** | [+91 7338006528](https://wa.me/917338006528?text=Enquiry%20for%20the%20Proto%20S1%20hardware) |
| **Brand / Company** | **ProtoX** |

---

## 🌟 Product Overview

**Proto S1** is a compact, portable **ESP32-based hardware multi-tool and cyberdeck** engineered by **ProtoX**. Built on a custom black PCB with integrated front-and-rear hardware, Proto S1 combines a crisp **128×64 OLED display**, a **5-way tactile navigation pad**, a **MicroSD card slot**, wireless connectivity (**Wi-Fi & Bluetooth Low Energy**), and an exposed **24-pin external GPIO expansion bay**.

Whether you use the built-in **Protoware v2.5** operating system out of the box or connect external sensors, servos, and modules for your own **customized hardware projects**, this guide documents every physical pin connection, specification, and feature available on the device.

---

## 📋 Hardware Specifications

| Category | Specification | Details |
| :--- | :--- | :--- |
| **Processing Platform** | **ESP32 Architecture** | Dual-core embedded microcontroller (`ESP32-D0WD` class) |
| **Display** | **128×64 Monochrome OLED** | I2C interface (`0x3C` primary / `0x3D` alt), supports `1.3"` (`SH1106`) & `0.96"` (`SSD1306`) |
| **Navigation Controls** | **5-Way Tactile Button Pad** | UP, DOWN, LEFT, RIGHT, CENTER physical push buttons |
| **Wireless Connectivity** | **2.4 GHz Wi-Fi & BLE** | Wi-Fi Station/AP, ESP-NOW, MQTT, and Bluetooth Low Energy HID |
| **Storage** | **MicroSD Card Slot** | High-speed SPI interface (FAT32) for scripts, logs & `.bin` firmware |
| **Hardware Expansion** | **24-Pin GPIO Header** | Dual-row external header (`3.3V`, `+5V`, `GND`, I2C, SPI, PWM, ADC) |
| **Power & Interface** | **USB + Battery Support** | USB interface for power, serial data, and firmware updates |
| **Physical Construction** | **Custom Black PCB** | Compact, portable integrated front-and-rear hardware design |
| **Software** | **Protoware OS v2.5** | Menu-driven multi-tool OS with 4 UI themes & Dual-OTA recovery |

---

## 🎮 Tactile Navigation Controls

Proto S1 is operated one-handedly via its **5-way tactile push-button pad**:

```text
                      ┌───────────────┐
                      │   ▲ UP (26)   │
                      │  Up / +Value  │
     ┌────────────────┼───────────────┼────────────────┐
     │   ◄ LEFT (25)  │  ● CENTER(32) │   ► RIGHT(27)  │
     │  Back / -Value │ Action / Exit │ Select / +Value│
     └────────────────┼───────────────┼────────────────┘
                      │  ▼ DOWN (33)  │
                      │ Down / -Value │
                      └───────────────┘
```

| Button | GPIO Pin | Electrical Logic | Main Navigation | Inside Tools & Utilities |
| :--- | :---: | :---: | :--- | :--- |
| **UP** | `GPIO 26` | Active `LOW` (Internal Pull-Up) | Move selection up | Move mouse up / Increase value / Adjust brightness |
| **DOWN** | `GPIO 33` | Active `LOW` (Internal Pull-Up) | Move selection down | Move mouse down / Decrease value / Adjust brightness |
| **LEFT** | `GPIO 25` | Active `LOW` (Internal Pull-Up) | **Back** / Previous menu | Move cursor left / Decrease frequency or angle |
| **RIGHT** | `GPIO 27` | Active `LOW` (Internal Pull-Up) | **Select / OK** | Enter tool / Move cursor right / Increase frequency or angle |
| **CENTER** | `GPIO 32` | Active `LOW` (Internal Pull-Up) | **Confirm / Exit** | Mouse click / Toggle state / Long-press to exit BLE Mouse/Keyboard |

---

## 🔌 Core Onboard Hardware Connections

If you are developing **custom firmware** or integrating **external electronics** with Proto S1, use the exact hardware pin assignments below so all onboard peripherals work properly:

### 1. Onboard Peripherals Bus Map

| Hardware Peripheral | Signal | ESP32 GPIO | Notes for Custom Projects |
| :--- | :--- | :---: | :--- |
| **OLED Display (I2C)** | `SDA` | `GPIO 21` | Default I2C address `0x3C` (fallback `0x3D`) |
| | `SCL` | `GPIO 22` | Shared I2C bus — external I2C sensors can share `21` & `22` |
| **MicroSD Card (SPI)** | `SCK` | `GPIO 18` | Hardware VSPI Clock |
| | `MISO` | `GPIO 19` | Hardware VSPI MISO |
| | `MOSI` | `GPIO 23` | Hardware VSPI MOSI |
| | `CS` | `GPIO 13` | SD Card Chip Select (`Active LOW`) |
| **5-Way Tactile Pad** | `UP` | `GPIO 26` | Configure as `INPUT_PULLUP` (`LOW` when pressed) |
| | `DOWN` | `GPIO 33` | Configure as `INPUT_PULLUP` (`LOW` when pressed) |
| | `LEFT` | `GPIO 25` | Configure as `INPUT_PULLUP` (`LOW` when pressed) |
| | `RIGHT` | `GPIO 27` | Configure as `INPUT_PULLUP` (`LOW` when pressed) |
| | `CENTER` | `GPIO 32` | Configure as `INPUT_PULLUP` (`LOW` when pressed) |

### 2. Full ESP32 Signal Layout

```text
                               ┌───────────────────┐
                        3V3 ───┤ 1              30 ├─── GND
                        EN  ───┤ 2              29 ├─── GPIO 23 (SD MOSI)
            (ADC1)  GPIO 36 ───┤ 3   ┌──────┐   28 ├─── GPIO 22 (OLED SCL)
            (ADC1)  GPIO 39 ───┤ 4   │ ESP  │   27 ├─── GPIO 1  (UART TX0)
            (ADC1)  GPIO 34 ───┤ 5   │ WROOM│   26 ├─── GPIO 3  (UART RX0)
            (ADC1)  GPIO 35 ───┤ 6   │  32  │   25 ├─── GPIO 21 (OLED SDA)
   (BTN CENTER)     GPIO 32 ───┤ 7   └──────┘   24 ├─── GPIO 19 (SD MISO)
   (BTN DOWN)       GPIO 33 ───┤ 8              23 ├─── GPIO 18 (SD SCK)
   (BTN LEFT)       GPIO 25 ───┤ 9              22 ├─── GPIO 5  (Available)
   (BTN UP)         GPIO 26 ───┤ 10             21 ├─── GPIO 17 (Available)
   (BTN RIGHT)      GPIO 27 ───┤ 11             20 ├─── GPIO 16 (Available)
   (Available I/O)  GPIO 14 ───┤ 12             19 ├─── GPIO 4  (Available)
   (Available I/O)  GPIO 12 ───┤ 13             18 ├─── GPIO 0  (Boot)
   (SD Card CS)     GPIO 13 ───┤ 14             17 ├─── GPIO 2  (Default LED / Free I/O)
                        GND ───┤ 15             16 ├─── GPIO 15 (Available)
                               └───────────────────┘
```

---

## 🔬 24-Pin Expansion Header & Wiring Guide

Proto S1 brings out a **24-pin dual-row expansion header** (12 Top pins + 12 Bottom pins) matching the interactive pin diagram shown on the device screen:

```text
Top Row (12 Pins):
  [ 3.3 ] [ SCL ] [ SDA ] [  2  ] [ 18  ] [ 19  ] [ 23  ] [ 14  ] [ 12  ] [ 13  ] [ 3.3 ] [ GND ]

Bottom Row (12 Pins):
  [ +5  ] [ GND ] [ 32  ] [ 27  ] [ 26  ] [ 25  ] [ 39  ] [ 36  ] [ 35  ] [ 34  ] [ 3.3 ] [ GND ]
```

### Top Row Pin Reference

| Slot | Label | GPIO / Rail | Type | Best Used For |
| :---: | :---: | :---: | :---: | :--- |
| **1** | `3.3` | `3.3V` | Power Out | Powering 3.3V sensors and I2C modules |
| **2** | `SCL` | `GPIO 22` | System I2C | External I2C sensors (MPU6050, BME280, DS3231, LCD) |
| **3** | `SDA` | `GPIO 21` | System I2C | External I2C sensors (shared with onboard OLED) |
| **4** | `2` | `GPIO 2` | **Free Digital I/O** | Primary pin for LEDs, Relays, DHT11, IR, Touch, Servos |
| **5** | `18` | `GPIO 18` | SPI / Digital I/O | External SPI devices (`SCK`) or Digital I/O when SD is idle |
| **6** | `19` | `GPIO 19` | SPI / Digital I/O | External SPI devices (`MISO`) or Digital I/O when SD is idle |
| **7** | `23` | `GPIO 23` | SPI / Digital I/O | External SPI devices (`MOSI`) or Digital I/O when SD is idle |
| **8** | `14` | `GPIO 14` | **Free Digital I/O** | PWM signals, Ultrasonic `ECHO`, Motor driver, Servos |
| **9** | `12` | `GPIO 12` | **Free Digital I/O** | Waveforms, NeoPixel (`WS2812B`), PWM output |
| **10** | `13` | `GPIO 13` | System SPI (`SD_CS`) | Reserved for MicroSD Chip Select |
| **11** | `3.3` | `3.3V` | Power Out | Secondary 3.3V supply rail |
| **12** | `GND` | `GND` | Ground | Common negative reference |

### Bottom Row Pin Reference

| Slot | Label | GPIO / Rail | Type | Best Used For |
| :---: | :---: | :---: | :---: | :--- |
| **1** | `+5` | `5V (VIN)` | Power Out | Powering 5V sensors (HC-SR04, Relays, small Servos via USB) |
| **2** | `GND` | `GND` | Ground | Common negative reference |
| **3** | `32` | `GPIO 32` | System Button | Navigation `CENTER` button (avoid loading externally) |
| **4** | `27` | `GPIO 27` | System Button | Navigation `RIGHT` button (avoid loading externally) |
| **5** | `26` | `GPIO 26` | System Button | Navigation `UP` button (avoid loading externally) |
| **6** | `25` | `GPIO 25` | System Button | Navigation `LEFT` button (avoid loading externally) |
| **7** | `39` | `GPIO 39` | **Input Only (ADC1)** | Analog sensors, PIR trigger, Voltage sensing *(no internal pull-up)* |
| **8** | `36` | `GPIO 36` | **Input Only (ADC1)** | Analog sensors, PIR trigger, Digital sensor read *(no internal pull-up)* |
| **9** | `35` | `GPIO 35` | **Input Only (ADC1)** | Analog sensors, PIR trigger, Digital sensor read *(no internal pull-up)* |
| **10** | `34` | `GPIO 34` | **Input Only (ADC1)** | Analog sensors, PIR trigger, Digital sensor read *(no internal pull-up)* |
| **11** | `3.3` | `3.3V` | Power Out | Auxiliary 3.3V supply rail |
| **12** | `GND` | `GND` | Ground | Common negative reference |

### ⚠️ Hardware Safety & Custom Project Wiring Tips
1. **3.3V Logic Only**: All ESP32 GPIO pins operate at **3.3V logic**. Never feed **5V signals** directly into any GPIO pin (use a voltage divider or logic level shifter for 5V sensor outputs such as HC-SR04 `ECHO` if powered from `+5V`).
2. **Primary User GPIOs**: Start with **`GPIO 2`**, **`GPIO 14`**, **`GPIO 12`** for output/bidirectional modules, and **`GPIO 34, 35, 36, 39`** for analog/digital inputs.
3. **Input-Only Pins (`34–39`)**: Pins `34, 35, 36, 39` cannot output signals (`OUTPUT`) and do not have internal pull-up/pull-down resistors—use an external `10kΩ` pull-up resistor if connecting a bare switch.
4. **Boot Strapping Note (`GPIO 12` & `GPIO 2`)**: Avoid pulling `GPIO 12` `HIGH` during power-on/reset, as it sets ESP32 flash voltage on boot.
5. **High-Current Loads**: Do not power large DC motors or high-current relays directly from the `3.3V` pin—use an external driver/transistor stage and tie `GND` together.

---

## 💡 Quick External Wiring Examples

| External Module | VCC | GND | Signal / Data Connection | Notes |
| :--- | :---: | :---: | :--- | :--- |
| **MPU6050 IMU / BME280 / RTC** | `3.3` | `GND` | `SDA` → `SDA (21)`, `SCL` → `SCL (22)` | Shares I2C bus with OLED (`0x68`/`0x76`) |
| **HC-SR04 Ultrasonic** | `+5` | `GND` | `TRIG` → `GPIO 2`, `ECHO` → `GPIO 14` | Selectable directly in on-screen Pin Picker |
| **DHT11 Temp & Humidity** | `3.3` | `GND` | `DATA` → `GPIO 2` (or `14`/`12`) | Reads °C & % RH live |
| **PIR Motion / IR Obstacle / TTP223** | `3.3` | `GND` | `OUT` → `GPIO 2`, `14`, or `34–39` | Polarity (`Active LOW`/`HIGH`) configurable on-screen |
| **SG90 Servo / LED / Relay / NeoPixel** | `+5` / `3.3` | `GND` | `SIG` / `IN` → `GPIO 2`, `12`, or `14` | Controlled via GPIO Laboratory tools |

---

## 🛠️ All Built-In Features (`Protoware OS v2.5`)

### 1. 📡 WiFi Suite
* **WiFi Scan**: Scans nearby 2.4 GHz networks (up to 25 APs) displaying SSID (including hidden SSIDs), signal strength (RSSI in dBm), channel, BSSID, and security protocol (`OPEN`, `WEP`, `WPA`, `WPA2`, `WPA3`, `WPA2-ENT`).
* **OTA Web Portal**: Creates a local Wi-Fi hotspot (`Proto-S1-OTA`, IP `192.168.4.1`) with captive portal redirect—connect from any phone or laptop browser to monitor MicroSD free space, upload files wirelessly, or delete files on the SD card.
* **Connect WiFi**: Pick a scanned network and enter its password using the built-in **on-screen keyboard** (lowercase, uppercase, numbers, and symbols). Valid networks are remembered automatically.
* **Saved Logs**: View up to 12 saved Wi-Fi credentials for 1-click reconnection or deletion.

### 2. 🔵 Bluetooth Low Energy (`BLE`)
* **BLE Scanner**: Discovers nearby Bluetooth Low Energy devices (up to 30 devices), showing device name, MAC address, address type, and RSSI.
* **BLE Mouse**: Uses the 5-way navigation pad as a wireless Bluetooth mouse with smooth progressive cursor acceleration and left-click support. Pair directly with Windows, macOS, Android, or iOS.
* **BLE Keyboard**: Full on-screen virtual wireless keyboard (alphanumeric + `ESC`, `TAB`, `ENTER`, `DEL`, `SPACE`, `HOME`, `END`, `PGUP`, `PGDN`, `WIN` keys).
* **HID Scripts (DuckyScript Runner)**: Place `.txt` automation scripts inside `/scripts`, `/badkb`, `/hid`, or `/` on your MicroSD card and execute them over Bluetooth HID with a live progress bar. Supported script commands:
  * `STRING <text>`, `DELAY <ms>`, `REM <comment>`
  * `ENTER`, `TAB`, `SPACE`, `BACKSPACE`, `ESCAPE` / `ESC`
  * `GUI <key>` / `WINDOWS <key>`
  * `UP` / `UPARROW`, `DOWN` / `DOWNARROW`, `LEFT` / `LEFTARROW`, `RIGHT` / `RIGHTARROW`

### 3. 💬 Communicate
* **ESP Chat (Peer-to-Peer)**: Zero-router wireless messaging directly between nearby Proto S1 devices using ESP-NOW. Automatically discovers nearby peers, pairs with a popup alert, and lets you chat using the on-screen keyboard.
* **MQTT Chat (Cloud/LAN Room)**: Multi-device chat over Wi-Fi via MQTT rooms (`protos1/chat/<room>`). Connects using your saved Wi-Fi credentials and allows custom room names.
* **RF Chat (Sub-GHz)**: Expansion menu interface prepared for external `433 MHz` / `CC1101` Sub-GHz transceiver hardware.

### 4. 🔬 Sensor Diagnostic Lab
Includes an interactive **on-screen 24-pin selector** so you can plug a sensor into any safe pin without changing code:
* **MPU6050 (6-Axis IMU)**: Real-time **Roll, Pitch, and Yaw** readout with animated horizon display and calibration zeroing (`SDA 21` / `SCL 22`).
* **IR Sensor**: Digital infrared obstacle detection counter with switchable `Active-LOW` / `Active-HIGH` polarity.
* **Ultrasonic (HC-SR04)**: Dual-pin (`TRIG` + `ECHO`) distance measurement in `cm`, `in`, and `m`, plus a `0–400 cm` visual bar graph.
* **PIR Motion Sensor**: Live motion trigger status, event counter, and elapsed hold timer.
* **Touch Sensor (TTP223)**: Capacitive touch trigger counter with configurable `Active-HIGH` / `Active-LOW` logic.
* **DHT11**: Real-time temperature ($^\circ\text{C}$) and relative humidity ($\%$) monitor.

### 5. ⚡ GPIO Laboratory (`11` Hardware Tools)
Use the interactive **24-pin visual selector** to drive signals on any safe GPIO pin:
* **Servo**: `0°` to `180°` sweep in `2°` increments with live microsecond pulse-width display (`500 µs – 2500 µs`).
* **Sine Wave**: Adjustable frequency generator (`100 Hz – 10,000 Hz`) with live animated OLED waveform preview.
* **Square Wave**: Adjustable frequency (`50 Hz – 40,000 Hz`) and duty cycle (`%`) PWM generator.
* **Triangle Wave**: Adjustable linear ramp generator (`50 Hz – 5,000 Hz`) with live waveform display.
* **Blink LED**: Selectable blink frequencies (`1 Hz`, `2 Hz`, `5 Hz`, `10 Hz`, or `Manual` toggle).
* **Flash LED**: High-speed `Strobe` (adjustable Hz), steady `Torch (ON)`, and `Pulse` modes.
* **Motor Driver**: PWM speed control (`0% – 100%`) with `Forward` / `Reverse` toggle.
* **Relay**: Instant `ON` / `OFF` relay switching screen.
* **NeoPixel**: Addressable RGB LED control with `Red`, `Green`, `Blue`, `White`, `Rainbow`, and `Off` presets.
* **Push Button**: External switch tester with press counter and live `16`-sample scrolling logic trace.
* **I2C Scanner**: Scans the I2C bus (`GPIO 21 / 22`) and identifies common connected chipsets (`OLED`, `MPU6050`, `DS3231`, `BME280/BMP280`, `PCF8574`, `INA219`, `PCA9685`, `ADS1115`, `EEPROM`, `MAX30102`).

### 6. 🕹️ Retro Arcade Games
Built-in games with persistent saved high scores:
* **Snake** — Classic directional arcade snake
* **Bird** — Flappy Bird-style obstacle dodger
* **Bricks** — Breakout paddle & brick breaker
* **Pong** — Single-player vs AI paddle tennis

### 7. ⚙️ System Settings & UI Customization
* **4 Main Menu Themes**: `Pages`, `List` (animated icons), `Wii` (channel grid), and `DSi` (carousel cards)
* **2 Submenu Styles**: `Roll` and `List`
* **Color Scheme**: `Normal` or `Inverted` high-contrast mode
* **Standby Auto-Sleep**: `Off`, `15s`, `30s`, `1m`, `2m`, or `5m`
* **Brightness**: Live OLED contrast control (`10% – 100%`)
* **System Info**: Displays Flash size/speed, Free RAM, Free App space, and MicroSD storage capacity
* **Restart / Reset / About**: Quick reboot, factory UI reset, and custom animated Proto S1 brand screen

### 8. 🔄 Firmware Management & Web Flasher
* **SD Card `.bin` Flasher**: Place compiled `.bin` firmware files in `/firmware`, `/bin`, or `/` on your MicroSD card to flash directly on the device—no computer required.
* **Wi-Fi Cloud OTA Update**: Updates firmware directly over HTTPS using saved Wi-Fi credentials.
* **Dual-OTA Safety**: Uses twin firmware partitions with automatic rollback protection so interrupted updates never brick the hardware.
* **Browser Web Flasher**: Connect Proto S1 via USB using Chrome, Edge, Brave, or Opera to check device license status and flash updates in 1 click. *(Unauthorized devices can copy their MAC address directly from the Web Flasher and request activation via WhatsApp.)*

---

## 📞 Orders, Activation & Technical Support

* **Official Website**: [https://s1.protox.in/](https://s1.protox.in/)
* **GitHub Organization**: [https://github.com/ProtoX-CREATION/ProtoS1](https://github.com/ProtoX-CREATION/ProtoS1)
* **WhatsApp Support & Hardware Enquiries**: [+91 7338006528](https://wa.me/917338006528?text=Enquiry%20for%20the%20Proto%20S1%20hardware)
* **Company**: **ProtoX**

---

<p align="center">
  <sub>Proto S1 Hardware Multi-Tool • Protoware OS v2.5 • ProtoX. All rights reserved.</sub>
</p>
