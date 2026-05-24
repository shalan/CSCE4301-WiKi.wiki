# Project Title: GreenWave — Emergency Vehicle Traffic Preemption System

| Name | GitHub |
| ---- | ------ |
| Ziad Gaballah | [ZiadGaballah](https://github.com/ZiadGaballah) |
| Hamza Kamel | [hamzaabbas17](https://github.com/hamzaabbas17) |
| Khadeejah Iraky | [KoukiXia](https://github.com/KoukiXia) |

**Github Repo:** https://github.com/KoukiXia/Emergency-Vehicle-Traffic-Preemption-System

**Link to Proposal Slides:** https://github.com/KoukiXia/Emergency-Vehicle-Traffic-Preemption-System/blob/main/Slides%201.pdf

**Link to Progress Slides:** https://github.com/KoukiXia/Emergency-Vehicle-Traffic-Preemption-System/blob/main/Slides%202.pdf

**Link to Final Slides:** https://github.com/KoukiXia/Emergency-Vehicle-Traffic-Preemption-System/blob/main/Slides%203.pdf

<img alt="greenwave-hero" src="https://github.com/user-attachments/assets/579f33a8-05f3-4c26-9ba3-01f5029d52cd" style="max-width: 100%; height: auto;" />

*Figure 1. Physical deployment concept. The Ambulance Unit (foreground) carries the GPS antenna, emergency-mode toggle, OLED link-status display, and LoRa radio. The Intersection Unit (mounted on the signal pole, cutaway shown inset) hosts the second ESP32, LoRa receiver, OLED, and buzzer, and drives a standard 4-approach signal head. The two communicate over LoRa at 868 MHz.*

---
## Reader's Guide
This wiki documents GreenWave's full lifecycle: the original proposal, the M3 simulation-based progress demo, the as-built hardware system delivered at M4, and an honest accounting of what was and wasn't implemented relative to the original scope.
- **§1** is the proposal as submitted. Some details (ESP32, 868 MHz, OLEDs, GPS, 4-approach signal head) were later revised — see §2 and §4 for the as-built design.
- **§2** is the as-built architecture (the truthful version).
- **§3** is the M3 simulation progress checkpoint.
- **§4** is the Checkpoint B hardware integration update.
- **§5** is the final implementation: firmware architecture, RTOS task design, protocol, state machine.
- **§6** is testing and validation, including the honest FR status table.
- **§7** is project management.
- **§8** is lessons learned and known limitations.
- **§9** is media: photos, video, and serial captures.
---
# 1. The Proposal
## Abstract / Elevator Pitch
In Cairo and most Egyptian cities, ambulances lose critical minutes stuck in gridlock. Published figures put the average ambulance response time in Egypt at 8 to 15 minutes, and it is common to see emergency vehicles trapped behind traffic with sirens blaring. For conditions like cardiac arrest, stroke, or major trauma, every minute of delay measurably reduces survival rate. Meanwhile, cities like Dubai, several US metros, and parts of Germany and the UK already deploy Emergency Vehicle Preemption (EVP) systems (Opticom, EMTRAC, Commsignia V2X) that turn intersections green for approaching emergency vehicles, cutting response times by 14 to 23 percent. No comparable system is deployed in Egypt.
GreenWave is a prototype Emergency Vehicle Preemption system built around two microcontrollers running FreeRTOS, connected by a LoRa radio link. An "ambulance unit" carries a physical "Emergency Mode" switch. When the driver asserts the switch, it broadcasts a signed preemption request packet over LoRa every two seconds. A stationary "intersection unit" runs a multi-phase traffic light state machine with red/yellow/green LEDs for two approaches (priority direction and cross-traffic). On receiving a valid preemption request, the intersection controller safely aborts its current phase (respecting yellow-clearance and all-red intervals), grants a green to the priority approach, holds it while packets keep arriving, then returns to normal cycle when the ambulance has passed.
The project demonstrates hardware-software co-design (microcontrollers + LoRa + actuated signal head), non-trivial real-time behavior (phase safety, clearance timing, preemption arbitration), an RTOS architecture with multiple concurrent tasks communicating through binary semaphores, and authenticated wireless V2I (vehicle-to-infrastructure) communication.
## Problem Statement
[See the original proposal for the full literature scan and motivation.]
Briefly: Egypt has no deployed EVP system; international precedent exists (Opticom in US since the 1970s, modern GPS-radio EVP in Seattle/Minneapolis showing 14–23% response-time reduction, Dubai RTA's smart-ambulance program). We address the gap with a student-scale, open, inexpensive prototype.
## Original Solution (as proposed)
Two ESP32 nodes running FreeRTOS, LoRa as the V2I radio, GPS on the vehicle, a 4-approach signal head with 12 LEDs. The ambulance unit was intended to fuse GPS speed, heading, and distance-to-intersection to gate preemption requests. The intersection unit was to run a 4-phase signal FSM with directional filtering (±45° heading match) and GPS-based clearance detection.
## Functional Requirements (proposed)
The original FR list (FR1–FR11) defined RTOS architecture, GPS-gated transmission, directional filtering, safe phase transitions, HMAC authentication, replay protection, fail-safe flashing red, manual override, and OLED observability.
**Several of these were revised, partially completed, or descoped during implementation** — see §2 (as-built) and §6.4 (honest FR status table) for the current state.
---
# 2. System Architecture (As Built)
This section documents the actual delivered system. Where the proposal differs, the as-built version takes precedence and the divergence is noted.
```mermaid
flowchart LR
subgraph AMBULANCE["🚑 AMBULANCE UNIT"]
direction TB
BTN_A["Emergency<br>Button (PA8)"]
MCU_A["STM32L432KC<br>Nucleo-L432KC<br><br>FreeRTOS<br>• buttonTask<br>• radioTask (2s)<br>• sirenTask (2Hz)<br>• defaultTask (1Hz)"]
LED_A["LD3<br>Siren Indicator<br>(PB3)"]
LORA_A["SX1278 LoRa<br>433 MHz"]
ANT_A["λ/4 Antenna<br>17 cm wire"]
BTN_A -->|EXTI falling<br>+ semaphore| MCU_A
MCU_A -->|GPIO toggle| LED_A
MCU_A <-->|SPI1| LORA_A
LORA_A --- ANT_A
end
subgraph INTERSECTION["🚦 INTERSECTION UNIT"]
direction TB
ANT_I["λ/4 Antenna<br>17 cm wire"]
LORA_I["SX1278 LoRa<br>433 MHz"]
MCU_I["STM32L432KC<br>Nucleo-L432KC<br><br>FreeRTOS<br>• radioRxTask (sem)<br>• stateMachineTask (10Hz)<br>• buttonTask (sem + long-press)<br>• defaultTask (1Hz)"]
BTN_I["Test Button<br>(PA8)<br>short=preempt<br>long=override"]
LED_LD3["LD3<br>RX Indicator"]
LEDS_NS["NS LEDs<br>RED · YEL · GRN<br>PA0 PA1 PA4"]
LEDS_EW["EW LEDs<br>RED · YEL · GRN<br>PA11 PA12 PB5"]
ANT_I --- LORA_I
LORA_I <-->|SPI1| MCU_I
LORA_I -.->|DIO0 EXTI<br>+ semaphore| MCU_I
BTN_I -->|EXTI + semaphore| MCU_I
MCU_I -->|GPIO| LED_LD3
MCU_I -->|GPIO| LEDS_NS
MCU_I -->|GPIO| LEDS_EW
end
ANT_A <==>|"LoRa 433 MHz<br>SF7 · BW 125 kHz<br>HMAC-signed<br>24-byte packet<br>every 2 seconds"| ANT_I
style AMBULANCE fill:#fff5e6,stroke:#cc7700,stroke-width:2px
style INTERSECTION fill:#e6f3ff,stroke:#0066cc,stroke-width:2px
style LORA_A fill:#ffe6e6
style LORA_I fill:#ffe6e6
style MCU_A fill:#f0f0f0
style MCU_I fill:#f0f0f0