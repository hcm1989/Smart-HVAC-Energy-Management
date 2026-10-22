# Smart HVAC Energy Management System

**Master's Thesis Project** by Hélder da Costa Mateus  
Instituto Politécnico de Setúbal — Mestrado em Engenharia Eletrotécnica e de Computadores  
Orientador: Prof. Jorge Martins  
Setembro de 2022

## Overview

This project presents a prototype of a **remote and intelligent energy management system** for HVAC (Heating, Ventilation and Air Conditioning) electrical boards.

The system replaces traditional manual and local control (mini-PLCs, physical switches, LED panels) with a modern IoT architecture that enables:

- Remote monitoring and control
- Real-time energy consumption tracking
- Data logging and historical analysis
- Intelligent load management and load shedding
- Temperature, door and window sensor integration
- Easy maintenance and fault diagnosis

The goal is to make HVAC boards more energy-efficient, cost-effective, and easier to maintain using Industry 4.0 principles.

![Protótipo do Quadro AVAC](images/prototype.jpg)

*Protótipo desenvolvido do sistema de gestão de energia em quadro AVAC.*

## System Architecture

The prototype consists of two main parts that communicate via Wi-Fi using the MQTT protocol:

1. **Remote Module** — based on **ESP32-S2**
   - Controls contactors and relays
   - Reads digital and analog sensors (temperature, door, window, etc.)
   - Can operate as Access Point or Station
   - Fallback local web interface

2. **Central Unit** — based on **Raspberry Pi** + Touchscreen LCD
   - Receives data from the energy meter via **RS485 / Modbus RTU**
   - Central web application (Django)
   - SQLite database for historical data
   - Intuitive dashboard for the end user and administrator
   - Displays real-time power, setpoints, priorities, status of fans/units, etc.

![Diagrama de Blocos](images/block_diagram.jpg)

*Diagrama de blocos do protótipo.*

![Architecture Diagram](https://raw.githubusercontent.com/hcm1989/Smart-HVAC-Energy-Management/main/images/architecture.svg)

### Key Technologies

| Component          | Technologies                                      |
|--------------------|---------------------------------------------------|
| Remote Module      | ESP32-S2, C, MQTT, SPIFFS, Wi-Fi                  |
| Central Unit       | Raspberry Pi, Python, Django, SQLite, MQTT        |
| Communication      | MQTT, RS485 (Modbus RTU)                          |
| Frontend           | HTML, CSS, JavaScript, JSON                       |
| Hardware           | Energy meter (Socomec), contactors, sensors, VSD  |

## Main Advantages

- **Cost-effective**: ESP32-S2 (~€12) vs traditional mini-PLC (~€100)
- **Remote access**: No need for physical presence for simple adjustments or diagnostics
- **Energy optimization**: Time-based scheduling, load shedding, temperature control, tariff-aware decisions
- **Data-driven**: Historical consumption, number of contactor operations, sensor states
- **Scalable**: Easy to add more remote modules
- **Ecological**: Reduces need for physical switches and LED panels

## Project Status

This repository documents the academic prototype developed for the master's thesis *"Sistemas de Apoio à Gestão de Energia de um Quadro AVAC"*.

The full thesis (Portuguese) is available upon request. The prototype was successfully tested and validated.

---

**Interested in collaborating, licensing, or implementing similar solutions?**  
Feel free to open an issue or contact me through my portfolio:  
[CircuitCodeCraft](https://github.com/hcm1989/CircuitCodeCraft)

---

*Developed by Hélder Mateus — Electrical, Computer and Software Engineer*
