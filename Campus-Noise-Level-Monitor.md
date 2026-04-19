# Project Title: Campus Noise Level Monitor
 
| Name | GitHub |
| ------------- | ------------- |
| Mohab Bahnassy | 900212050 |
| Kirollos Zikry | 900213037 |
| Farida Said | 900221087 |
 
**Course:** CSCE 4301 - Embedded Systems
**Semester:** Spring 2026
**Primary contact:** Mohab Bahnassy - mohabbahnassy@aucegypt.edu
 
---
 
# 1. The Proposal
 
## Abstract / Elevator Pitch
 
The Campus Noise Level Monitor is a TM4C123-based embedded system that continuously samples ambient sound in a room, classifies it into one of three states (QUIET, WARN, ALARM), and responds with coordinated visual, audio, and display feedback. Sound is captured via an I2C MEMS microphone module, which provides higher accuracy and noise immunity compared to analog microphone modules. A push-button allows occupants to cycle through threshold presets suited to different room types (Library, Study Room, Lab), while a UART interface lets facility staff log data and fine-tune thresholds from a connected PC terminal.
 
The system is designed to encourage awareness of noise levels in shared academic spaces. By providing real-time feedback through LEDs, a buzzer, and an LCD display, it gives occupants immediate, unambiguous signals without requiring any interaction with a remote system. Facility staff can monitor and adjust the system through a wired serial connection to a PC, making the monitoring workflow straightforward and reliable without depending on wireless infrastructure.
 
Noise thresholds are set through a combination of factory defaults embedded in firmware and runtime UART commands. Initial threshold values are determined empirically during calibration by measuring I2C microphone output in each target room type under known quiet, moderate, and loud conditions. Staff can then fine-tune these values at any time by issuing `SET THR` commands over the UART link without reflashing the device.
 
## Project Objectives & Scope
 
Minimum Viable Product (MVP):
 
- Digital sound sampling at 10 Hz via I2C MEMS microphone
- Three-state classification system: QUIET, WARN, ALARM
- 16x2 LCD display showing live noise index and active preset name
- Red and green LED indicators and a passive buzzer with distinct patterns per state
- Push-button preset cycling: Library (quietest), Study Room, Lab (loudest)
- UART logging of every sample to a PC terminal at 115200 baud
- UART runtime threshold override commands (`SET THR WARN <n>` / `SET THR ALARM <n>`)
Stretch Goals:
 
- Persistent threshold storage in EEPROM so settings survive power cycles
- Timestamped UART log entries using a software RTC seeded at startup via UART
- CSV export mode for UART log output for easier import into spreadsheet tools
---
 
# 2. System Architecture
 
## 2.1 High-Level Block Diagram
<img width="900" height="900" alt="diagram(1)" src="https://github.com/user-attachments/assets/01a5b348-1ca3-4dc1-9eec-c5f7e47998d6" />

 
 
## Subsystem Breakdown
 
The system is organized around the TM4C123 LaunchPad as the central processing unit. The I2C MEMS microphone module connects over I2C and delivers digital audio amplitude readings on demand. A SysTick interrupt fires every 100 ms to trigger a microphone read, apply an 8-sample moving-average filter, and evaluate the result against the currently active threshold preset.
 
The classification result drives three output subsystems: the GPIO-controlled red and green on-board LEDs, the passive buzzer on PB6, and the 16x2 LCD connected over a second I2C bus. A push-button on PE0 is polled with software debounce to allow the user to cycle through the three built-in presets.
 
The UART0 peripheral serves dual purposes. It transmits a log entry for every sample to a PC terminal connected over USB. It also receives incoming text commands, which are parsed by a lightweight command handler to allow runtime threshold adjustment. This wired serial link to a PC is the primary interface for facility staff who need to monitor noise data or reconfigure thresholds. No wireless communication or mobile interface is used; staff interact with the system by connecting a laptop or desktop PC running a terminal emulator to the USB port of the LaunchPad.
 
---
 
# 3. Hardware Design
 
## Component Selection
 
The I2C MEMS microphone was selected over a traditional analog microphone module. MEMS microphones offer better sensitivity consistency, lower susceptibility to DC offset drift, and a digital I2C output that eliminates the need for ADC calibration of an analog signal. The module delivers amplitude data directly over I2C, simplifying the signal path.
 
All other components were chosen for availability in the CSCE workshop or from local suppliers, and for compatibility with the 3.3 V GPIO levels of the TM4C123.
 
## Schematics & Wiring
 
Circuit diagrams, pinout tables, and breadboard layouts.
 
## Bill of Materials (BOM)
 
| Component | Role | Interface | Source | Image |
|---|---|---|---|---|
| TM4C123 LaunchPad | Main MCU | — | CSCE workshop | <img width="203" height="248" alt="image" src="https://github.com/user-attachments/assets/725b2bb9-d85e-4269-b9e3-c77dc6ca169a" /> |
| I2C MEMS Microphone | Digital sound input | I2C / PB2-PB3 | RAM Electronics | <img width="248" height="203" alt="images" src="https://github.com/user-attachments/assets/9857cb4b-6650-4253-9b56-1dc081cd5454" />|
| LCD 16x2 with I2C backpack | Live noise display | I2C / PB2-PB3 | RAM / Makers Electronics | <img width="230" height="219" alt="image" src="https://github.com/user-attachments/assets/44cd74f0-87ba-4862-8b82-af7ff2ab018b" /> |
| Passive buzzer | Audio alert | GPIO / PB6 | CSCE workshop | <img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/fdd10dc0-75aa-4168-a10a-533b8725e8f1" /> |
| Push-button | Preset cycling | GPIO / PE0 | CSCE workshop |<img width="225" height="225" alt="tactile-push-button-switch-6x6x5-pack-of-10-800x800-1" src="https://github.com/user-attachments/assets/90b313a9-ed3d-4b5c-acf0-a66a32af09bc" />|
| Red LED (PF1, on-board) | WARN/ALARM indicator | GPIO | On-board | <img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/05179c7c-2b28-4963-be72-f936785fd27f" /> |
| Green LED (PF3, on-board) | QUIET indicator | GPIO | On-board | <img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/7c4f21a1-c797-4c69-a5ad-78b0e5e84912" /> |
| USB cable | Power + UART | UART0 / PA0-PA1 | On hand | <img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/c27d01ec-80c8-44cc-97fc-39bb317089ff" /> |
 
## Power Budget
 
Calculations ensuring your power supply can handle the peak current draw of all components combined.
 
---
 
# 4. Software Implementation
 
## 4.1 Software Architecture
 
The firmware uses a bare-metal superloop with interrupt-driven sampling. The SysTick interrupt fires every 100 ms and sets a flag. The main loop polls this flag, reads one amplitude sample from the I2C MEMS microphone, updates the moving-average filter buffer, evaluates state transitions, and updates all outputs (LEDs, buzzer, LCD, UART log). UART reception is handled by an interrupt that appends incoming characters to a ring buffer; the main loop drains this buffer and invokes the command parser when a newline is received.
 
## 4.2 Flowcharts & State Machines
 
![noise_monitor_state_machine](https://github.com/user-attachments/assets/b6b48a8c-7add-4cbe-8b23-2e0eb167f4d5)
 
## 4.3 Key Algorithms
 
**Moving-average filter:** An 8-sample circular buffer holds the most recent readings from the I2C microphone. The filtered value is the integer average of these 8 samples. This smooths transient spikes and prevents single-noise events from causing immediate state transitions.
 
**Threshold calibration procedure:** At initial deployment, the system is placed in each target room type (Library, Study Room, Lab). A technician observes the raw UART-logged sample values under known quiet and known loud conditions. The WARN and ALARM thresholds for each preset are then set empirically using `SET THR` UART commands to values that fall between the observed quiet-condition readings and the observed loud-condition readings. Once validated, these values are compiled into the firmware as defaults.
 
**Hysteresis timers:** Two counters track consecutive samples above the ALARM threshold (must reach 50 samples, i.e., 5 s at 10 Hz, before ALARM is declared) and consecutive samples below the WARN threshold after ALARM (must reach 30 samples, i.e., 3 s, before returning to QUIET). This prevents rapid state oscillation in borderline noise conditions.
 
**UART command parser:** The parser is a simple token splitter operating on the received line. It recognizes the prefix `SET THR WARN` and `SET THR ALARM` followed by an integer, validates the integer range, and updates the active preset thresholds in RAM. It responds with `OK` or `ERR` over UART.
 
## 4.4 Development Environment
 
- IDE: Keil uVision 5
- Toolchain: ARM MDK (armcc)
- TivaWare peripheral driver library for I2C, UART, GPIO, and SysTick initialization
- Terminal emulator for UART testing: PuTTY
---
 
# 5. Testing, Validation & Debugging
 
## 5.1 Unit Testing
 
How individual hardware components and software functions were tested in isolation.
 
## 5.2 Integration Testing
 
How the system was tested as a whole.
 
## 5.3 Challenges & Solutions
 
A log of major bugs, hardware failures, or design flaws you encountered, and the engineering steps you took to solve them.
 
---
 
# 6. Results & Demonstration
 
## 6.1 Final Prototype
 
High-quality photos of the completed build.
 
## 6.2 Video Demonstration
 
A link to a short video showing the system working in real-time under various conditions.
 
## 6.3 Performance Metrics
 
Data showing how well the project met its initial objectives (e.g., "Response time was measured at 12ms, well within our 50ms goal").
 
---
 
# 7. Project Management
 
## 7.1 Division of Labor
 
A clear breakdown of who worked on what (professors usually require this to grade individual contributions).
 
## 7.2 Timeline
 
A Gantt chart or milestone list showing the planned schedule versus the actual completion dates.
 
---
 
# 8. Appendices & References
 
## 8.1 Source Code Repository
 
Link to your GitHub/GitLab repo.
 
## 8.2 Functional Requirements
 
| ID | Requirement |
|---|---|
| FR-1 | Sample ambient sound at >= 10 Hz (SysTick 100 ms interval) via I2C MEMS microphone |
| FR-2 | Apply 8-sample moving-average filter before threshold comparison |
| FR-3 | Maintain QUIET / WARN / ALARM states with defined transitions |
| FR-4 | Drive green LED in QUIET; red LED + short beep in WARN; blinking LED + sustained buzzer in ALARM |
| FR-5 | Display noise index and preset name on LCD |
| FR-6 | Escalate to ALARM only after >= 5 s sustained above alarm threshold |
| FR-7 | Return to QUIET after >= 3 s calm following ALARM |
| FR-8 | Cycle three presets on button press (Library / Study Room / Lab) |
| FR-9 | Accept SET THR UART commands to override thresholds at runtime |
| FR-10 | Transmit UART log entry for every sample |
 
## 8.3 Peripherals Used
 
| Peripheral | Purpose |
|---|---|
| I2C1 (PB2/PB3) | I2C MEMS microphone (digital sound input) and LCD 16x2 (shared bus, separate addresses) |
| SysTick | 100 ms periodic sampling interrupt |
| GPIO in (PE0) | Push-button with software debounce |
| GPIO out (PF1, PF3, PB6) | Red/green LEDs + passive buzzer |
| UART0 (PA0/PA1) | 115200 baud logging + command input from PC |
 
## 8.4 Status Log
 
> **Apr 15, 2026** — Wiki updated with approved project. Presentation: https://docs.google.com/presentation/d/1Bp51xtSQBhGDpbUQz03P9EboGRE0YMuLird6C0a72dQ/edit?usp=sharing

## 8.5 References
 
Links to datasheets, tutorials, academic papers, and course materials used during development.
 