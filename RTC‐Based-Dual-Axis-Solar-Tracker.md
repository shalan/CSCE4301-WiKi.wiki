

| Name | GitHub |
|-------------|-------------|
| Ramy Shehata | [GM-Sniper](https://github.com/GM-Sniper) |
| Seif Elansary | [MrSykoPath](https://github.com/MrSykoPath) |
| Mohamed Mansour | [Hamdy1337](https://github.com/Hamdy1337) |

*Github Repo:* https://github.com/GM-Sniper/RTC-Based-Solar-Tracking

# 1. The Proposal

## Abstract / Elevator Pitch:
The RTC-Based Dual-Axis Solar Tracker is a smart embedded system designed to continuously orient a solar panel toward the sun in both azimuth and elevation directions. Instead of keeping the panel fixed at one angle throughout the day, the system uses time and date information from an RTC module to estimate the sun’s position and adjust the panel accordingly. This improves solar alignment and increases the potential energy captured by the panel over time.

The project was proposed to address a common limitation of fixed solar panels: as the sun moves across the sky, the panel becomes less optimally aligned and solar energy capture decreases. While fixed and single-axis systems are simpler, a dual-axis system can provide better tracking accuracy by following both horizontal and vertical sun movement. This makes the project a stronger study in control, embedded systems, and electromechanical integration.

The system is intended as a practical embedded tracking prototype rather than a large-scale commercial solar platform. Its focus is on reliable RTC-based tracking, motorized panel positioning, and a clean RTOS-based architecture. The result is a realistic and technically strong embedded systems project that demonstrates control, scheduling, hardware-software integration, and future expandability to hybrid or higher-torque designs.

## Project Objectives & Scope:
### Minimum Viable Product (MVP)
- Read time and date from the GPS module.
- Compute target solar orientation in terms of azimuth and elevation.
- Control two servo motors to move the panel along two axes.
- Support RTC-based open-loop solar tracking.
- Use an RTOS-based architecture to separate timing, control, actuation, and UI tasks.
- Demonstrate continuous panel motion according to calculated solar position.
- Add a manual calibration mode.
- Add GPS support for automatic location setup.

### Stretch Goals
- Display tracking status locally on an LCD.
- Add LDR-based correction for a hybrid tracking approach.
- Add logging of panel angle, tracking state, and time.
- Add wireless telemetry or monitoring support.

# 2. System Architecture

## Main Components

### STM32 Nucleuo-L432KC
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/6f9379f5-62b3-4d7d-aced-e06f33766939" />

### DS3231 RTC Module
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/4c92c0d4-156a-4e21-a24e-b7b587497f45" />

### Servo Motor (SG90) — Elevation and Azimuth
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/e6486b5f-4f64-4106-8ccc-4f01ba02927d" />

### Ublox Neo-7M GPS Module
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/1da05970-27f3-4336-b396-87687b8cde6a" />

### Solar Panel (Non Functional Usage)
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/55375efa-41a4-4672-b095-23132f66167e" />


## Schematics & Wiring:
The hardware design is centered around the STM32 Nucleo-L432KC board, which controls the tracking system and generates the PWM signals for the servo motors. The 3D-printed structure provides the mechanical base for the dual-axis solar tracker, where one servo controls the horizontal axis and the other servo controls the vertical/elevation axis.

The design uses two SG90 servo motors to move the solar panel mount. Each servo receives a PWM control signal from the STM32 Nucleo-L432KC. The servo power lines are connected to a suitable 5V supply, while the servo signal lines are connected to PWM-capable GPIO pins on the Nucleo board. The grounds of the STM32 board and the servo power supply must be connected together to ensure a common reference for the PWM signals.

The NEO-7M GPS module is connected to the STM32 Nucleo-L432KC through a UART interface. The GPS module provides the system with location data, including latitude and longitude, and can also provide accurate time data. These values are used by the solar position algorithm to calculate the required azimuth and elevation angles for the tracker.

The solar panel used in the prototype is mounted on the 3D-printed dual-axis mechanism. In this stage, the panel is used mainly to represent the physical load and demonstrate the tracking motion rather than to generate usable electrical power.


## High Level Architectural Diagram
<img width="836" height="471" alt="image" src="https://github.com/user-attachments/assets/2eab1310-6963-49c6-8dcb-76d03f4958d2" />

# 3. Hardware Design

## Component Selection and Bill of Materials (BOM)

| Component | Part / Model | Quantity | Purpose in Project | Interface / Connection | Notes | Cost / Link |
|---|---|---:|---|---|---|---|
| Microcontroller Board | STM32 Nucleo-L432KC | 1 | Main controller for the solar tracking system | UART, PWM GPIO, power/GND | Runs the solar position logic and controls the motors | 1100 EGP/ [Datasheet](https://www.st.com/resource/en/datasheet/stm32l432kc.pdf) |
| GPS Module | NEO-7M GPS Module | 1 | Provides latitude, longitude, and accurate time data | UART | Used as the location/time source for the solar position algorithm | 575EGP / [Datasheet](https://content.u-blox.com/sites/default/files/products/documents/NEO-7_DataSheet_%28UBX-13003830%29.pdf) |
| Elevation and Azimuth Servo Motor | SG90 Servo Motor | 2 | Controls the vertical tilt/elevation and horizontal tilt/azimuth axis of the panel | PWM signal from STM32 | Used to tilt the panel up and down | Given By the Workshop / [Datasheet](https://www.kjell.com/globalassets/mediaassets/701916_87897_datasheet_en.pdf)|
| 3D-Printed Dual-Axis Mount | Custom 3D-Printed Model | 1 | Mechanical structure for holding and moving the panel | Mechanical assembly | Includes the base, gear structure, panel holder, and servo mounting areas | Custom printed |
| Solar Panel | Mini Solar Panel / Demo Panel | 1 | Represents the panel being tracked | Mechanical mounting only | Used mainly for demonstrating tracking movement | Given by the Workshop |
| Servo Power Supply | 5V External Supply | 1 | Powers the servo motors | 5V and GND to servos | Servo ground must be connected to STM32 ground | Given by the Workshop |
| Jumper Wires | Male/Female Jumper Wires | As needed | Connects STM32, GPS, servos, and power lines | GPIO, UART, power, GND | Used for prototyping and testing | Given by the Workshop |
| Breadboard / Prototype Wiring Area | Breadboard or Direct Jumper Setup | 1 | Supports temporary wiring during testing | N/A | N/A | Given by the Workshop |

## 3D-Printed Mechanical Schematic
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/599bedcf-0fbe-40ac-a1a8-9d262b05197d" />

## Schematics & Wiring:

Circuit diagrams, pinout tables, and breadboard layouts.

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

Compilers, IDEs, and toolchains used (e.g., Keil, STM32CubeMX).

---
# 5. Progress

## Progress 1 — ESP32 Proof of Concept Completed

The first working prototype was completed using the ESP32 as an early proof of concept. In this version, we used the basic solar tracking workflow by hardcoding the latitude and longitude of The American University in Cairo (AUC), while keeping the time-based calculation accurate to the current system time. We mainly used an RTC module with the single axis of the 3D printed compartment seen above.

This stage focused on proving that the system could calculate a solar position target and produce motor movement based on that calculated value. The location values were fixed in software, but the time input was treated as the changing variable given from the RTC module so the calculated solar position could update as time changed.

### Completed in this stage
- Implemented an initial ESP32-based prototype.
- Hardcoded AUC latitude and longitude.
- Used current time as the main changing input for the solar position calculation.
- Verified that the tracking logic could produce a changing target value.
- Tested motor movement as a proof of concept.
- Confirmed that the basic software structure could support solar-position-based tracking.

### Notes
This stage was not intended to be the final hardware platform. It was mainly used to validate the idea quickly before moving to the required STM32 Nucleo implementation.

---

## Progress 2 — Transition to STM32 Nucleo-L432KC

Based on the feedback from the first progress presentation, the final implementation will move away from the ESP32 and will instead use the STM32 Nucleo-L432KC board as the main controller. In addition, we will remove the RTC Module and implement it using the GPS Module Neo-7M only

The goal of this stage is to reproduce the same solar tracking logic that was tested on the ESP32, but now on the STM32 Nucleo-L432KC. The system will use two SG90 servo motors, one for the horizontal axis and one for the vertical axis. The latitude and longitude may still be hardcoded during this stage so that the team can focus on verifying the STM32 timer/PWM control, servo movement, and solar position calculation first.

### Planned work in this stage
- Move the firmware from the ESP32 proof-of-concept environment to STM32 development.
- Use the STM32 Nucleo-L432KC as the main controller.
- Configure PWM outputs for two SG90 servo motors.
- Use one SG90 servo for horizontal movement.
- Use one SG90 servo for vertical movement.
- Re-implement the time-based solar position logic on the STM32.
- Keep latitude and longitude hardcoded temporarily.
- Verify that the STM32 can calculate the target solar position and drive both servos safely.

### Notes
This stage focuses on matching the successful ESP32 proof of concept, but on the required STM32 platform.

---

## Progress 3 — Full System Integration with NEO-7M GPS

The final integration stage will add the NEO-7M GPS module so the system no longer depends on hardcoded latitude and longitude values. The GPS module will provide location data, and the system will use that location together with its accurate time information to calculate the solar position.

In the completed system, the STM32 Nucleo-L432KC will act as the main controller, the two SG90 servo motors will control the dual-axis panel mount, and the NEO-7M GPS module will provide the location and time needed for automatic solar tracking.

### Planned work in this stage
- Interface the NEO-7M GPS module with the STM32 Nucleo-L432KC.
- Parse GPS latitude and longitude values.
- Use GPS-provided location instead of hardcoded AUC coordinates.
- Provide the solar position algorithm with real location data.
- Use accurate time and date data for solar position calculation.
- Control both SG90 servos using the calculated azimuth and elevation targets.
- Test the complete dual-axis solar tracking behavior.
- Validate that the panel responds correctly to changes in calculated sun position.

### Final expected system
- Main controller: STM32 Nucleo-L432KC
- Horizontal axis motor: SG90 servo
- Vertical axis motor: SG90 servo
- Location source: NEO-7M GPS module
- Solar tracking method: time/location-based solar position calculation
- Output: dual-axis movement of the solar panel toward the calculated sun position
---
# 6. Testing, Validation & Debugging

## 6.1 Unit Testing:

How individual hardware components and software functions were tested in isolation.

## 6.2 Integration Testing:

How the system was tested as a whole.

## 6.3 Challenges & Solutions:

A log of major bugs, hardware failures, or design flaws you encountered, and the engineering steps you took to solve them.

---
# 7. Results & Demonstration

## 7.1 Final Prototype:

High-quality photos of the completed build.

## 7.2 Video Demonstration:

A link to a short video showing the system working in real-time under various conditions.

## 7.3 Performance Metrics:

Data showing how well the project met its initial objectives (e.g., "Response time was measured at 12ms, well within our 50ms goal").

---
# 8. Project Management

## 8.1 Division of Labor:

### Ramy Shehata – Hardware Integration

* Interface the ESP32 with the RTC, LCD, push buttons, and two servo motors
* Build and test the hardware connections
* Prepare the physical dual-axis panel mount and prototype layout
* Verify power, PWM control, and signal stability

### Seif ElAnsary – Embedded Firmware / RTOS

* Design and implement the RTOS task structure
* Develop RTC reading and solar position calculation logic
* Implement azimuth and elevation control logic
* Handle synchronization between timing, control, and actuation tasks

### Mohamed Mansour – User Interface and Monitoring

* Implement LCD status output and push-button interaction
* Handle tracking modes, system prompts, and local user feedback
* Support system integration, debugging, and demo preparation
* Help with testing tracking behavior and validating output motion

**Shared Responsibility**

* All team members will contribute to integration, testing, debugging, documentation, and final presentation preparation.

## 8.2 Timeline:

The project timeline is organized around the official course milestones, but the actual development work is divided into four implementation weeks.

### Week 1 — Initial Setup and Core Subsystems

**April 19, 2026 – April 25, 2026**

* finalize hardware selection and wiring plan
* set up the ESP32 development environment
* connect and test the RTC module
* connect and test the LCD display
* connect and test the push buttons
* connect and test the two servo motors
* define the RTOS task structure
* implement basic menu flow and status display
* update the wiki page with the approved proposal material

### Week 2 — Minimal Working Prototype for Progress Demo

**April 26, 2026 – April 29, 2026**

* integrate RTC reading with the control workflow
* implement basic azimuth and elevation motion control
* display calculated time and tracking state on the LCD
* demonstrate a basic dual-axis movement prototype
* implement an initial RTOS-based separation of tasks
* prepare a short live demo showing basic tracking motion

By the end of this week, the system should be able to read time, compute a simple target position, and move both axes, even if tracking accuracy and stretch goals are still incomplete.

### Week 3 — Complete Core Features

**April 30, 2026 – May 6, 2026**

* finalize solar angle calculation logic
* improve dual-servo control and synchronization
* refine azimuth and elevation tracking behavior
* improve LCD prompts and user interaction
* test multiple time-based tracking scenarios
* refine RTOS task interaction between timing, UI, control, and actuation
* document integration progress on the wiki

### Week 4 — Final Integration, Testing, and Presentation

**May 7, 2026 – May 13, 2026**

* complete final subsystem integration
* perform end-to-end testing of the tracking system
* fix bugs and improve system stability
* refine LCD messages and motion behavior
* test dual-axis panel positioning under multiple conditions
* finalize prototype layout and presentation readiness
* complete the final wiki updates
* finalize slides and rehearse the demo