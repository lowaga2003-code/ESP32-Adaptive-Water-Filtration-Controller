# ESP32-Adaptive-Water-Filtration-Controller
End-to-end embedded IoT water tank &amp; 3-stage adaptive filtration controller on ESP32 featuring ADS1115 ADC sensing, interrupt-driven flow metering, dual I2C OLED telemetry, and hardware failsafe overrides.
## System Architecture
![System Architecture](docs/architecture_diagram.png)

## Hardware Prototype Setup
![Prototype Setup](docs/prototype_setup.jpg)
# Multi-Stage Smart Water Tank Monitoring & Adaptive Filtration System

An embedded IoT water tank monitoring and multi-stage adaptive filtration control system built on the **ESP32** microcontroller. Instead of passing all incoming water continuously through every filter stage, the controller evaluates live water quality telemetry and dynamically routes flow between **filtration** and **bypass** lines—extending filter lifespan while ensuring water safety.

---

## Key Features

* **Multi-Parameter Water Quality Sensing:** Real-time acquisition of **pH**, **TDS** (Total Dissolved Solids), and **Turbidity** via an external 16-bit **ADS1115** ADC over I2C.
* **Anti-Electrolysis TDS Power Switching:** Switched GPIO power control on the TDS probe so the sensor is only energized during measurement cycles, preventing probe polarization and degradation.
* **3-Stage Adaptive Valve Routing:** Automated state-control logic across **6 solenoid/relay channels (`V1`–`V6`)** to independently engage or bypass **Turbidity**, **TDS**, and **pH** filtration stages based on real-time water quality limits.
* **Ultrasonic Level & Hysteresis Pump Control:** Continuous tank level tracking (`TRIG`/`ECHO`) with automated hysteresis pump switching (`<= 10%` ON to `>= 90%` OFF) to prevent dry-running and overflow.
* **Interrupt-Driven Flow Telemetry:** Hardware interrupt service routines (`IRAM_ATTR`) across **3 flow sensors** (`F1`, `F2`, `F3`) for accurate pulse counting and cumulative liter calculation.
* **Hardware Emergency Failsafe:** Dedicated `INPUT_PULLUP` emergency stop trigger that immediately cuts power to the pump, closes all six valves, and locks the system into a safe `STOPPED` state.
* **Dual-OLED Telemetry Interface:** Two **128x64 SH1106G OLED** displays operating on separate I2C buses at `400 kHz`, cycling through tank level, pump state, live pH/TDS/turbidity values, cumulative liters, active filter stages, and open valves.

---

## Hardware Architecture

| Subsystem | Component / Interface | Details |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32 DevKit | Dual-core processing, hardware interrupts, dual I2C buses |
| **Analog Acquisition** | ADS1115 (16-Bit ADC) | Reads pH (`CH0`), TDS (`CH1`), and Turbidity (`CH2`) via I2C |
| **Level Sensing** | HC-SR04 Ultrasonic Sensor | Tank depth mapping (`4 cm` full to `28 cm` empty) |
| **Flow Metering** | 3x Hall-Effect Flow Sensors | Hardware interrupts (`450 pulses/L` calibration) |
| **Actuation** | 6x Solenoid Valves + Pump Relay | Independent filter/bypass routing per stage + main pump control |
| **Local UI** | 2x SH1106G 128x64 OLEDs | Bus 1 (`GPIO 21/22`) for Quality/Level; Bus 2 (`GPIO 16/17`) for Liters/Valves |
| **Safety Override** | Emergency Stop Switch | Active-LOW hardware interrupt/poll override (`GPIO 13`) |

---

## Pinout Configuration

| Peripheral | ESP32 GPIO | Notes |
| :--- | :--- | :--- |
| **I2C Bus 1 (OLED 1 & ADS1115)** | `GPIO 21` (SDA), `GPIO 22` (SCL) | `400 kHz`, OLED Address `0x3C` |
| **I2C Bus 2 (OLED 2)** | `GPIO 16` (SDA), `GPIO 17` (SCL) | `400 kHz`, `TwoWire(1)` |
| **Ultrasonic Sensor** | `GPIO 14` (TRIG), `GPIO 27` (ECHO) | `30 ms` pulse timeout |
| **TDS Probe Power Control** | `GPIO 25` | Switched HIGH only during sampling |
| **Main Water Pump Relay** | `GPIO 26` | Hysteresis control (`10%` – `90%`) |
| **Turbidity Stage Valves** | `GPIO 4` (Filter `V1`), `GPIO 5` (Bypass `V2`) | Mutually exclusive routing |
| **TDS Stage Valves** | `GPIO 18` (Filter `V3`), `GPIO 19` (Bypass `V4`) | Mutually exclusive routing |
| **pH Stage Valves** | `GPIO 23` (Filter `V5`), `GPIO 33` (Bypass `V6`) | Mutually exclusive routing |
| **Flow Sensors 1, 2, 3** | `GPIO 34`, `GPIO 35`, `GPIO 32` | `FALLING` edge `IRAM_ATTR` interrupts |
| **Emergency Stop** | `GPIO 13` | `INPUT_PULLUP` (Active LOW) |

---

## Required Libraries

Install the following libraries via the **Arduino Library Manager** or **PlatformIO**:
* `Wire` (Built-in ESP32 core)
* `Adafruit GFX Library`
* `Adafruit SH110X`
* `Adafruit ADS1X15`

---

## Recommended Repository Structure

```text
ESP32-Adaptive-Water-Filtration-Controller/
├── firmware/
│   └── adaptive_filtration_controller.ino
├── docs/
│   ├── architecture_diagram.png
│   └── prototype_setup.jpg
└── README.md
