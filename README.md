# Smart HVAC Energy Management System

**Master's Thesis Project** by Hélder da Costa Mateus  
Polytechnic Institute of Setúbal — Master's Degree in Electrical and Computer Engineering  
Supervisor: Prof. Jorge Martins  
September 2022

## Overview

This project presents a prototype of a **remote and intelligent energy management system** for HVAC (Heating, Ventilation and Air Conditioning) electrical boards.

The system replaces traditional manual and local control methods (mini-PLCs, physical switches, LED panels) with a modern IoT architecture that enables:

- Remote monitoring and control
- Real-time energy consumption tracking
- Data logging and historical analysis
- Intelligent load management and load shedding
- Integration of temperature, door, and window sensors
- Simplified maintenance and fault diagnosis

The main goal is to make HVAC boards more energy-efficient, cost-effective, and easier to maintain by applying Industry 4.0 principles.

![HVAC Board Prototype](images/prototype.jpg)

*Developed prototype of the energy management system installed in an HVAC electrical board.*

## Demo Video

[![Watch the system tests](https://img.youtube.com/vi/DJjtcLS2oaU/hqdefault.jpg)](https://www.youtube.com/watch?v=DJjtcLS2oaU)

*Demonstration of the prototype tests: motor speed control with Fire Control Center, load activation/deactivation, smoke extraction, and maximum power control.*

## System Architecture

The prototype consists of two main components that communicate over Wi-Fi using the MQTT protocol:

1. **Remote Module** — based on **ESP32-S2**
   - Controls contactors and relays
   - Reads digital and analog sensors (temperature, door status, window status, etc.)
   - Can operate in Access Point or Station mode
   - Includes a local fallback web interface

2. **Central Unit** — based on **Raspberry Pi** with a touchscreen LCD
   - Reads data from the energy meter via **RS485 / Modbus RTU**
   - Hosts the main web application (Django)
   - Uses SQLite for historical data storage
   - Provides an intuitive dashboard for end users and administrators
   - Displays real-time power, setpoints, priorities, and status of fans/units

![Block Diagram](images/block_diagram.jpg)

*Block diagram of the prototype.*

![Architecture Diagram](images/architecture.png)

*High-level system architecture.*

## Software Architecture

![Software Architecture](images/software_architecture.jpg)

*Software architecture overview: Remote Module (ESP32-S2), MQTT communication layer, and Central Unit (Django + SQLite + Dashboard).*

The software is divided into two main parts that communicate asynchronously through MQTT.

### Remote Module (ESP32-S2)
- Written in **C** (Arduino / ESP-IDF style)
- MQTT client that publishes sensor data and subscribes to control commands
- Reads digital inputs (door, window, status) and analog sensors (temperature via DHT11 or similar)
- Controls relays and contactors via GPIO
- Local fallback web server (SPIFFS) when the central unit is unavailable
- Supports Access Point or Station mode

**ESP32-S2 firmware source code:**  
[https://github.com/hcm1989/ogooue_esp32_mqtt](https://github.com/hcm1989/ogooue_esp32_mqtt)

### Central Unit (Raspberry Pi)
- **Django** web framework (Python) for the main application and REST endpoints
- **SQLite** database for storing historical consumption, events, and configuration
- MQTT client that receives data from remote modules and publishes commands
- **Modbus RTU** over **RS485** to read real-time power, voltage, current, and energy from the energy meter
- Business logic for load management, scheduling, and alarms
- Touchscreen-friendly dashboard (HTML + CSS + JavaScript)

**Django source code for the central unit:**  
[https://github.com/hcm1989/djangoProjectOgooueBackupV2](https://github.com/hcm1989/djangoProjectOgooueBackupV2)

### Data Flow
1. Sensors and energy meter → Remote Module / Central Unit
2. Data is published via MQTT
3. Django backend processes, stores, and applies control logic
4. Dashboard displays real-time values and historical charts
5. Commands (on/off, setpoints, priorities) are sent back through MQTT to the remote modules

### Load Shedding & Control Logic
The system implements intelligent load management with several strategies:

- **Priority-based load shedding**: Each load (fans, units, pumps, etc.) has a configurable priority. When total power exceeds a defined threshold, lower-priority loads are automatically switched off.
- **Time-based scheduling**: Loads can be turned on/off according to daily or weekly schedules (e.g., reduce ventilation during night hours or weekends).
- **Temperature and occupancy awareness**: Decisions can take into account temperature readings and door/window status (e.g., avoid cooling if windows are open).
- **Threshold monitoring**: Real-time comparison of measured power against setpoints, with configurable hysteresis to avoid rapid cycling of contactors.
- **Manual override**: Administrators can force loads on/off or change priorities through the dashboard.

### Database Structure (SQLite)
The central database stores both configuration and historical data:

- **Loads / Devices**: Name, priority, current state, associated remote module, type (fan, unit, etc.)
- **Setpoints & Thresholds**: Maximum power, temperature limits, scheduling rules
- **Historical Measurements**: Timestamped power, voltage, current, energy, temperature, and sensor states
- **Events & Alarms**: Contactor operations, threshold violations, communication errors, manual overrides
- **Users / Roles**: Basic authentication for administrator vs. operator access

This structure supports later analysis of energy consumption patterns, number of operations of each contactor, and fault diagnosis.

### Dashboard
The web interface (accessible locally on the Raspberry Pi touchscreen or remotely) provides:

- **Real-time overview**: Current total power, status of all loads, temperature, door/window states
- **Control panel**: Change setpoints, priorities, enable/disable schedules, force loads on/off
- **Historical charts**: Consumption over time, temperature trends, operation counters
- **Alarm view**: Recent events and active warnings
- **Configuration**: Add/edit remote modules, loads, and scheduling rules

The frontend uses HTML, CSS, and JavaScript (with JSON data from Django views/API) and is optimized for touchscreen use.

### Key Technologies

| Component          | Technologies                                      |
|--------------------|---------------------------------------------------|
| Remote Module      | ESP32-S2, C, MQTT, SPIFFS, Wi-Fi                  |
| Central Unit       | Raspberry Pi, Python, Django, SQLite, MQTT        |
| Communication      | MQTT, RS485 (Modbus RTU)                          |
| Frontend           | HTML, CSS, JavaScript, JSON                       |
| Hardware           | Energy meter (Socomec), contactors, sensors, VSD  |

## Main Advantages

- **Cost-effective**: ESP32-S2 (~€12) compared to traditional mini-PLC (~€100)
- **Remote access**: No need for physical presence for simple adjustments or diagnostics
- **Energy optimization**: Time-based scheduling, load shedding, temperature control, and tariff-aware decisions
- **Data-driven**: Historical consumption records, contactor operation counts, and sensor states
- **Scalable**: Easy to add more remote modules
- **Sustainable**: Reduces the need for physical switches and LED panels

## Configuration & Certificates

**Important:** Never commit real certificates or passwords to this repository.

1. Copy the example file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and set your real values:
   ```env
   CERT_PATH=/home/pi/certs/client.pem
   CERT_PASSWORD=your_real_password
   MQTT_BROKER=your_mqtt_broker_ip_or_hostname
   MQTT_PORT=your_mqtt_port
   ```

3. Place your certificate files outside the repository (or in a `certs/` folder that is ignored by Git).

The application reads these values from environment variables at runtime.  
The `.env` file and any certificate files are listed in `.gitignore` and will not be pushed to GitHub.

## Project Status

This repository documents the academic prototype developed for the master's thesis *"Energy Management Support Systems for an HVAC Board"*.

The full thesis (originally written in Portuguese) is available upon request. The prototype was successfully tested and validated.

---

**Interested in collaborating, licensing, or implementing similar solutions?**  
Feel free to open an issue or contact me through my portfolio:  
[CircuitCodeCraft](https://github.com/hcm1989/CircuitCodeCraft)

---

*Developed by Hélder Mateus — Electrical, Computer and Software Engineer*
