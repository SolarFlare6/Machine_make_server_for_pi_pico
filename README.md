# MachineMake Device Server — Raspberry Pi Pico W (MicroPython)

A lightweight **MicroPython** implementation of the **MachineMake Device Server** for the **Raspberry Pi Pico W** (and Pico 2 W).

This project is part of the **[Pi4_robot_quad](https://github.com/SolarFlare6/Pi4_robot_quad)** robot project. It is a microcontroller port of the **[machine_make_server](https://github.com/SolarFlare6/machine_make_server)** reference Device Server (DCP v1.0) and is designed to work seamlessly with the **[MachineMake](https://github.com/SolarFlare6/MachineMake)** mobile application.

---

## Ecosystem

| Component | Repository | Role |
| :--- | :--- | :--- |
| **Robot Project** | [SolarFlare6/Pi4_robot_quad](https://github.com/SolarFlare6/Pi4_robot_quad) | Main quadruped robot project this firmware is part of |
| **Device Server Spec & Reference** | [SolarFlare6/machine_make_server](https://github.com/SolarFlare6/machine_make_server) | Reference Device Control Protocol (DCP) server implementation |
| **Mobile App** | [SolarFlare6/MachineMake](https://github.com/SolarFlare6/MachineMake) | Flutter mobile client for discovery, pairing, telemetry, and control |

---

## How It Works

### Architecture Overview

The server runs asynchronously on MicroPython's `asyncio` event loop and exposes the Pico W's onboard hardware and GPIO header over the **Device Control Protocol (DCP v1.0)**:

```text
MachineMake Mobile App
  │
  ├── Wi-Fi WebSocket (ws://<pico-ip>:8765)  +  UDP Discovery Beacon (port 8766)
  └── BLE GATT Peripheral (optional, via aioble)
        │
        ▼
  DCPHandler (dcp_handler.py)
  ├─ Supports Format A (standard DCP requests) & Format B (mobile app envelopes)
  ├─ Handles hello, negotiate, auth, capabilities, tools, subscribe_events, ping, execute
  │
  ▼
  DeviceAgent (device_agent.py)  ──►  SafetyManager (safety_manager.py)
  ├─ Verifies session authentication, permission level (READ_ONLY / CONTROL / ADMIN)
  ├─ Enforces single CONTROL owner arbitration (session.py)
  ├─ Validates arguments, PWM limits, and protects CYW43 radio pins (GP23–25, GP29)
  │
  ▼
  ToolRegistry (tool_registry.py)  ──►  PicoController (pico_controller.py)
  └─ Executes hardware commands (LED, GPIO, PWM, Servo, ADC, I2C, Power) & long-running tasks
```

### Boot & Runtime Lifecycle (`main.py`)

When the Pico W powers on, MicroPython automatically executes `main.py`:

1. **Configuration & Hardware Setup:** Loads `config/device_config.json` and `config/wifi.json` via `app_config.py`, initializes `PicoController`, and flashes the onboard LED (`blink_oke`).
2. **I2C Bus Scan:** Because the Pico W's onboard hardware is known, full system scanning is skipped. Instead, `hardware_mapper.py` scans the configured hardware I2C buses (default: Bus 0 on `GP4/GP5` and Bus 1 on `GP6/GP7`), identifies common ICs (e.g., PCA9685, MPU6050, SSD1306, BMP280/BME280), and reserves SDA/SCL pins if devices are detected.
3. **Identity, Capabilities & Tools:** Generates a stable device ID from the board's unique flash ID (`pico-w-<hex>`), builds the DCP capability list, and registers hardware tools. To prevent RP2040 heap fragmentation (`MemoryError`), capability and tool lists are pre-cached and auxiliary tools are kept executable by name without inflating the broadcast tool list.
4. **Wi-Fi Connection & AP Fallback:** `wifi_manager.py` connects to the configured station network(s) in `config/wifi.json`.
   - On successful connection, the onboard LED **blinks repeatedly for 3 seconds** and then turns off.
   - If no configured Wi-Fi network is reachable and `ap_fallback` is enabled, the Pico W starts its own Access Point (`MachineMake-Pico`).
   - Optionally synchronizes time via NTP.
5. **Servers & Background Tasks:**
   - **WebSocket Server** (`transports/websocket_transport.py`) listens on port `8765`.
   - **UDP Discovery Beacon** broadcasts device presence and responds to queries on port `8766` so the MachineMake app discovers the Pico automatically on the LAN.
   - **BLE GATT Server** (`transports/bluetooth_transport.py`) starts if `aioble` is installed and BLE is enabled, using chunked framing for large JSON messages.
   - **Telemetry Loop** streams periodic status updates to subscribed clients.
   - **BOOTSEL Monitor** watches the physical `BOOTSEL` button to approve pending pairing requests.
   - **Serial Console** provides a non-blocking USB REPL command interface when connected to a PC.
6. **Connection-Loss Safety:** If a client holding `CONTROL` ownership disconnects unexpectedly, the server automatically runs `safe_stop()` to release PWM/servo outputs.

### Visual LED Status Indicators

| LED Behavior | Meaning |
| :--- | :--- |
| Short double flash on boot | Hardware initialized |
| Repeated blinking for 3 seconds, then OFF | Connected to Wi-Fi (or AP mode active) |
| Fast continuous flashing | Pending pairing request (press `BOOTSEL` or type `y` to approve) |
| Rapid alert flashing (10 Hz) | Fatal error — inspect `/crash_log.txt` or `/error_log.txt` via Thonny |

---

## Project Structure

```text
Machine_make_pico_code/
├── main.py                      # Entry point (boot sequence, asyncio loops, console)
├── app_config.py                # Configuration loader (device_config.json & wifi.json)
├── pico_controller.py           # Hardware controller (LED, GPIO, PWM, Servo, ADC, temp, power)
├── hardware_mapper.py           # Hardware map (DCP-HW-1.0) & machine.I2C bus scanner
├── capability_mapper.py         # Maps Pico W peripherals to DCP capabilities
├── tool_registry.py             # DCP tool definitions, schemas & handlers
├── dcp_handler.py               # Dual-envelope DCP dispatcher (Formats A & B)
├── device_agent.py              # Execution security pipeline (Auth -> Perm -> Safety -> Run)
├── safety_manager.py            # Argument range checks & CONTROL ownership enforcement
├── session.py                   # Client sessions & single CONTROL owner management
├── auth.py                      # TrustStore & HMAC-SHA256 challenge-response
├── pairing.py                   # QR payload generation & interactive pairing
├── event_manager.py             # DCP event broadcaster (telemetry & task updates)
├── task_manager.py              # Async long-running task lifecycle manager
├── wifi_manager.py              # Wi-Fi STA connection, AP fallback & NTP sync
├── identity.py                  # Stable device ID & metadata
├── util.py                      # Logging, crypto, UUID, time & JSON file helpers
├── config/
│   ├── device_config.json       # Device identity, I2C buses, safety limits & transports
│   └── wifi.json                # Wi-Fi SSID/password, country code & AP fallback settings
├── transports/
│   ├── websocket_transport.py   # Asyncio RFC 6455 WebSocket server (port 8765)
│   └── bluetooth_transport.py   # BLE GATT peripheral server with chunking (aioble)
└── host_tools/
    └── make_qr.py               # PC helper script to render QR codes from serial output
```

> **Note:** The `host_tools/` folder is meant to be run on your PC — you do **not** need to upload it to the Pico W.

---

## How to Load onto the Raspberry Pi Pico W

### 1. Flash MicroPython Firmware

1. Download the latest **MicroPython UF2** for **Raspberry Pi Pico W** (`RPI_PICO_W-*.uf2`, or `RPI_PICO2_W-*.uf2` for Pico 2 W) from [micropython.org](https://micropython.org/download/RPI_PICO_W/).
2. Hold down the **BOOTSEL** button on the Pico W and plug it into your computer via USB.
3. Release **BOOTSEL** — a USB drive named `RPI-RP2` will appear.
4. Drag and drop the `.uf2` file onto the `RPI-RP2` drive. The board will reboot automatically into MicroPython.

### 2. Configure Wi-Fi and Device Settings

Before uploading, edit `config/wifi.json` on your computer with your network credentials:

```json
{
  "networks": [
    {
      "ssid": "YOUR_WIFI_SSID",
      "password": "YOUR_WIFI_PASSWORD"
    }
  ],
  "country": "DE",
  "hostname": "machinemake-pico",
  "connect_timeout_s": 15,
  "power_save": false,
  "ap_fallback": true,
  "ap_ssid": "MachineMake-Pico",
  "ap_password": "machinemake"
}
```

> Set `"country"` to your 2-letter ISO country code (e.g., `"US"`, `"GB"`, `"DE"`). You can add multiple entries to `"networks"` as fallbacks.

You can also customize the device name, I2C pins, ports, and safety limits in `config/device_config.json`.

### 3. Upload Files to the Pico W

> **Important:** All `.py` files and the `config/` and `transports/` folders must be placed directly in the **root directory (`/`)** of the Pico W so MicroPython can import modules and auto-run `main.py` on standalone power.

#### Option A: Using Thonny IDE (Recommended)

1. Open **Thonny** and select **MicroPython (Raspberry Pi Pico)** in the bottom-right interpreter selector.
2. Enable the file browser: **View → Files**.
3. In the **top pane** (*This computer*), navigate to your `Machine_make_pico_code/` folder.
4. Select all `.py` files in the root folder, right-click, and choose **Upload to /**.
5. Right-click the `config` folder and choose **Upload to /** (this creates `/config/` on the Pico with `wifi.json` and `device_config.json`).
6. Right-click the `transports` folder and choose **Upload to /** (this creates `/transports/` on the Pico with `websocket_transport.py` and `bluetooth_transport.py`).
7. Verify that the **bottom pane** (*Raspberry Pi Pico*) shows `main.py`, all other `.py` files, `config/`, and `transports/` at `/`.

#### Option B: Using `mpremote` (CLI)

From inside the `Machine_make_pico_code/` directory:

```bash
pip install mpremote

# Upload all root Python files
for f in *.py; do mpremote fs cp "$f" :"$f"; done

# Upload config/ and transports/ folders
mpremote fs mkdir :config
mpremote fs cp -r config/* :config/
mpremote fs mkdir :transports
mpremote fs cp -r transports/* :transports/
```

*(On Windows PowerShell, replace the `for` loop with: `Get-ChildItem *.py | ForEach-Object { mpremote fs cp $_.Name ":$($_.Name)" }`.)*

### 4. (Optional) Install `aioble` for Bluetooth LE Support

Wi-Fi works out of the box. If you also want BLE GATT transport:

- **Via `mpremote`:**
  ```bash
  mpremote mip install aioble
  ```
- **Via Thonny:** Go to **Tools → Manage packages...**, search for `micropython-aioble` / `aioble`, and install it to the Pico.

If `aioble` is not installed, the server gracefully skips BLE and runs Wi-Fi only.

### 5. Run the Server

- **In Thonny:** Press **Stop/Restart** (`Ctrl+F2`) or open `/main.py` on the Pico and click **Run** to view live logs in the Shell.
- **Standalone (Power Bank / Wall Adapter / Robot Power):** Simply unplug from your PC and power the Pico W. MicroPython automatically runs `/main.py` on boot, connects to Wi-Fi, and blinks the onboard LED for 3 seconds once connected.

---

## Pairing & Connecting with the MachineMake App

1. **Automatic Discovery:** Ensure your phone is on the same Wi-Fi network (or connected to the `MachineMake-Pico` fallback AP). Open the **[MachineMake](https://github.com/SolarFlare6/MachineMake)** app — it listens for the Pico's UDP beacon on port `8766` and displays the device automatically.
2. **QR Code Pairing:** On boot (when no trusted devices are saved), the Pico prints a `QR_PAYLOAD:{...}` line to USB serial. Render it as a scannable QR code on your PC:
   ```bash
   pip install qrcode pyserial
   python host_tools/make_qr.py --port COM3
   ```
3. **Interactive Pairing:** When a pairing request arrives from the app:
   - Press and hold the **BOOTSEL** button on the Pico W for ~0.5 seconds while the LED flashes, **or**
   - Type `y` and press Enter in the serial console.

### Serial Console Commands

When connected via USB (e.g., Thonny Shell or a serial terminal), you can type:

| Command | Action |
| :--- | :--- |
| `status` | Show Device ID, uptime, free RAM, core temperature, and active sessions |
| `devices` | List paired clients in `TrustStore` and active WebSocket/BLE sessions |
| `qr [name]` | Generate and print a new QR pairing payload |
| `y` / `n` | Approve or deny the oldest pending pairing request |
| `scan` | Rescan both I2C buses for connected devices |
| `reboot` | Reboot the Pico W |
| `help` | List available console commands |

---

## Supported Hardware & DCP Tools

| Category | Exposed Tools | Notes |
| :--- | :--- | :--- |
| **Onboard LED** | `set_led`, `toggle_led`, `get_led`, `blink_oke` | Additional patterns (`blink_warning`, `flash_alert`, `blink_led`, `animate_running_process`) are also callable by name |
| **GPIO** | `gpio_write`, `gpio_read` | Supports `GP0–GP22` and `GP26–GP28`; CYW43 radio pins (`GP23–25`, `GP29`) are protected |
| **PWM & Servos** | `pwm_set`, `pwm_stop`, `set_servo_angle`, `get_servo_angles` | Configurable frequency limits (default `10 Hz – 100 kHz`); `set_servo_pulse` & `cleanup_servos` also registered |
| **ADC & Sensors** | `adc_read`, `get_temperature`, `get_bootsel_button` | Analog input on `GP26–GP28`, internal RP2040/RP2350 temperature sensor, BOOTSEL state |
| **I2C** | Auto-scanned on boot (`scan` via console) | Default Bus 0 (`GP4/GP5`) and Bus 1 (`GP6/GP7`) |
| **Safety & Power** | `emergency_stop`, `safe_stop`, `reboot`, `get_battery`, `get_hardware_info` | `shutdown`, `sleep`, `bootloader`, `get_storage`, `get_system_stats`, `set_config`, `needle_prompt` also registered |

---

## Troubleshooting

- **Errors while running headless (without USB):** Any unhandled exception is written to `/error_log.txt` or `/crash_log.txt` on the Pico's flash. Plug the Pico back into Thonny and open those files to see the exact traceback.
- **Cannot find the Pico on Wi-Fi:** Check that `config/wifi.json` has the correct SSID, password, and 2-letter `country` code, and verify your router uses **2.4 GHz** (the Pico W does not support 5 GHz Wi-Fi). If station connection fails, look for the fallback Wi-Fi network `MachineMake-Pico`.
- **Import errors on boot:** Confirm that `main.py`, all `.py` modules, `config/`, and `transports/` are uploaded directly to `/` (not nested inside a subfolder).
