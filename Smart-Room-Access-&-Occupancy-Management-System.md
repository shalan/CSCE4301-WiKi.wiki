# Project Title: Smart Room Access & Occupancy Management System

| Name  | GitHub |
| ------------- | ------------- |
| Hadi Hesham | [HadiHesham](https://github.com/HadiHesham) |
| Marwan Abudaif | [GH_UID2](https://github.com/UID2) |
| Yousef Sayed | [yousefsebaie](https://github.com/yousefsebaie) |

**Github Repo:** https://github.com/HadiHesham/mart-Room-Access-Occupancy-Management-System.git

# 1. The Proposal

## Abstract / Elevator Pitch:

Managing room occupancy is a critical challenge in public buildings, university labs, server rooms, and retail stores. Exceeding a room's safe capacity poses fire safety risks, while running HVAC and lighting in empty or under-occupied rooms wastes energy. Currently, most facilities either rely on manual head-counts — which are impractical and inaccurate — or use simple PIR motion detectors, which can only sense movement and cannot distinguish between a person entering and a person exiting. This makes accurate, real-time occupancy counting impossible with existing low-cost solutions.

We propose a **Smart Room Access & Occupancy Management System** built around a Nucleo STM32 (or Tiva C) running FreeRTOS. Two HC-SR04 ultrasonic sensors are mounted at a doorway, spaced 15–20 cm apart. By detecting which sensor is triggered first, the system determines the direction of movement — an entry increments the count, an exit decrements it. A direction-detection state machine handles edge cases such as a person stopping midway, turning around, or two people passing in quick succession.

The system supports five operating modes: **OPEN** (normal operation), **WARNING** (approaching capacity), **FULL** (capacity reached — buzzer alarm), **LOCKED** (after-hours intrusion detection), and **EMERGENCY** (evacuation — count resets, alarms activate). Real-time occupancy data, mode status, and event history are displayed on a 16×2 LCD and logged over UART to a PC terminal, providing a timestamped access log suitable for security auditing and occupancy analytics.

## Project Objectives & Scope:

### Minimum Viable Product (MVP):
- Accurate bidirectional counting using two ultrasonic sensors with direction-detection state machine
- Real-time occupancy count displayed on a 16×2 LCD
- Three-zone LED alerting: Green (OPEN), Yellow (WARNING at 70% capacity), Red (FULL at 100%)
- Buzzer alarm when room reaches full capacity
- Configurable maximum capacity via push button
- FreeRTOS-based multitasking with at least 5 concurrent tasks
- UART logging of entry/exit events with timestamps to a PC terminal

### Stretch Goals:
- LOCKED mode for after-hours intrusion detection with dedicated alarm pattern
- EMERGENCY evacuation mode with count reset and rapid alert
- Mute/unmute option for buzzer during testing
- Manual count correction via button combo for drift recovery
- Summary statistics (total entries today, peak occupancy) displayed on LCD

# 2. System Architecture

## 2.1 High-Level Block Diagram:

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │                        POWER SUPPLY (USB / 5V)                      │
 └──────────────────────────┬───────────────────────────────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
         ▼                  ▼                  ▼
 ┌──────────────┐  ┌──────────────┐   ┌──────────────────────┐
 │  HC-SR04 #1  │  │  HC-SR04 #2  │   │    3 Push Buttons    │
 │   (Outer)    │  │   (Inner)    │   │ Mode / Config / Emrg │
 │  Trig + Echo │  │  Trig + Echo │   │      GPIO Input      │
 └──────┬───────┘  └──────┬───────┘   └──────────┬───────────┘
        │                 │                       │
        │   GPIO (Trig)   │   GPIO (Trig)         │   GPIO (IRQ)
        │   GPIO (Echo)   │   GPIO (Echo)         │
        │                 │                       │
 ┌──────▼─────────────────▼───────────────────────▼──────────────────┐
 │                                                                    │
 │                  NUCLEO STM32 / TIVA C                             │
 │                     (FreeRTOS)                                     │
 │                                                                    │
 │  ┌────────────────────┐    ┌─────────────────────────┐            │
 │  │  Sensor Scan Task  │───▶│ Direction Detection Task│            │
 │  │  (Priority: 5)     │    │ (State Machine)         │            │
 │  │  Reads both sensors│    │ (Priority: 4)           │            │
 │  └────────────────────┘    └──────┬──────────┬───────┘            │
 │         ▲                         │          │                     │
 │         │ Binary                  │          │                     │
 │         │ Semaphore               │          │ Task                │
 │         │ (firing                 │          │ Notification        │
 │         │  coordination)          │          │                     │
 │         │                         │          ▼                     │
 │  ┌──────┴──────────┐     ┌───────▼────┐  ┌──────────────┐        │
 │  │ Button/Config   │     │ Alert Task │  │ Display Task │        │
 │  │    Task         │     │(Priority:3)│  │ (Priority: 2)│        │
 │  │ (Priority: 1)   │     └────────────┘  └──────────────┘        │
 │  └─────────────────┘            │               │                  │
 │                                 │               │                  │
 │                    ┌────────────▼───┐           │                  │
 │                    │ UART Log Task  │           │                  │
 │                    │ (Priority: 1)  │           │                  │
 │                    └────────────────┘           │                  │
 │                                                                    │
 └───────────┬──────────────┬──────────────┬──────┼──────────────────┘
             │              │              │      │
             ▼              ▼              ▼      ▼
      ┌────────────┐ ┌───────────┐ ┌────────┐ ┌──────────────┐
      │  3 LEDs    │ │  Buzzer   │ │  UART  │ │  16×2 LCD    │
      │  (R/Y/G)   │ │           │ │  to PC │ │  (I2C)       │
      │  GPIO Out  │ │  GPIO Out │ │  TX/RX │ │  SDA/SCL     │
      └────────────┘ └───────────┘ └────────┘ └──────────────┘
```

### Inter-Task Communication Map:

```
Sensor Scan Task ──[xSensorQueue]──▶ Direction Detection Task
                                          │
                                          ├──[xCountMutex]──▶ Alert Task
                                          │
                                          ├──[Task Notification]──▶ Display Task
                                          │
                                          └──[xLogQueue]──▶ UART Logging Task

Button/Config Task ──[Event Group: Mode Flags]──▶ Alert Task
                   ──[xConfigMutex]──▶ Direction Detection Task
```

## Subsystem Breakdown:
A brief text description of how the major modules (e.g., motor control, user interface, wireless communication) interact.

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

## 7.1 Division of Labor:

| Team Member | Primary Responsibilities |
| ----------- | ----------------------- |
| Member 1 | Hardware integration: sensor mounting, wiring, LCD and buzzer interfacing. Sensor Scan Task and Direction Detection Task firmware development. System testing and calibration. |
| Member 2 | Alert Task and Display Task firmware development. Operating mode logic (OPEN/WARNING/FULL/LOCKED/EMERGENCY). LED and buzzer control patterns. Integration testing. |
| Member 3 | UART Logging Task and Button/Config Task firmware development. PC-side log viewer. Wiki documentation, presentation slides, and demo preparation. |

*Note: All team members share responsibility for system-level debugging, final integration, and the demo presentation.*

## 7.2 Timeline:

| Date | Milestone | Deliverable |
| ---- | --------- | ----------- |
| Tue, Apr 14 | Team Formation | Team registration submitted |
| Wed, Apr 15 | Proposal Presentation | In-class 7-minute presentation with 5–10 slides |
| Thu, Apr 16 – Sun, Apr 19 | Hardware Setup | Both sensors mounted and tested individually. LCD and buzzer wired and verified. |
| Mon, Apr 20 | Checkpoint A: Wiki Setup | Wiki page live with approved proposal, block diagram, and component list |
| Mon, Apr 20 – Mon, Apr 28 | Core Firmware Development | FreeRTOS tasks implemented: Sensor Scan, Direction Detection (state machine), Display, Alert. Direction detection tested and edge cases resolved. |
| Wed, Apr 29 | Progress Presentation & Demo | Live demo of direction detection working with count displayed on LCD |
| Thu, Apr 30 – Tue, May 5 | System Integration | All 6 tasks integrated. UART logging operational. All 5 modes implemented and tested. Full system stress-testing. |
| Wed, May 6 | Checkpoint B: Integration Update | Wiki updated with integration status, testing evidence, and remaining issues |
| Thu, May 7 – Tue, May 12 | Final Polish | Bug fixes, edge case handling, demo rehearsal, final wiki documentation, code cleanup |
| Wed, May 13 | Final Demo & Presentation | Final 10–12 minute presentation, live demo, completed wiki, final code submitted |

# 8. Appendices & References

## 8.1 Source Code Repository:
Link to your GitHub/GitLab repo.

## 8.2 References:
Links to datasheets, tutorials, academic papers, and course materials used during development.