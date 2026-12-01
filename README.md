# ⚡ Proto S1 — Cyberdeck & Hardware Multi-Tool

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=0071E3&center=true&vCenter=true&width=720&lines=%E2%9A%A1+PROTO+S1+MULTI-TOOL+(v2.5);%F0%9F%94%97+Official+Portal%3A+https%3A%2F%2Fs1.protox.in%2F;%F0%9F%93%A1+WiFi+%7C+BLE+HID+%26+DuckyScript+%7C+ESP-NOW+%26+MQTT;%F0%9F%94%AC+Sensor+Lab+%26+24-Pin+Visual+GPIO+Patch-Bay;%F0%9F%8E%AE+4+Switchable+UI+Engines+%2B+Retro+Arcade" alt="Proto S1 Typing Banner" />
</p>

<p align="center">
  <a href="https://s1.protox.in/"><img src="https://img.shields.io/badge/Official%20Device-s1.protox.in-0071e3?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Official Website" /></a>
  <a href="https://github.com/ProtoX-CREATION/ProtoS1"><img src="https://img.shields.io/badge/GitHub-ProtoX--CREATION%2FProtoS1-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" /></a>
  <a href="#-hardware-pinout--display-auto-detection"><img src="https://img.shields.io/badge/Platform-ESP32%20Dual--Core-red?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32" /></a>
  <a href="#8-firmware-hub--dual-ota"><img src="https://img.shields.io/badge/Firmware-v2.5--Proto%20S1-10b981?style=for-the-badge" alt="v2.5" /></a>
  <a href="#-hardware-pinout--display-auto-detection"><img src="https://img.shields.io/badge/Display-1.3%22%20%2F%200.96%22%20Auto%20OLED-f59e0b?style=for-the-badge" alt="OLED" /></a>
  <a href="https://wa.me/917338006528?text=Enquiry%20for%20the%20Proto%20S1%20hardware"><img src="https://img.shields.io/badge/Support-WhatsApp%20(+91%207338006528)-25d366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Support" /></a>
</p>

---

## 🌐 Official Links & Resources

| Resource | URL |
| :--- | :--- |
| **Official Device Portal** | [https://s1.protox.in/](https://s1.protox.in/) |
| **GitHub Repository** | [https://github.com/ProtoX-CREATION/ProtoS1](https://github.com/ProtoX-CREATION/ProtoS1) |
| **GitHub Organization** | [https://github.com/ProtoX-CREATION](https://github.com/ProtoX-CREATION) |
| **Web Serial Flasher** | Browser-based 1-click deployment via [web/index.html](web/index.html) |
| **Hardware & Sales Enquiry** | [WhatsApp (+91 7338006528)](https://wa.me/917338006528?text=Enquiry%20for%20the%20Proto%20S1%20hardware) |
| **Company** | **ProtoX** |

---

## 🌟 What is Proto S1?

**Proto S1** is an all-in-one portable hardware multi-tool, wireless utility, sensor diagnostic bench, and signal generator built on the **ESP32 dual-core** microcontroller architecture running **Protoware OS v2.5** (`v2.5-Proto S1`).

Engineered for embedded developers, hardware tinkerers, students, and field diagnostics, Proto S1 packs an **auto-detecting 128×64 I2C OLED display** (1.3" SH1106 & 0.96" SSD1306), a **5-way tactile navigation pad**, an on-screen **24-pin DIP IC visual patch-bay**, a **FAT32 MicroSD interface** (20 MHz VSPI with 4 MHz fallback), **4 switchable cyberdeck UI themes**, and a **Dual-OTA partition layout** (twin 1.98 MB app slots) with automatic rollback protection.

```text
 ___________________________________________________________________
|  [Proto S1 v2.5]                                    8 Core Suites |
| ┌───────────────────────────────────────────────────────────────┐ |
| │  [>] 1. WiFi        (Scanner, Captive OTA Portal, Saved Logs) │ |
| │      2. Bluetooth   (BLE Scan, Mouse, Keyboard, HID Scripts)  │ |
| │      3. Communicate (ESP-NOW Peer Chat, RF Chat, MQTT Chat)   │ |
| │      4. Sensor      (MPU6050, IR, Ultrasonic, PIR, Touch, DHT)│ |
| │      5. GPIO        (Servo, Waveforms, Motor, NeoPixel, I2C)  │ |
| │      6. Games       (Snake, Bird, Bricks, Pong + High Scores) │ |
| │      7. Settings    (4 UI Engines, Brightness, SysInfo, About)│ |
| │      8. Firmware    (SD .bin Flasher, GitHub OTA, Version)    │ |
| └───────────────────────────────────────────────────────────────┘ |
|  [UP / DN] Navigate    [RIGHT] Select    [LEFT] Back    [CTR] Exit|
|___________________________________________________________________|
```

---

## 🎮 Tactile Navigation Pad

Proto S1 uses a **5-button tactile navigation pad** connected to hardware-debounced GPIOs with internal pull-ups (`HIGH_PULL`, `Active LOW`, repeat acceleration on hold):

```text
                      ┌───────────────┐
                      │   ▲ UP (26)   │
                      │   Prev / +    │
     ┌────────────────┼───────────────┼────────────────┐
     │   ◄ LEFT (25)  │  ● CENTER(32) │   ► RIGHT(27)  │
     │   Back / -     │  Select/Home  │  Select / +    │
     └────────────────┼───────────────┼────────────────┘
                      │  ▼ DOWN (33)  │
                      │   Next / -    │
                      └───────────────┘
```

| Button | ESP32 GPIO | Mode | Navigation Role | In-Tool / Interactive Action |
| :--- | :---: | :---: | :--- | :--- |
| **UP** | `GPIO 26` | `INPUT_PULLUP` | Scroll / Move Up | Move mouse up, increase angle/brightness, move pin cursor up |
| **DOWN** | `GPIO 33` | `INPUT_PULLUP` | Scroll / Move Down | Move mouse down, decrease brightness, move pin cursor down |
| **LEFT** | `GPIO 25` | `INPUT_PULLUP` | Back / Cancel | Move cursor/mouse left, decrease frequency/angle/duty |
| **RIGHT** | `GPIO 27` | `INPUT_PULLUP` | **Select / OK** | Enter submenu, move mouse right, increase frequency/angle/duty |
| **CENTER** | `GPIO 32` | `INPUT_PULLUP` | **Action / Exit** | Confirm selection, mouse click, long-press to exit BLE HID modes |

---

## 🔌 Hardware Pinout & Display Auto-Detection

### Fixed System Bus Allocation ([include/pindefs.h](include/pindefs.h) & [include/CONFIG.h](include/CONFIG.h))

| Subsystem | Signal | ESP32 GPIO | Technical Notes |
| :--- | :--- | :---: | :--- |
| **OLED Display (I2C)** | `SDA` | `GPIO 21` | I2C Data (`0x3C` primary, `0x3D` fallback) |
| | `SCL` | `GPIO 22` | I2C Clock |
| **MicroSD Card (VSPI)** | `SCK` | `GPIO 18` | 20 MHz SPI clock (4 MHz automatic fallback) |
| | `MISO` | `GPIO 19` | SPI Master In / Slave Out |
| | `MOSI` | `GPIO 23` | SPI Master Out / Slave In |
| | `CS` | `GPIO 13` | SD Card Chip Select |
| **5-Way Tactile Pad** | `UP` | `GPIO 26` | Active LOW, 50 ms hardware debounce |
| | `DOWN` | `GPIO 33` | Active LOW, 50 ms hardware debounce |
| | `LEFT` | `GPIO 25` | Active LOW (`Back`) |
| | `RIGHT` | `GPIO 27` | Active LOW (`Select / OK`) |
| | `CENTER` | `GPIO 32` | Active LOW (`Center / Exit`) |

### `DualOLED` Auto-Detection Engine ([include/display.h](include/display.h))
Built-in `DISPLAY_AUTO` probes I2C addresses `0x3C` / `0x3D` at boot and inspects the controller status readback byte to automatically configure the initialization registers for either a **1.3" SH1106** or **0.96" SSD1306** 128×64 monochrome OLED without recompiling firmware. Dedicated `-D DISPLAY_TYPE=DISPLAY_SSD1306` build target is also provided in [platformio.ini](platformio.ini).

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
   (IO / Trig/Echo) GPIO 14 ───┤ 12             19 ├─── GPIO 4  (Available)
   (PWM / Signal)   GPIO 12 ───┤ 13             18 ├─── GPIO 0  (Boot)
   (SD Card CS)     GPIO 13 ───┤ 14             17 ├─── GPIO 2  (Default LED/IO)
                        GND ───┤ 15             16 ├─── GPIO 15 (Available)
                               └───────────────────┘
```

---

## 🔬 24-Pin Visual DIP IC Expansion Bay

Both the **GPIO Laboratory** ([src/gpio_module.cpp](src/gpio_module.cpp)) and **Sensor Lab** ([src/sensor_module.cpp](src/sensor_module.cpp)) render an interactive **24-pin DIP IC schematic** directly on the OLED screen so you can dynamically select and route any safe header pin to a sensor or actuator—while automatically protecting critical system lines (navigation buttons & OLED I2C).

```text
Top Row (12 Pins):
  [ 3.3 ] [ SCL ] [ SDA ] [  2  ] [ 18  ] [ 19  ] [ 23  ] [ 14  ] [ 12  ] [ 13  ] [ 3.3 ] [ GND ]

Bottom Row (12 Pins):
  [ +5  ] [ GND ] [ 32  ] [ 27  ] [ 26  ] [ 25  ] [ 39  ] [ 36  ] [ 35  ] [ 34  ] [ 3.3 ] [ GND ]
```

| Row & Slot | Label | GPIO | Role / Protection Status |
| :---: | :---: | :---: | :--- |
| **Top 1 / 11** | `3.3` | — | 3.3V Regulated Power Rail |
| **Top 2** | `SCL` | `GPIO 22` | I2C Clock (Protected System Bus) |
| **Top 3** | `SDA` | `GPIO 21` | I2C Data (Protected System Bus) |
| **Top 4** | `2` | `GPIO 2` | General Purpose Digital I/O & Default Pin |
| **Top 5** | `18` | `GPIO 18` | SPI SCK / Available Digital I/O |
| **Top 6** | `19` | `GPIO 19` | SPI MISO / Available Digital I/O |
| **Top 7** | `23` | `GPIO 23` | SPI MOSI / Available Digital I/O |
| **Top 8** | `14` | `GPIO 14` | Available I/O / Ultrasonic Echo Default |
| **Top 9** | `12` | `GPIO 12` | Available I/O / PWM / Waveforms |
| **Top 10** | `13` | `GPIO 13` | MicroSD Chip Select (`SD_CS`) |
| **Top 12** | `GND` | — | Common Ground |
| **Bottom 1** | `+5` | — | 5V VIN Power Rail |
| **Bottom 2 / 12** | `GND` | — | Common Ground |
| **Bottom 3–6** | `32, 27, 26, 25` | `32, 27, 26, 25` | Navigation Buttons (Protected System Pins) |
| **Bottom 7–10** | `39, 36, 35, 34` | `39, 36, 35, 34` | Input-Only Pins (ADC1 Analog / Digital Sensors) |
| **Bottom 11** | `3.3` | — | Auxiliary 3.3V Power Rail |

---

## 🛠️ Complete Feature Suite (`8` Core Subsystems)

### 1. 📡 WiFi Suite (`WiFi`) — [src/wifi_module.cpp](src/wifi_module.cpp)
* **WiFi Scan**: Asynchronous 2.4 GHz network discovery (up to `25` networks) with an animated hourglass splash screen. Displays **SSID** (including `<Hidden>`), **RSSI (dBm)**, **Channel**, **BSSID**, and **Encryption Mode** (`OPEN`, `WEP`, `WPA-PSK`, `WPA2-PSK`, `WPA/WPA2`, `WPA2-ENT`, `WPA3-PSK`, `WPA2/WPA3`).
* **OTA Web Portal**: Spins up a SoftAP (`Proto-S1-OTA`, IP `192.168.4.1`) with a built-in **Captive Portal DNS server** (`generate_204`, `hotspot-detect.html`) and responsive Web UI to monitor SD storage usage, browse files, upload files wirelessly to the SD card, or delete files.
* **Connect WiFi**: Scan nearby APs and enter passwords via a built-in **On-Screen Virtual Keyboard** (supports Caps Lock and Symbol modes), automatically saving valid credentials to NVS (`pw_wifi`).
* **Saved Logs**: Persistent NVS storage for up to `12` WiFi networks with one-click reconnect or macOS/Windows-style modal delete confirmation.

---

### 2. 🔵 Bluetooth Low Energy (`Bluetooth`) — [src/bluetooth_module.cpp](src/bluetooth_module.cpp)
Powered by **NimBLE-Arduino** with a **Composite HID Report Descriptor** (Report ID `1`: Keyboard, Report ID `2`: Mouse):
* **BLE Scanner**: Scans nearby BLE peripherals (up to `30` devices), inspecting Device Name, MAC Address, Address Type, and RSSI signal strength.
* **BLE Mouse**: Turns the 5-way D-pad into a wireless Bluetooth mouse with progressive hold acceleration (`20 ms` smooth ticks, speed ramp `3 -> 6 -> 10 -> 15`), left click, and live pairing status.
* **BLE Keyboard**: Full virtual on-screen keyboard (`1234567890` / `qwerty` / `asdf` / `zxcv`) plus a **Special / Function Keys page** (`ESC`, `TAB`, `ENT`, `DEL`, `SPC`, `HOME`, `END`, `PGUP`, `PGDN`, `WIN`).
* **HID Scripts (DuckyScript Runner)**: Scans `/scripts`, `/badkb`, `/hid`, and `/` on the MicroSD card for `.txt` payloads and executes them over BLE HID with live OLED progress bar and abort support. Supported commands:
  * `STRING <text>`, `DELAY <ms>`, `REM <comment>`
  * `ENTER`, `TAB`, `SPACE`, `BACKSPACE`, `ESCAPE` / `ESC`
  * `GUI <key>` / `WINDOWS <key>`
  * `UP` / `UPARROW`, `DOWN` / `DOWNARROW`, `LEFT` / `LEFTARROW`, `RIGHT` / `RIGHTARROW`

---

### 3. 💬 Communicate (`Communicate`) — [src/communicate_module.cpp](src/communicate_module.cpp)
* **ESP Chat (ESP-NOW Peer-to-Peer)**: Zero-router wireless chat between Proto S1 units over ESP-NOW (`Channel 1`). Features a 64×64 animated discovery screen, unique hardware UID (`Proto-<MAC>`), automatic peer beacon handshake popup (`** PEER FOUND! **`), message history log, and built-in virtual keyboard.
* **MQTT Chat**: Multi-device WiFi internet/LAN chat via `broker.hivemq.com:1883` using **PubSubClient** (`protos1/chat/<room>`). Automatically connects using saved NVS WiFi credentials and lets you customize room subjects on the OLED keyboard.
* **RF Chat (Sub-GHz)**: Dedicated menu module prepared for external **CC1101 / 433 MHz** Sub-GHz module expansion (displays hardware detection status).

---

### 4. 🔬 Sensor Diagnostic Lab (`Sensor`) — [src/sensor_module.cpp](src/sensor_module.cpp)
Includes the interactive **24-Pin Visual Sensor Pin Picker** (supports single-pin sensors plus dual-pin TRIG/ECHO selection for Ultrasonic):
* **MPU6050 (6-Axis IMU)**: I2C (`0x68` / `0x69`) accelerometer + gyroscope fusion computing real-time **Roll, Pitch, and Yaw**, displayed with an animated horizon indicator and calibration zeroing.
* **IR Sensor (LM393 Obstacle Module)**: Digital obstacle trigger monitor with live trigger counter and switchable `Active-LOW` / `Active-HIGH` polarity.
* **Ultrasonic (HC-SR04)**: Interactive two-step pin assignment (`TRIG` & `ECHO`), microsecond pulse timing, smoothed distance readout in `cm`, `in`, and `m`, plus a scaled `0–400 cm` range bar.
* **PIR Motion Sensor**: Real-time motion detection state, event counter, and elapsed hold timer.
* **Capacitive Touch Sensor (TTP223)**: Live touch detection with counter and configurable `Active-HIGH` / `Active-LOW` logic level.
* **DHT11**: Single-wire temperature ($^\circ\text{C}$) and relative humidity ($\%$) live decoder.

---

### 5. ⚡ GPIO Laboratory (`GPIO`) — [src/gpio_module.cpp](src/gpio_module.cpp)
Features `11` hardware signal & actuator tools mapped to any safe pin selected on the interactive **24-Pin Visual Pin Selector**:
1. **Servo**: Precise `50 Hz` PWM control (`0° – 180°` angle in `2°` increments) with live pulse-width readout (`500 µs – 2500 µs`) and gauge bar.
2. **Sine Wave**: Real-time animated OLED waveform oscilloscope + frequency sweep (`100 Hz – 10,000 Hz`).
3. **Square Wave**: Hardware LEDC PWM (`10-bit` resolution) with live adjustable frequency (`50 Hz – 40,000 Hz`) and duty cycle percentage.
4. **Triangle Wave**: Smooth linear ramp waveform generator (`50 Hz – 5,000 Hz`) with live OLED waveform preview.
5. **Blink LED**: Selectable blink rates (`1 Hz`, `2 Hz`, `5 Hz`, `10 Hz`, or `Manual` toggle).
6. **Flash LED**: Three operating modes — `Strobe` (adjustable Hz), `Torch (ON)`, and `Pulse`.
7. **Motor Driver**: DC motor PWM speed control (`0% – 100%`) with Forward/Reverse direction toggle.
8. **Relay**: Direct latching relay ON/OFF control screen.
9. **NeoPixel**: WS2812B RGB control with preset modes (`Red`, `Green`, `Blue`, `White`, `Rainbow`, `Off`).
10. **Push Button**: Digital input state tester with press counter and live `16`-sample scrolling logic waveform history.
11. **I2C Scanner**: Scans the I2C bus (`GPIO 21 / 22`) and auto-identifies common peripherals (`0x20–0x27` PCF8574/LCD, `0x3C/0x3D` OLED, `0x40` INA219/PCA9685, `0x48/0x49` ADS1115/TMP102, `0x50` AT24C32, `0x57` MAX30102, `0x68/0x69` MPU6050/DS3231, `0x76/0x77` BME280/BMP280).

---

### 6. 🕹️ Retro Arcade Games (`Games`) — [src/games_module.cpp](src/games_module.cpp)
Four crisp OLED arcade games with **persistent NVS high-score saving** (`pw_games`):
* **Snake**: Classic 4-directional snake with food spawning, collision detection, and score tracking.
* **Bird**: Fast-paced Flappy Bird clone with gravity/jump physics and scrolling pipe obstacles.
* **Bricks**: Paddle Breakout game with angled ball deflection physics and destructible brick grid.
* **Pong**: Single-player vs AI table tennis with predictive AI paddle movement and win counter.

---

### 7. ⚙️ System Settings & UI Engines (`Settings`) — [src/settings.cpp](src/settings.cpp) & [src/interface/](src/interface/)
All user preferences are saved persistently in NVS (`protos1`):
* **Interface Customization**:
  * **4 Main Menu Styles**: `Pages` (minimalist full-card view), `List` (animated sidebar list with live icons), `Wii` (6-slot channel grid launcher), and `DSi` (carousel card dock).
  * **2 Submenu Styles**: `Roll` (kinetic rolling selector) and `List` (compact rows).
  * **Color Scheme**: `Normal` (white-on-black) or `Inverted` (high-contrast black-on-white).
  * **Standby Auto-Sleep**: `Off`, `15s`, `30s`, `1m`, `2m`, or `5m` inactivity screen timeout.
* **Brightness**: Live hardware OLED contrast slider from `10%` to `100%`.
* **System Info**: Reports Flash Chip size & clock (`MB`/`MHz`), Free Heap RAM (`KB`), Free App partition space (`KB`), and MicroSD Card Free/Total storage.
* **Restart & Reset**: Instant `ESP.restart()` or one-click restoration of factory UI preferences.
* **About**: Plays a custom **150-frame 128×64 monochrome brand animation** ([src/about_animation.cpp](src/about_animation.cpp)), complementing the **150-frame boot animation** ([src/boot_animation.cpp](src/boot_animation.cpp)) with instant any-button skip.

---

### 8. Firmware Hub & Dual-OTA
Source: [src/firmware_module.cpp](src/firmware_module.cpp) & [partitions_ota.csv](partitions_ota.csv)
* **Flash (.bin) from SD Card**: Scans `/firmware`, `/bin`, and `/` on the MicroSD card (up to `25` `.bin` files) and writes directly to the Dual-OTA partition with confirmation modal and watchdog protection.
* **GitHub Cloud OTA Update**: Connects via saved WiFi credentials to stream updates over HTTPS (`WiFiClientSecure`) with live percentage progress bar.
* **Version Diagnostics**: Displays `Proto S1 v2.5`, Compile Date, ESP-IDF SDK version, and Silicon revision (`ESP32-D0WD`).

#### Dual-OTA Partition Table ([partitions_ota.csv](partitions_ota.csv))
Twin `1.98 MB` application partitions ensure updates never brick the device—if a new firmware crashes before marking itself valid (`esp_ota_mark_app_valid_cancel_rollback()`), the ESP32 bootloader automatically rolls back to the previous working image:
```csv
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x5000,
otadata,  data, ota,     0xe000,  0x2000,
app0,     app,  ota_0,   0x10000, 0x1F0000,
app1,     app,  ota_1,   0x200000,0x1F0000,
```

---

## 🌐 Web Serial Flasher Suite ([web/index.html](web/index.html))

Proto S1 ships with a bright-theme **Web Serial Firmware Deployment Suite** built with `esptool-js` for driver-free, zero-install browser flashing (Chrome, Edge, Brave, Opera):

* **MAC License Verification**: Reads the connected ESP32 hardware MAC address and checks against the remote `authorized_devices.json` registry before permitting writes. Unauthorized units are given a 1-click **Copy MAC Address** button and direct **WhatsApp activation link** (`+91 7338006528`).
* **Auto-Injected Boot Essentials**: Embedded Base64 bootloader (`0x1000`), partition table (`0x8000`), and `boot_app0` (`0xE000`) guarantee even freshly erased chips boot cleanly when flashing app binaries at `0x10000`, or full factory images at `0x0000`.
* **Cloud or Local `.bin` Support**: Stream the official release directly or select a custom local compiled `.bin` file, with selectable baud rates (`115200` / `460800` / `921600`) and full-chip erase option.

---

## 💻 Building from Source (PlatformIO)

### Prerequisites
* [VS Code](https://code.visualstudio.com/) with the [PlatformIO IDE Extension](https://platformio.org/)
* [Git](https://git-scm.com/)

### 1. Clone the Repository
```bash
git clone https://github.com/ProtoX-CREATION/ProtoS1.git
cd ProtoS1
```

### 2. PlatformIO Environments ([platformio.ini](platformio.ini))
Two ready-to-build environments are configured:
* **`esp32dev`** *(default)*: `-D DISPLAY_TYPE=DISPLAY_AUTO` (auto-detects SH1106 1.3" & SSD1306 0.96")
* **`esp32dev_096`**: `-D DISPLAY_TYPE=DISPLAY_SSD1306` (dedicated 0.96" SSD1306 build)

Library dependencies managed automatically by PlatformIO:
* `adafruit/Adafruit GFX Library@^1.11.9`
* `adafruit/Adafruit SH110X@^2.1.14`
* `adafruit/Adafruit SSD1306@^2.5.17`
* `gyverlibs/GyverButton@^3.8`
* `olikraus/U8g2_for_Adafruit_GFX@^1.8.0`
* `h2zero/NimBLE-Arduino@^2.5.0`
* `knolleary/PubSubClient@^2.8`

### 3. Build, Upload & Monitor
```bash
# Compile firmware binary
pio run

# Upload to Proto S1 via USB Serial
pio run -t upload

# Open Serial Monitor (115200 baud)
pio run -t monitor
```

---

## 📂 Repository File Layout

```text
ProtoS1/
├── include/
│   ├── CONFIG.h                 # Global configuration, OLED pins & OTA URLs
│   ├── display.h                # DualOLED auto-detect driver (SH1106 / SSD1306)
│   ├── hourglass_anim.h         # Animated loading frames for WiFi / MQTT / OTA
│   └── pindefs.h                # Fixed button, I2C, and VSPI SD pin definitions
├── partitions_ota.csv           # Dual-slot 1.98 MB OTA partition layout
├── platformio.ini               # PlatformIO build environments & dependencies
├── protoware WEB/               # Official website assets (https://s1.protox.in/)
│   └── protoware/
│       ├── index.html           # Product portal, specs & WhatsApp integration
│       ├── styles.css           # Bright studio design system
│       └── script.js            # GSAP ScrollTrigger cinematic video scrubber
├── src/
│   ├── interface/
│   │   ├── menu/                # 4 Main Menu Engines (list, dsi, wii, pages)
│   │   └── submenu/             # 2 Submenu Engines (list, roll)
│   ├── menu/                    # Menu item lists, icons & bitmap assets
│   ├── about_animation.cpp      # 150-frame 128x64 monochrome About animation
│   ├── bluetooth_module.cpp     # NimBLE Scanner, HID Mouse/Kbd & DuckyScript runner
│   ├── boot_animation.cpp       # 150-frame 128x64 startup animation
│   ├── communicate_module.cpp   # ESP-NOW chat, MQTT chat & RF placeholder
│   ├── firmware_module.cpp      # SD .bin flasher, GitHub OTA & Version info
│   ├── games_module.cpp         # Snake, Bird, Bricks & Pong + NVS high scores
│   ├── gpio_module.cpp          # 24-pin picker, waveforms, servo, actuators & I2C scan
│   ├── main.cpp                 # Boot sequence, OTA validation & event loop
│   ├── sensor_module.cpp        # 24-pin picker & 6 live sensor diagnostic tools
│   ├── settings.cpp             # NVS preferences, brightness, standby & sysinfo
│   └── wifi_module.cpp          # WiFi scan, Captive OTA Web Portal & NVS saved logs
├── web/
│   ├── authorized_devices.json  # Authorized hardware MAC registry
│   ├── embedded_boot_data.js    # Bootloader, partition & boot_app0 Base64 blobs
│   ├── esptool.js               # Web Serial ESP32 flashing engine
│   └── index.html               # Bright-theme Web Serial Flasher portal
└── README.md                    # Complete hardware & software documentation
```

---

## 📞 Hardware Availability & Support

For hardware orders, device activation, enterprise licensing, or technical enquiries:

* **Official Device Portal**: [https://s1.protox.in/](https://s1.protox.in/)
* **GitHub Repository**: [https://github.com/ProtoX-CREATION/ProtoS1](https://github.com/ProtoX-CREATION/ProtoS1)
* **Direct WhatsApp Support**: [Chat on WhatsApp (+91 7338006528)](https://wa.me/917338006528?text=Enquiry%20for%20the%20Proto%20S1%20hardware)
* **Organization**: **ProtoX** ([ProtoX-CREATION](https://github.com/ProtoX-CREATION))

---

<p align="center">
  <sub>Proto S1 Multi-Tool • Protoware OS v2.5 • Engineered by ProtoX-CREATION. All rights reserved.</sub>
</p>
