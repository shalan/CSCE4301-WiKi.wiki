# Submitted By:
* Mohamed Ayoub - 900212213 [GitHub Link]
* Noureldeen Allama - 900202115 [GitHub Link]
* Sabry Ahmed - 900214356 [GitHub Link]
 

# GitHub Repository:
* [Link]()

# Abstract:
The **Automated Shutter & Environmental Monitor** is a comprehensive Internet of Things (IoT) solution engineered to enhance indoor safety and comfort. Leveraging the ESP32 microcontroller’s dual-core processing capabilities, the system continuously monitors five critical environmental parameters: air quality, temperature, humidity, rain presence, and ambient light intensity.  
The final implementation features a fully integrated servo motor actuation mechanism that automatically controls window shutters in real time—closing during rainfall or poor air quality conditions and opening based on ambient light levels. Additionally, the system employs Wi-Fi telemetry to stream live sensor data to a custom-built web dashboard, enabling remote monitoring, visualization, and manual override control.

# Introduction & Background:

## Problem Statement:
Unpredictable weather patterns and increasing urban pollution pose significant risks to indoor environments. Sudden rain can cause water damage when windows are left open, while poor air quality can negatively impact occupant health. Furthermore, manual control of shutters for thermal and lighting comfort is inefficient and often overlooked.

## Project Objectives:
* **Multi-Parametric Sensing:** Simultaneous acquisition of temperature, humidity, rain, light intensity, and air quality data.  
* **Automated Actuation:** Immediate mechanical control of window shutters using a servo motor in response to environmental hazards.  
* **Remote Visualization:** A fully functional web dashboard displaying real-time readings for all sensors.  
* **Alert System:** Integrated buzzer alarms and LCD notifications for critical events.

# Proposed Components:
| Controller | DHT11 | Raindrop Sensor | 
| :---: | :---: | :---: |
| ESP32-WROOM-32 | Temperature & Humidity | Rain Detection |
| **LDR Module** | **Air Quality Sensor** | **Servo Motor** |
| Light Intensity | MQ-135 / Dust Sensor | Shutter Actuation |
| **Active Buzzer** | **LCD Display (I2C)** | |
| Audio Alerts | Local Status Output | |

# System Architecture:

## High-Level Design:
The system adopts a centralized polling architecture where the ESP32 acts as the core controller, interfacing with both digital and analog sensors. Sensor data is processed locally to make actuation decisions while simultaneously being transmitted over Wi-Fi to a web-based dashboard using WebSocket communication.

## System Block Diagram:
<img width="672" height="363" alt="image" src="https://github.com/user-attachments/assets/f6c7f001-c9ce-411c-89d8-0a722a2ba93f" />

### Software Stack:
- **Framework:** ESP-IDF (FreeRTOS)  
- **Language:** C  
- **Communication Protocols:**  
  - Wi-Fi (Station Mode)  
  - WebSocket (Real-time dashboard updates)  
  - PWM / LEDC (Servo motor control)  
  - I2C (LCD communication)

---

# Hardware Implementation:

## Component Selection & Analysis:
* **Controller (ESP32-WROOM-32):** Selected for its dual-core architecture, built-in Wi-Fi, and robust ADC and PWM capabilities.  
* **Servo Motor (SG90 / MG995):** Chosen for precise angular control, enabling defined shutter positions (0° closed, 90°/180° open).  
* **Air Quality Sensor:** Configured to detect hazardous gas or particulate concentration spikes, triggering an immediate safety response.  
* **LDR Module:** Implemented using a voltage divider circuit connected to the ESP32 ADC to detect day/night conditions.

# Software Logic:

## Automation Loop:
The system logic operates as a prioritized state machine:

1. **Safety Priority:**  
   - If rain exceeds a threshold **OR** air quality is poor → Servo forces shutter **CLOSED**, buzzer activates.  
2. **Comfort Priority:**  
   - If safety conditions are clear → Light level determines shutter position (Day = Open, Night = Close).  
3. **Manual Override:**  
   - Commands from the web dashboard override all automation logic and lock the servo position.

## Control Logic Flowchart:
*(Placeholder: Insert flowchart illustrating sensor read → safety checks → comfort logic → servo control)*

## Prototype:

The Acebot wooden house model serves as a physical prototype for integrating all project components. It allows realistic testing of automation behaviors and environmental responses.

<img width="309" height="175" alt="image" src="https://github.com/user-attachments/assets/adb7fc0e-cc30-42f9-a824-9392ea8eef99" />




---

# Data Analytics Dashboard:
The web dashboard functions as the central command interface for the system. It displays real-time sensor data using dynamic gauges and indicators, including temperature, humidity, rain status, light intensity, and air quality classification (Good / Moderate / Hazardous).  
A dedicated servo control section allows users to remotely open or close the shutter, with the interface reflecting the current shutter state. Connection status indicators confirm active WebSocket communication with the ESP32.

---

# Challenges Faced:
* **Servo Power Stability:** Initial servo current draw caused ESP32 brownouts. This was resolved using an external power supply with a shared ground.  
* **ADC Calibration:** Multiple analog sensors required careful ADC channel selection and 11 dB attenuation configuration to ensure accurate, non-overlapping readings.  
* **Sensor Fusion Logic:** Establishing a strict priority hierarchy (e.g., rain overriding light-based logic) required robust conditional design.

---

# Code Organization:

## File Structure:
