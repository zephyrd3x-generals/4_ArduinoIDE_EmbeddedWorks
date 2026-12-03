# ESP32-S3 Industrial-Style Color Sorter

An automated, Wi-Fi-enabled color sorting machine built around the **ESP32-S3-DevKitC-1-N16R8V**. The project combines custom KiCad hardware schematics with Arduino/ESP32 firmware featuring a finite state machine (FSM), differential IR jam detection, persistent NVS configuration, a Serial CLI, and an embedded web dashboard.

---

## Repository Structure

```text
ESP32_S3_Industrial_Style_Color_Sorter/
├── colorsorter/
│   ├── ESP32_S3_Industrial_Style_Color_Sorter.ino   # Main ESP32-S3 firmware & Web UI
│   ├── esp32-s3_colorsorter.kicad_pro               # KiCad project file
│   ├── esp32-s3_colorsorter.kicad_sch               # KiCad schematic
│   ├── esp32-s3_colorsorter.kicad_pcb               # KiCad PCB layout
│   ├── esp32-s3_colorsorter.kicad_prl               # KiCad project local settings
│   ├── esp32-s3_colorsorter.csv                     # Bill of Materials (BOM)
│   ├── esp32-s3_colorsorter_casadewhitegroup.pdf    # Exported schematic PDF
│   └── report.txt                                   # KiCad plot report
└── extFootprints/
    └── ESP32-S3-DEVKITC-1-N16R8V/                   # External KiCad symbol, footprint & STEP model
```

---

## Hardware & Bill of Materials

Defined in [`colorsorter/esp32-s3_colorsorter.csv`](colorsorter/esp32-s3_colorsorter.csv):

| Ref | Qty | Component / Value | Notes |
| --- | --- | --- | --- |
| `U1` | 1 | `ESP32-S3-DEVKITC-1-N16R8V` | Main MCU (16 MB Flash, 8 MB Octal PSRAM) |
| `U2` | 1 | `LSF0108PW` | 8-channel bidirectional level shifter (`TSSOP-20`) |
| `U3` | 1 | `TCS3200` | Programmable color light-to-frequency sensor |
| `U4` | 1 | `HC-SR04` | Ultrasonic proximity sensor |
| `M1` | 1 | `Motor_Servo` | 270° positional chute servo |
| `M2` | 1 | `Motor_DC` | Conveyor DC motor |
| `3PIN_Relay?` | 1 | 3-Pin Relay Module | Drives conveyor motor (`RELAY_ACTIVE_LOW = true`) |
| `BZ1` | 1 | Passive Buzzer | Audio feedback, jam alarm, and MIDI playback |
| `D1`–`D3` | 3 | `B_LED`, `G_LED`, `R_LED` | External RGB status LEDs (with `R1`–`R3` 100 Ω) |
| `D4`, `D5` | 2 | `IR_TX`, `IR_RX` | 2-pin IR through-beam pair (`R4` 120 Ω, `R5` 10 kΩ pull-up) |

---

## GPIO Pin Mapping

Pin assignments configured in [`colorsorter/ESP32_S3_Industrial_Style_Color_Sorter.ino`](colorsorter/ESP32_S3_Industrial_Style_Color_Sorter.ino):

| Subsystem | Signal | GPIO | Notes |
| --- | --- | --- | --- |
| **TCS3200 Color Sensor** | `S0` / `S1` | `4` / `5` | Set to `HIGH` / `LOW` (20% frequency scaling) |
| | `S2` / `S3` | `6` / `7` | Photodiode filter selection (R/G/B) |
| | `OUT` | `15` | Pulse-width frequency output |
| **HC-SR04 Ultrasonic** | `TRIG` / `ECHO` | `16` / `17` | 30 ms pulse timeout |
| **2-Pin IR Through-Beam** | `IR_TX` | `14` | IR LED driven through series resistor |
| | `IR_RX` | `9` | ADC1 input with pull-up to 3.3 V (off PSRAM pins 35/36) |
| **Status LEDs** | Red / Green / Blue | `10` / `11` / `12` | External sorted-color indicators |
| **Onboard RGB LED** | `ONBOARD_LED` | `48` | Wi-Fi status, green baseline blink, white conveyor blink |
| **Actuators** | `SERVO_PIN` | `8` | 50 Hz, 14-bit LEDC PWM (500–2500 µs for 0°–270°) |
| | `BUZZER_PIN` | `13` | `tone()` / non-blocking MIDI sequencer |
| | `RELAY_PIN` | `18` | Active-low conveyor relay control |

---

## Firmware Architecture

### Sorting State Machine (`MODE_NORMAL`)

The firmware boots directly into `MODE_NORMAL` after homing the servo to `0°` and connecting to Wi-Fi:

1. **Baseline Capture (`NS_CAPTURE_PROX_BASELINE`)**: Blinks the onboard LED **green** while averaging ultrasonic readings over `proxBaselineMs` (default `1500 ms`).
2. **Object Detection (`NS_WAIT_PROX_CHANGE`)**: Waits for 2 consecutive distance readings differing from the baseline by more than `proxToleranceCM` (default `1.5 cm`).
3. **Color Voting (`NS_DETECT_COLOR`)**: Samples the TCS3200 over `colorSenseMs` (default `2000 ms`) and locks the majority vote (`Red`, `Green`, `Blue`, or `Other/Unknown`).
4. **Chute Positioning (`NS_SERVO_SETTLE`)**: Moves the 270° servo to the configured target angle and waits `servoSettleMs` (default `500 ms`).
5. **Conveyor & IR Verification (`NS_RUN_RELAY`)**: Enables the relay for the color's runtime while blinking the onboard LED **white** and polling the differential 2-pin IR beam every `25 ms` (4-sample ambient-cancelled delta compared against `irThreshold`, default `80`):
   - **Pass**: Plays a 3× confirmation beep and increments persistent NVS candy counters.
   - **Jam**: If no object crosses the IR beam before the relay stops, triggers the jam alarm (`JAM ALARM`) and alerts the Web UI.

### Default Sorting Parameters

| Category | Default Servo Angle | Default Conveyor Runtime |
| --- | --- | --- |
| **Red** | `80°` | `2000 ms` |
| **Green** | `50°` | `3000 ms` |
| **Blue** | `35°` | `4000 ms` |
| **Other** | `0°` | `4000 ms` |

All calibration curves (`colorcal`), sorting parameters (`sortcfg`), and counters (`candyCnt`) are persisted in ESP32 NVS (`Preferences`).

---

## Getting Started

1. **Configure Wi-Fi** (optional): Update `WIFI_SSID` and `WIFI_PASSWORD` near the top of [`ESP32_S3_Industrial_Style_Color_Sorter.ino`](colorsorter/ESP32_S3_Industrial_Style_Color_Sorter.ino).
   - If the station connection times out after 8 seconds, the ESP32-S3 automatically launches a SoftAP hotspot:
     - **SSID**: `ESP32S3-ColorSorter`
     - **Password**: `12345678`
2. **Board & Upload**:
   - Target board: **ESP32S3 Dev Module** (`ESP32-S3-DEVKITC-1-N16R8V`, OPI PSRAM enabled if required by your Arduino core setup).
   - Required libraries (included with Arduino ESP32 core): `WiFi`, `WebServer`, `Preferences`.
3. **Connect**:
   - Open the Serial Monitor at **`115200` baud**, or browse to `http://<device-ip>` (printed at boot) to access the **ESP32-S3 Color Sorter Dashboard**.

---

## Control Interfaces

### Web Dashboard & HTTP API (Port `80`)

- `GET /` — Embedded single-page dashboard (live console/CLI, telemetry, counters, parameter editor, RGB calibration, hardware tests, and browser-side MIDI file parser/uploader)
- `GET /api/state` — JSON telemetry, parameters, calibration, counters, and console log
- `GET /api/mode?mode=<normal|stop|test_all|test_color|test_prox|test_ir>` — Switch operating mode
- `GET /api/param?...` — Update/save sorting angles, relay durations, timing, or IR threshold (`reset` restores defaults)
- `GET /api/cal?ch=<r|g|b|white|black|reset>&val=<0-255>` — Calibrate or reset TCS3200 channels
- `GET /api/test?act=<servo|relay|buzzer_scale|buzzer_tone>&...` — Direct actuator tests
- `GET /api/midi?action=<play|stop|upload>&...` — Buzzer MIDI playback control
- `GET /api/counts?action=<reset|clear_jam>` — Reset counters or clear jam alarm
- `GET /api/cmd?cmd=<cli_command>` — Execute any Serial CLI command remotely
- `GET /api/clearlog` — Clear the web console buffer

### Serial CLI (`115200` baud)

```text
cal [-r -g -b] --set <0-255> | cal --reset
param [-r|-g|-b|-o] <deg> [ms] | param -ir <thresh> | param --reset
count | count --reset
test | test -color | test -prox | test -ir | test -servo <0-270>
test -buzzer [freq] [ms] | test -stop
normal | stop | help
```
