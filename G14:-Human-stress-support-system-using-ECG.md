# Project Title: Human stress support system using ECG

| Name  | GitHub |
| ------------- | ------------- |
| Ismaiel Sabet| [IsmaielSemo](https://github.com/IsmaielSemo) |
| Islam Abdeen| [Islamauc](https://github.com/Islamauc) |
| Shaza Ali | [ShazaAli](https://github.com/ShazaAli) |

**Github Repo:** https://github.com/

## 1. The Proposal

### Abstract / Elevator Pitch
Stress is one of the most pervasive yet invisible health challenges in academic and professional environments. Unlike physical injuries, psychological stress leaves no visible mark — it silently degrades cognitive performance, decision-making, and well-being, often going unrecognized until its effects have already taken hold.

This project addresses that gap by developing a low-cost, real-time wearable stress detection system built around bioelectrical heart signals. The system continuously acquires a single-lead ECG signal through an **AD8232 analog front-end** connected to surface electrodes, and feeds it into an **STM32L432KC microcontroller** for onboard processing. R-peaks are detected from the raw signal using an adaptive threshold algorithm, from which RR-intervals are extracted and mapped to a continuous stress score — personalized to each user through a 60-second baseline calibration performed at startup.

When sustained elevated stress is detected, the device transitions into an active biofeedback mode, triggering a **PWM-driven "Breathing Guide" LED** that pulses in a calming rhythm to guide the user through a structured breathing exercise. Simultaneously, live stress metrics and heart data are streamed wirelessly via a **BLE module** to a companion Smartphone Application, enabling real-time visualization and long-term trend analytics. All signal processing runs entirely onboard the microcontroller, keeping the system self-contained, responsive, and power-efficient.

---

### Project Objectives & Scope

#### **Minimum Viable Product (MVP):**
* **Acquisition:** Capture clean, continuous single-lead ECG signals from the AD8232 sensor at a sampling rate of **256 Hz** using the STM32's ADC peripheral with **DMA transfer**, ensuring uninterrupted data flow without CPU blocking.
* **Processing:** Implement a robust R-peak detection algorithm operating on the raw ADC stream, computing precise RR-intervals with millisecond-level accuracy for reliable stress estimation.
* **Calibration:** Execute an automated 60-second personal baseline calibration on device startup, establishing an individualized reference that makes stress scoring adaptive to each user's physiology.
* **Biofeedback:** Activate a PWM-based "Breathing Guide" LED pattern whenever the stress score remains elevated beyond a defined threshold, providing a passive, non-intrusive relaxation prompt.
* **Connectivity:** Stream real-time stress scores and heart rate data over Bluetooth Low Energy (BLE) to a dedicated smartphone dashboard for live monitoring.

#### **Stretch Goals:**
* **Cloud Integration:** Automatically forward session data from the smartphone application to a cloud database (**Firebase**), enabling persistent storage and access by third-party health applications.
* **Advanced UI:** Implement a detailed "Stress History" view within the mobile app, presenting trend graphs and session summaries over time.
* **Emergency Mode:** Issue push notification alerts to the user or a designated contact when critically elevated stress is detected and sustained beyond a configurable duration.

---

# 2. System Architecture

## 2.1 High-Level Block Diagram:

<img width="1454" height="712" alt="image" src="https://github.com/user-attachments/assets/dad82d8b-0c7f-41ef-8630-50c61c35fde6" />## Subsystem ### 2.2 ## 2.2 Subsystem Breakdown
1.  **ECG Acquisition Subsystem:** The AD8232 analog front-end interfaces with surface electrodes to capture cardiac biopotentials. The signal is routed to the STM32's ADC (PA0) and sampled at 256 Hz using DMA-based transfer to a circular buffer, ensuring zero sample loss while freeing the CPU for analysis.
2.  **Signal Processing Subsystem:** Consumes the raw ADC buffer in real-time. An adaptive threshold algorithm scans the stream to identify R-peaks. The time between peaks (RR-intervals) is computed with millisecond precision to derive a normalized stress score relative to the startup baseline.
3.  **Biofeedback and Output Subsystem:** Governs device behavior via a three-state state machine: **CALIBRATING, MONITORING, and ALERT**. In the ALERT state, a PWM timer drives the "Breathing Guide" LED in a slow, rhythmic fading pattern to pace the user's breathing.
4.  **Wireless & Cloud Subsystem:** Processed data is serialized and transmitted via UART (PA2) to an HM-10 BLE module. A companion Smartphone Application renders a live dashboard and forwards data to a Firebase cloud database via the phone’s internet connection for persistent logging.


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

## 7. Project Management

### 7.1 Division of Labor

| Team Member | Primary Responsibility |
| :--- | :--- |
| **Ismaiel Sabet** | ECG acquisition subsystem — Hardware wiring, ADC DMA configuration, Signal validation, and Power Regulation. |
| **Islam Abdeen** | Signal processing subsystem — R-peak detection algorithm, RR-interval extraction, Baseline calibration logic, and Stress scoring. |
| **Shaza Ali** | Communication & Feedback — Bluetooth integration, and PWM Breathing Guide logic. |

### 7.2 Timeline

| Week | Planned Tasks | Owner |
| :--- | :--- | :--- |
| **1** | Configure ADC DMA, verify raw ECG signal, and set up project repository. | Ismaiel |
| **2** | Implement R-peak detection and validate heartbeat interval extraction. | Islam |
| **3** | **Milestone:** Working "Live Heart Rate" demo and baseline calibration logic. | Islam |
| **4** | Integrate Bluetooth streaming and develop the PWM "Breathing" LED logic. | Shaza |
| **5** | Final demo: Complete system from Electrodes to Cloud Database. | All |

# 8. Appendices & References

## 8.1 Source Code Repository:
Link to your GitHub/GitLab repo.

## 8.2 References:
Links to datasheets, tutorials, academic papers, and course materials used during development.