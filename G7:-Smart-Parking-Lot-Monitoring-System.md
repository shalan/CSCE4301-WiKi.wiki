# Project Title: Smart Parking Lot Monitoring System

| Name  | GitHub
| ------------- | ------------- |
| Mohamed Sabry | [MohamedOmarSabry](https://github.com/MohamedOmarSabry) |
| Omar Bahgat | [omar-bahgat](https://github.com/omar-bahgat) |

**Github Repo:** [Smart-Parking-Monitoring-System](https://github.com/MohamedOmarSabry/Smart-Parking-Monitoring-System)


# 1. The Proposal

## Abstract / Elevator Pitch: 
Finding a parking spot is a daily frustration — drivers waste time circling lots with no idea which slots are actually free. The Smart Parking Slot Monitoring System eliminates that problem by giving real-time, per-slot occupancy visibility to both on-site drivers and remote users.

Each parking slot is equipped with an HC-SR04 ultrasonic sensor connected to an ESP32 microcontroller. When a vehicle pulls in or leaves, the system detects the change automatically and within one second updates three outputs: a red/green LED directly above the slot, an LED matrix display showing the total free-slot count for the lane, and a live web dashboard accessible from any browser. 

The result is a fully automated, wireless, low-cost alternative to manual monitoring and expensive commercial systems — built from off-the-shelf embedded components.


## Project Objectives & Scope: 

* Per-slot vehicle detection using ultrasonic sensors
* Real-time slot monitoring
* Occupancy detection (free vs occupied using distance thresholds)
* LED indicators per slot (green = free, red = occupied)
* LED matrix display showing number of available slots per lane
* WiFi-based communication (ESP32) sending JSON data to a backend server
* Web-based dashboard for live monitoring and visualization

# 2. System Architecture

## 2.1 High-Level Block Diagram: 
<img width="834" height="388" alt="block-diagram" src="https://github.com/user-attachments/assets/135294e3-27a2-40e4-9c97-77eb2bb59865" />

## Subsystem Breakdown: 

The system is organized into three hardware tiers and one software/cloud tier:

### Tier 1 — Slot Controller (per parking slot)
An ESP32 running the Occupancy Detection Module reads a dedicated HC-SR04 ultrasonic sensor via GPIO. It classifies the slot as FREE or OCCUPIED, then drives a red/green LED pair reflecting the current state. Slot state changes are reported up to the Lane Controller over Bluetooth.

### Tier 2 — Lane Controller (per lane)
An ESP32 aggregates state reports from all Slot Controllers in its lane over Bluetooth. It updates the lane's LED matrix display (free slot count) via SPI and forwards occupancy JSON payloads to the Central Controller over WiFi.

### Tier 3 — Central Controller (one per parking lot)
An ESP32 receives lane-level data over WiFi, maintains the global slot map, drives the central LED matrix display via SPI, and sends the JSON occupancy payload to the backend over WiFi.

### Tier 4 — Backend + Web Dashboard (cloud)
A lightweight server (Flask or Node.js) receives JSON on every state change and at a 1-second heartbeat interval. It stores event logs, and pushes live updates to a web dashboard. The dashboard shows a per-slot status map and real-time total occupancy percentage.



# 3. Hardware Design

## Component Selection:

|      **ESP32 Board**      |   **32×16 LED Matrix**   |   **Ultrasonic Sensor**   |     **RGB LED**     | **5VDC 2A Wall Adapter** |
| :-----------------------: | :----------------------: | :-----------------------: | :-----------------: | :----------------------: |
| <img src="https://github.com/user-attachments/assets/a4465005-4ef3-41c7-9ac2-4eef88aec9ce" width="200"/> | <img src="https://github.com/user-attachments/assets/0e6f4435-73fb-4092-a99a-40a58ed08075" width="200"/> | <img src="https://github.com/user-attachments/assets/1a05b67b-3724-4c64-94f9-f8583fd02095" width="200"/> | <img src="https://github.com/user-attachments/assets/e815294b-8de8-422b-bc20-fa8cf62340d1" width="200"/> | <img src="https://github.com/user-attachments/assets/b1952fb9-b8dc-4bd8-9571-6142b2a67b69" width="200"/> |

## Schematics & Wiring: 
Circuit diagrams, pinout tables, and breadboard layouts.

## Bill of Materials (BOM): 
| Component | Part Number | Quantity | Unit Cost (EGP) | Total Cost (EGP) | Datasheet |
|---|---|---|---|---|---|
| ESP32 Microcontroller Board | ESP32-WROOM-32 | 7 | — | — | [Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf) |
| Red LED (5mm) | L-7113ID | 4 | — | — | — |
| Green LED (5mm) | L-7113GD | 4 | — | — | — |
| HC-SR04 Ultrasonic Sensor | HC-SR04 | 4 | — | — | [Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) |
| MAX7219 32x16 LED Matrix Module | HX-2088 | 3 | — | — | [Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX7219-MAX7221.pdf) |
| 5VDC 2A Wall Adapter | SS-MW5V2A | 1 | — | — | — |

## Power Budget: 
Calculations ensuring your power supply can handle the peak current draw of all components combined.

# 4. Software Implementation

## Software Architecture: 
Description of the firmware design (e.g., Bare-metal Superloop, Interrupt-driven, or RTOS).

## Flowcharts & State Machines: 
Visual diagrams mapping out the core logic, state transitions, and interrupt service routines (ISRs).

## Key Algorithms: 
Explanations of any complex logic used (e.g., PID control loops, digital filtering, sensor fusion).

## Development Environment: 
Compilers, IDEs, and toolchains used (e.g., Keil, PlatformIO, STM32CubeIDE).

# 5. Testing, Validation & Debugging

## Unit Testing: 
How individual hardware components and software functions were tested in isolation.

## Integration Testing: 
How the system was tested as a whole.

## Challenges & Solutions: 
A log of major bugs, hardware failures, or design flaws you encountered, and the engineering steps you took to solve them.

# 6. Results & Demonstration

## Final Prototype: 
High-quality photos of the completed build.

## Video Demonstration: 
A link to a short video showing the system working in real-time under various conditions.

## Performance Metrics: 
Data showing how well the project met its initial objectives (e.g., "Response time was measured at 12ms, well within our 50ms goal").

# 7. Project Management

## 7.1 Division of Labor: 
A clear breakdown of who worked on what (professors usually require this to grade individual contributions).
* System Design
* Hardware Build
* System Implementation
* Integration
* Test & Debug

## 7.2 Timeline: 

### Week 1 — Hardware Setup & Sensor Integration

> **Goal:** Get all physical components wired up and individually verified before writing any application logic.

- [ ] Breadboard ESP32 + HC-SR04 ultrasonic sensors
- [ ] Validate ultrasonic distance thresholds for occupancy detection
- [ ] Wire red/green LED indicators per slot
- [ ] Wire LCD/LED matrix display
- [ ] Basic GPIO blink test
- [ ] Sensor read test (raw distance values logging correctly)

---

### Week 2 — Core Logic & Local Feedback

> **Goal:** The system can detect occupancy on each slot independently and reflect it locally in real time.

- [ ] Implement debounce state machine (threshold + hold timer)
- [ ] Per-slot occupancy classification (FREE / OCCUPIED)
- [ ] Real-time LED updates (< 1 second from state change)
- [ ] Real-time LED matrix display updates (free slot count)
- [ ] Unit test each slot controller independently

---

### Week 3 — WiFi & Backend Integration

> **Goal:** Data leaves the microcontroller and reaches a server reliably.

- [ ] ESP32 WiFi connection + JSON payload transmission
- [ ] Build Flask / Node.js backend server
- [ ] Define and implement API endpoint for receiving occupancy data
- [ ] API endpoint testing with mock payloads
- [ ] Implement retry logic + reconnect watchdog for WiFi dropouts

---

### Week 4 — Dashboard & System Integration

> **Goal:** Full end-to-end system working from sensor to browser.

- [ ] Build web dashboard UI (per-slot live status map)
- [ ] Display total occupancy percentage on dashboard
- [ ] Implement WebSocket / SSE for push-based live updates
- [ ] End-to-end integration testing (sensor → controller → backend → browser)
- [ ] Edge case handling (sensor dropout, WiFi loss, rapid state changes)
- [ ] Final hardware assembly

---

### Week 5 — Demo Prep & Documentation

> **Goal:** System is polished, documented, and ready to present.

- [ ] Full system demo dry run
- [ ] Write technical report
- [ ] Record demo video
- [ ] Finalize project Wiki

# 8. Appendices & References

## 8.1 Source Code Repository: 
**Github Repo:** [Smart-Parking-Monitoring-System](https://github.com/MohamedOmarSabry/Smart-Parking-Monitoring-System)
## 8.2 References: 
Links to datasheets, tutorials, academic papers, and course materials used during development.
