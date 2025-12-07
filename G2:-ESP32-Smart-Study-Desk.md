# Submitted By:
* Mahmoud Nour [GitHub Link](https://github.com/mahmoudnour2)
* Mohamed Elshemy [GitHub Link](https://github.com/mohamedwaleedelshemy)
* Mohanad Abouserie [Github Link](https://github.com/mohanadabouserie)

# GitHub Repository:
* [Link](https://github.com/mohamedwaleedelshemy/ESP-32-Smart-Study-Desk)

# Report:
* [Link](https://github.com/user-attachments/files/23940003/Embedded.pdf)

# Abstract:
The Smart Study Desk is an embedded IoT system designed to optimize the physical study environment. Built on the ESP32 Microcontroller, it actively monitors lighting, room climate, and user presence. It automates desk lighting to reduce eye strain and provides real-time feedback on productivity and environmental distractions via an LCD display and buzzer.

# Background:

## Problem:
Inadequate study environments hinder productivity.

Common issues include:
* Poor Lighting: Causes eye strain and fatigue.
* Lack of Accountability: Frequent and unmonitored breaks reduce total study time.
* High Temperature: Elevated room temperature can reduce alertness and cognitive performance. It also makes studying physically uncomfortable, lowering productivity.


## Solution:
A low-cost, automated controller that acts as a productivity coach:
* Automatic Lighting: LDR sensor triggers the lamp when it gets dark.
* Focus Timer: A PIR motion sensor tracks the user’s presence at the desk, providing accurate measurements of productive study time versus breaks.
* Thermal Regulation with Smart Fan Control: When the temperature exceeds a predefined threshold, the system activates a cooling fan. The fan speed (or power) increases proportionally to the difference between the current temperature and the threshold—providing efficient, adaptive cooling to maintain a comfortable study environment.

# Proposed Components:
| Controller (ESP32) | LDR Module | Sound Sensor |
| :---: | :---: | :---: |
| <img src="https://private-user-images.githubusercontent.com/78423697/522549672-b25df6b2-2b28-435f-9b15-07192ce7e166.jpg" width="200"> | <img src="https://private-user-images.githubusercontent.com/78423697/522549670-863e0f94-b1ef-426b-8793-79d9218dba69.jpg" width="200"> | <img src="https://private-user-images.githubusercontent.com/78423697/522549671-6c617e3d-d476-4b59-86fb-e5e34f0c7116.webp" width="200"> |
| **PIR Motion Sensor** | **DHT22 (Climate)** | **Actuators (Relay)** |
| <img src="https://private-user-images.githubusercontent.com/78423697/522556893-048c3871-658b-48f4-a580-cdb3c2745186.webp" width="200"> | <img src="https://private-user-images.githubusercontent.com/78423697/522556895-48db85dc-3f0b-4b61-a237-1a8d356af8dc.jpg" width="200"> | <img src="https://private-user-images.githubusercontent.com/78423697/522556896-f423b3f2-ef5f-4aef-94c9-f3bf138160ee.webp" width="200"> |
| **Active Buzzer** | **LCD Display (I2C)** | **Speaker Module** |
| <img src="https://private-user-images.githubusercontent.com/78423697/522556897-553c960b-fbac-47b5-9747-7a3a05b3b6fc.webp" width="200"> | <img src="https://private-user-images.githubusercontent.com/78423697/522556894-f8cb4827-6a34-475f-a724-780c6b5a619b.png" width="200"> | <img src="https://github.com/user-attachments/assets/4c9b8c58-ee67-475c-80c4-7a9558230ff5" width="200"> |

# Hardware Connection Diagram:
```mermaid
graph LR;
    ESP32[ESP32 Controller]
    
    %% Power Lines
    VCC((3.3V / 5V)) --- ESP32
    GND((GND)) --- ESP32
    
    %% Sensors
    ESP32 -->|GPIO 4| DHT22[DHT22 Temp/Hum];
    ESP32 -->|GPIO 13| PIR[PIR Motion];
    ESP32 -->|GPIO 34| LDR[LDR Light Sensor];
    ESP32 -->|GPIO 35| Sound[Sound Sensor];
    
    %% Actuators
    ESP32 -->|GPIO 5| Relay[Relay Module];
    ESP32 -->|GPIO 18| Buzzer[Active Buzzer];
    
    %% Display (I2C)
    ESP32 -->|GPIO 21| LCD_SDA[LCD SDA];
    ESP32 -->|GPIO 22| LCD_SCL[LCD SCL];

```

# Software Logic (Flow Chart):
```mermaid
graph TD;
    Start([Start System]) --> Init[Initialize Sensors & WiFi];
    Init --> ReadSensors[Read DHT22, LDR, PIR, Mic];

    %% Light Control Logic
    ReadSensors --> CheckLight{Light < Threshold?};
    CheckLight -- Yes --> LampON[Relay ON];
    CheckLight -- No --> LampOFF[Relay OFF];
    LampON --> Display;
    LampOFF --> Display;

    %% Temperature Control Logic
    ReadSensors --> CheckTemperature{Temperature > Threshold?};
    CheckTemperature -- Yes --> FanON[Fan On];
    CheckTemperature -- No --> FanOFF[Fan Off];
    FanON --> Display;
    FanOFF --> Display;

    %% Presence & Focus Logic
    ReadSensors --> CheckPresence{Motion Detected?};
    
    %% User Present
    CheckPresence -- Yes --> LogTime[Increment Focus Timer];
    LogTime --> Display;

    %% User Absent (New Logic)
    CheckPresence -- No --> CheckIdle{Idle Timeout Exceeded?};
    CheckIdle -- No --> Display;
    CheckIdle -- Yes --> TimeoutAction[Update Session & Trigger Buzzer];
    TimeoutAction --> Display;

    %% Loop System
    Display[Update LCD Display] --> ReadSensors;

```
# Challenges Faced:
* The ESP32 had smaller number of pins compared to other micro-controllers we used like the STM32. This made it difficult to connect a number of peripherals and actuators as we have in our project. We initially set up an LCD but had to change to an I2C LCD so that we can use a smaller number of pins.
* The ESP32 provided only 5V which made it difficult to power the Fan which needed 12V. We opted for an external battery to power our fan.
* All the I2C LCDs were taken from the CSCE workshop so it took us time until we independently obtain one.
* We mis-understoond the professor and used high level Arduino libraries but then had to re-write the whole code.

# Build Instructions:

```bash
# Set up ESP-IDF environment
. $HOME/esp/esp-idf/export.sh  # Linux/Mac
# OR
%USERPROFILE%\esp\esp-idf\export.bat  # Windows

# Configure WiFi credentials in main.c
# Edit WIFI_SSID and WIFI_PASS

# Build project
cd Embedded
idf.py build

# Flash to ESP32
idf.py -p COM9 flash  # Windows
idf.py -p /dev/ttyUSB0 flash  # Linux

# Monitor serial output
idf.py -p COM9 monitor

# Access web dashboard
# Check serial output for IP address
# Open browser: http://<ESP32_IP_ADDRESS>
```
## Code Organization

### File Structure
```
Embedded/
├── main/
│   ├── main.c              (648 lines - all functionality)
│   └── CMakeLists.txt
├── build/                  (Generated build artifacts)
├── CMakeLists.txt          (Project configuration)
├── sdkconfig               (ESP-IDF configuration)
```

### Function Organization in main.c
1. **Includes & Defines** (Lines 1-65)
2. **DHT22 Functions** (Lines 66-96)
3. **I2C & LCD Functions** (Lines 97-174)
4. **Fan PWM Functions** (Lines 176-239)
5. **WiFi Functions** (Lines 242-272)
6. **HTTP Server & HTML** (Lines 275-405)
7. **Sensor Task** (Lines 448-558)
8. **Main Entry Point** (Lines 561-648)

---