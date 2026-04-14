# Project Title: RFID-Based Workshop Asset Borrowing and Return System

| Name | GitHub |
|-------------|-------------|
| Ramy Shehata | [GM-Sniper](https://github.com/GM-Sniper) |
| Seif Elansary | [MrSykoPath](https://github.com/MrSykoPath) |
| Mohamed Mansour | [Hamdy1337](https://github.com/Hamdy1337) |

*Github Repo:* https://github.com/Hamdy1337/RFID-Inventory-Loan-System

# 1. The Proposal

## Abstract / Elevator Pitch:
The RFID-Based Workshop Asset Borrowing and Return System is a smart embedded checkout station designed for the CSCE workshop to track shared equipment such as development boards, cables, sensors, adapters, and tools. Instead of relying on a manual borrowing process, the system uses RFID-based identification for both users and items, records borrowing and return events, manages loan duration and due dates, and tracks item availability in real time. :contentReference[oaicite:0]{index=0}

The project was proposed to solve common workshop management problems including missing items, unclear borrower responsibility, informal checkout procedures, and difficulty monitoring overdue returns. By linking each item to a specific borrower and maintaining a structured transaction log, the system improves accountability, organization, and visibility over workshop assets. :contentReference[oaicite:1]{index=1}

The system is intended as a practical embedded solution rather than a full enterprise inventory platform. Its focus is on reliable identification, straightforward user interaction, and local loan-state management. The result is a realistic and useful embedded systems project that demonstrates hardware-software integration in a real workshop setting. :contentReference[oaicite:2]{index=2}

## Project Objectives & Scope:
### Minimum Viable Product (MVP)
- Identify registered users through RFID cards or RFID tags.
- Identify workshop assets through RFID-tagged items.
- Support item checkout and return workflows.
- Record borrower ID, item ID, checkout time, return time, and due date.
- Track item status as available, borrowed, or overdue.
- Display transaction feedback locally on the embedded system.
- Send transaction information over UART for debugging and monitoring.
- Reject invalid or unavailable item checkouts.

### Stretch Goals
- Add PIN-based secondary user verification.
- Add a small LCD/OLED dashboard for user prompts and status display.
- Add buzzer or LED alerts for invalid actions and overdue warnings.
- Add wireless notification or dashboard support.
- Store logs in non-volatile memory or export them to a host PC.
- Add workshop staff/admin mode for inventory management and manual overrides.

# 2. System Architecture
## Schematics & Wiring:
The hardware design centers on the STM32 Nucleo board connected to an RFID reader through a suitable communication interface such as SPI or UART, depending on the chosen reader module. The RFID reader is used to scan both user IDs and asset tags, while the display and keypad or buttons provide a local user interface for interaction and confirmation. A UART connection is also used for debugging and monitoring via TeraTerm.

## Preliminary Components
<img width="1404" height="650" alt="image" src="https://github.com/user-attachments/assets/21477354-8445-4d18-a5b3-96767edcde35" />

## High Level Architectural Diagram

```mermaid
flowchart LR
    USER[Student RFID Card]
    ITEM[Workshop Item RFID Tag]

    RFID[MFRC522 RFID Reader]
    KP[4x4 Keypad]
    RTC[DS3231 RTC]
    BUZ[Buzzer]
    LEDS[2-3 Status LEDs]
    LCD[16x2 LCD Display]
    LOG[Flash / Optional microSD]

    ESP[ESP32 Microcontroller<br/>MAIN CONTROL UNIT<br/>RTOS-BASED SYSTEM CORE]

    USER --> RFID
    ITEM --> RFID

    RFID -- "SPI Interface" --> ESP
    KP -- "GPIO Input Lines" --> ESP
    RTC -- "I2C Interface" --> ESP
    BUZ -- "PWM / GPIO Output" --> ESP
    LEDS -- "GPIO Output" --> ESP
    LCD -- "Parallel GPIO or I2C" --> ESP
    LOG -- "Internal Storage / SPI" --> ESP
```
# 3. Hardware Design

## Component Selection:

## Schematics & Wiring:

Circuit diagrams, pinout tables, and breadboard layouts.

## Bill of Materials (BOM):

A table listing component names, part numbers, quantities, costs, and links to datasheets.

## Power Budget:

Calculations ensuring your power supply can handle the peak current draw of all components combined.

---
# 4. Software Implementation

## 4.1 Software Architecture:

Description of the firmware design (e.g., Bare-metal Superloop, Interrupt-driven, or RTOS).

## 4.2 Flowcharts & State Machines:

Visual diagrams mapping out the core logic, state transitions, and interrupt service routines (ISRs).

## 4.3 Key Algorithms:

Explanations of any complex logic used (e.g., PID control loops, digital filtering, sensor fusion).

## 4.4 Development Environment:

Compilers, IDEs, and toolchains used (e.g., Keil, PlatformIO, STM32CubeIDE).

---
# 5. Testing, Validation & Debugging

## 5.1 Unit Testing:

How individual hardware components and software functions were tested in isolation.

## 5.2 Integration Testing:

How the system was tested as a whole.

## 5.3 Challenges & Solutions:

A log of major bugs, hardware failures, or design flaws you encountered, and the engineering steps you took to solve them.

---
# 6. Results & Demonstration

## 6.1 Final Prototype:

High-quality photos of the completed build.

## 6.2 Video Demonstration:

A link to a short video showing the system working in real-time under various conditions.

## 6.3 Performance Metrics:

Data showing how well the project met its initial objectives (e.g., "Response time was measured at 12ms, well within our 50ms goal").

---
# 7. Project Management

## 7.1 Division of Labor:

### Ramy Shehata – Hardware Integration

* Interface the ESP32 with the RFID reader, LCD, RTC, buzzer, and status LEDs
* Build and test the hardware connections
* Prepare the physical prototype layout of the checkout station
* Verify power, communication buses, and signal stability

### Seif ElAnsary – Embedded Firmware / RTOS

* Design and implement the RTOS task structure
* Develop RFID scanning and authentication logic
* Implement borrowing, returning, and item-state management
* Handle due-date tracking and overdue detection using the RTC

### Mohamed Mansour – User Interface and Logging

* Implement LCD menus and keypad/button interaction
* Handle borrow/return workflow and user prompts
* Implement transaction logging and active-loan tracking
* Support system integration, debugging, and demo preparation

**Shared Responsibility**

* All team members will contribute to integration, testing, debugging, documentation, and final presentation preparation.

## 7.2 Timeline:

The project timeline is organized around the official course milestones, but the actual development work is divided into four implementation weeks.

### Week 1 — Initial Setup and Core Subsystems

**April 19, 2026 – April 25, 2026**

* finalize hardware selection and wiring plan
* set up the ESP32 development environment
* connect and test the RFID reader
* connect and test the LCD display
* connect and test the keypad or push buttons
* connect and test the RTC module
* define the RTOS task structure
* implement basic menu flow and screen navigation
* update the wiki page with the approved proposal material

### Week 2 — Minimal Working Prototype for Progress Demo

**April 26, 2026 – April 29, 2026**

* integrate RFID scanning with the user interface
* allow the system to read a student tag and an item tag
* implement the basic borrow and return workflow
* show item availability status on the LCD
* implement a simple RTOS-based separation of tasks
* add buzzer and LED feedback for success and error conditions
* prepare a short live demo showing the system working at a basic level

By the end of this week, the system should be able to perform a simple checkout and return operation, even if logging and overdue handling are still incomplete.

### Week 3 — Complete Core Features

**April 30, 2026 – May 6, 2026**

* finalize borrowing and return logic
* add due-date selection and RTC-based timestamping
* implement overdue detection
* add transaction logging
* improve menu flow and user prompts
* handle common error cases such as invalid item, unavailable item, and invalid return
* refine RTOS task interaction between scanning, UI, timing, and logging
* document integration progress on the wiki

### Week 4 — Final Integration, Testing, and Presentation

**May 7, 2026 – May 13, 2026**

* complete final subsystem integration
* perform end-to-end testing of all workflows
* fix bugs and improve system stability
* refine LCD messages and user interaction
* test overdue handling and transaction logs
* finalize prototype layout and presentation readiness
* complete the final wiki updates
* finalize slides and rehearse the demo


```mermaid
gantt
    title RFID Inventory Loan System
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Week 1: Setup & Subsystems
    HW selection & wiring        :a1, 2026-04-19, 2026-04-21
    ESP32 setup                  :a2, 2026-04-19, 2026-04-21
    RFID reader testing          :a3, 2026-04-20, 2026-04-23
    LCD & keypad testing         :a4, 2026-04-20, 2026-04-24
    RTC integration              :a5, 2026-04-21, 2026-04-24
    RTOS task planning           :a6, 2026-04-21, 2026-04-25
    Wiki & proposal material     :a7, 2026-04-19, 2026-04-20

    section Week 2: Working Prototype
    RFID + UI integration        :b1, 2026-04-26, 2026-04-27
    Borrow/return flow           :b2, 2026-04-26, 2026-04-28
    LCD status messages          :b3, 2026-04-26, 2026-04-28
    Buzzer & LED feedback        :b4, 2026-04-27, 2026-04-28
    RTOS task implementation     :b5, 2026-04-26, 2026-04-29
    Demo preparation             :b6, 2026-04-28, 2026-04-29

    section Week 3: Core Features
    Final borrow/return logic    :c1, 2026-04-30, 2026-05-02
    Due-date & RTC timestamping  :c2, 2026-04-30, 2026-05-03
    Overdue detection            :c3, 2026-05-01, 2026-05-04
    Transaction logging          :c4, 2026-05-01, 2026-05-05
    Error handling & UI polish   :c5, 2026-05-02, 2026-05-05
    Wiki integration update      :c6, 2026-05-04, 2026-05-06

    section Week 4: Integration & Polish
    Full subsystem integration   :d1, 2026-05-07, 2026-05-09
    End-to-end testing           :d2, 2026-05-08, 2026-05-11
    Bug fixing & stability       :d3, 2026-05-09, 2026-05-12
    Wiki & documentation         :d4, 2026-05-10, 2026-05-13
    Slides & demo rehearsal      :d5, 2026-05-10, 2026-05-12
