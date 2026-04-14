# Project Title: Human stress support system using ECG

| Name  | GitHub |
| ------------- | ------------- |
| Ismaiel Sabet| [IsmaielSemo](https://github.com/IsmaielSemo) |
| Islam Abdeen| [Islamauc](https://github.com/Islamauc) |
| Shaza Ali | [ShazaAli](https://github.com/ShazaAli) |

**Github Repo:** https://github.com/

# 1. The Proposal

## Abstract / Elevator Pitch
Stress is one of the most pervasive health challenges in academic and professional environments, yet it remains invisible to the surrounding system. Most people only recognize they are stressed after the fact — when performance has already degraded or physical symptoms appear. 

This project builds a low-cost wearable embedded system that continuously monitors the user's heart activity via an **AD8232 ECG sensor** and detects stress in real-time. The system acquires a raw ECG signal, extracts **RR-intervals** through R-peak detection, and derives a continuous stress score relative to the user's personal baseline. When sustained elevated stress is detected, a "Breathing Guide" is triggered on the device to assist the user in relaxation. 

All signal processing runs onboard the **STM32L432KC** microcontroller. A Bluetooth module streams the live stress score and heart data to a **Smartphone Application** for real-time visualization and long-term storage in a **Cloud Database**.

## Project Objectives & Scope

**Minimum Viable Product (MVP):**
* **Acquisition:** Capture clean single-lead ECG signals from the AD8232 at 256Hz via STM32 ADC DMA.
* **Processing:** Detect R-peaks reliably from the raw signal and compute RR-intervals with millisecond accuracy.
* **Calibration:** Perform a 60-second baseline calibration on startup to personalize the stress threshold.
* **Biofeedback:** Trigger a "Breathing Guide" LED pattern (PWM-based fading) when the stress score remains elevated.
* **Connectivity:** Stream data over Bluetooth (BLE) to a dedicated Smartphone dashboard.

**Stretch Goals:**
* **Cloud Integration:** Automatically log session data to a Cloud Database for external application use.
* **Advanced UI:** Implement a detailed "Stress History" graph within the mobile app.
* **Emergency Mode:** Send a push notification alert if critical stress is detected for a sustained duration.

# 2. System Architecture

## 2.1 High-Level Block Diagram:

<img width="1454" height="729" alt="image" src="https://github.com/user-attachments/assets/b3865331-8918-4d20-a765-1424b4279145" />
## Subsystem Breakdown:

**1. ECG Acquisition Subsystem (Ismaiel Sabet)**
The AD8232 analog front-end connects to surface electrodes to capture biopotential signals. The STM32 samples this signal at 256Hz using ADC with DMA transfer, ensuring continuous sampling without blocking the main processing loop. This feeds raw values into a circular buffer for analysis.

**2. Signal Processing Subsystem (Islam Abdeen)**
Running entirely on the STM32, this subsystem consumes the raw ADC buffer and performs R-peak detection using an adaptive threshold algorithm. It computes the time between peaks (RR-intervals) and maps this variability to a 0–100 stress score relative to the personal baseline established during calibration.

**3. Biofeedback and Output Subsystem (Shaza Ali)**
This subsystem manages user interaction. It runs a state machine (CALIBRATING, MONITORING, ALERT). In the ALERT state, it drives a "Breathing Guide" LED using PWM to provide a visual rhythm for the user to follow.

**4. Wireless & Cloud Subsystem (Team)**
The STM32 transmits data to an HM-10 BLE module over UART. A Smartphone Application receives this data for live visualization. To ensure the data can be used later by other applications, it is forwarded to an external Cloud Database (Firebase) via the phone's internet connection.
# 3. Hardware Design

## Component Selection:

## Schematics & Wiring:
Circuit diagrams, pinout tables, and breadboard layouts.

## Bill of Materials (BOM):
A table listing component names, part numbers, quantities, costs, and links to datasheets.

## Power Budget:
Calculations ensuring your power supply can handle the peak current draw of all components combined.

# 4. Software Implementation

## 4.1 Software Architecture:
Description of the firmware design (e.g., Bare-metal Superloop, Interrupt-driven, or RTOS).

## 4.2 Flowcharts & State Machines:
Visual diagrams mapping out the core logic, state transitions, and interrupt service routines (ISRs).

## 4.3 Key Algorithms:
Explanations of any complex logic used (e.g., PID control loops, digital filtering, sensor fusion).

## 4.4 Development Environment:
Compilers, IDEs, and toolchains used (e.g., Keil, PlatformIO, STM32CubeIDE).

# 5. Testing, Validation & Debugging

## 5.1 Unit Testing:
How individual hardware components and software functions were tested in isolation.

## 5.2 Integration Testing:
How the system was tested as a whole.

## 5.3 Challenges & Solutions:
A log of major bugs, hardware failures, or design flaws you encountered, and the engineering steps you took to solve them.

# 6. Results & Demonstration

## 6.1 Final Prototype:
High-quality photos of the completed build.

## 6.2 Video Demonstration:
A link to a short video showing the system working in real-time under various conditions.

## 6.3 Performance Metrics:
Data showing how well the project met its initial objectives (e.g., "Response time was measured at 12ms, well within our 50ms goal").

# 7. Project Management

### 7.1 Division of Labor

| Team Member | Primary Responsibility |
|---|---|
| **Ismaiel Sabet** | ECG acquisition subsystem — Hardware wiring, ADC DMA configuration, Signal validation, and Power Regulation. |
| **Islam Abdeen** | Signal processing subsystem — R-peak detection algorithm, RR-interval extraction, Baseline calibration logic, and Stress scoring. |
| **Shaza Ali** | Communication & Feedback — Bluetooth integration, Smartphone App development, and PWM Breathing Guide logic. |

### 7.2 Timeline

| Week | Planned Tasks | Owner |
|---|---|---|
| 1 | Configure ADC DMA, verify raw ECG signal, and set up project repository. | Ismaiel |
| 2 | Implement R-peak detection and validate heartbeat interval extraction. | Islam |
| 3 | **Milestone:** Working "Live Heart Rate" demo and baseline calibration logic. | Islam |
| 4 | Integrate Bluetooth streaming and develop the PWM "Breathing" LED logic. | Shaza |
| 5 | Smartphone App UI development and full end-to-end system testing. | All |
| 6 | Final demo: Complete system from Electrodes to Cloud Database. | All |

# 8. Appendices & References

## 8.1 Source Code Repository:
Link to your GitHub/GitLab repo.

## 8.2 References:
Links to datasheets, tutorials, academic papers, and course materials used during development.