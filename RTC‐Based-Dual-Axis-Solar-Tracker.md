# RTC-Based Dual-Axis Solar Tracker

| Name | GitHub |
|-------------|-------------|
| Ramy Shehata | [GM-Sniper](https://github.com/GM-Sniper) |
| Seif Elansary | [MrSykoPath](https://github.com/MrSykoPath) |
| Mohamed Mansour | [Hamdy1337](https://github.com/Hamdy1337) |

*Github Repo:* https://github.com/Hamdy1337/RTC-Dual-Axis-Solar-Tracker

# 1. The Proposal

## Abstract / Elevator Pitch:
The RTC-Based Dual-Axis Solar Tracker is a smart embedded system designed to continuously orient a solar panel toward the sun in both azimuth and elevation directions. Instead of keeping the panel fixed at one angle throughout the day, the system uses time and date information from an RTC module to estimate the sun’s position and adjust the panel accordingly. This improves solar alignment and increases the potential energy captured by the panel over time.

The project was proposed to address a common limitation of fixed solar panels: as the sun moves across the sky, the panel becomes less optimally aligned and solar energy capture decreases. While fixed and single-axis systems are simpler, a dual-axis system can provide better tracking accuracy by following both horizontal and vertical sun movement. This makes the project a stronger study in control, embedded systems, and electromechanical integration.

The system is intended as a practical embedded tracking prototype rather than a large-scale commercial solar platform. Its focus is on reliable RTC-based tracking, motorized panel positioning, and a clean RTOS-based architecture. The result is a realistic and technically strong embedded systems project that demonstrates control, scheduling, hardware-software integration, and future expandability to hybrid or higher-torque designs.

## Project Objectives & Scope:
### Minimum Viable Product (MVP)
- Read time and date from the RTC module.
- Compute target solar orientation in terms of azimuth and elevation.
- Control two servo motors to move the panel along two axes.
- Support RTC-based open-loop solar tracking.
- Display tracking status locally on an LCD.
- Allow basic user input through push buttons.
- Use an RTOS-based architecture to separate timing, control, actuation, and UI tasks.
- Demonstrate continuous panel motion according to calculated solar position.

### Stretch Goals
- Add LDR-based correction for a hybrid tracking approach.
- Add GPS support for automatic location setup.
- Replace the servos with stepper motors for stronger motion control.
- Add logging of panel angle, tracking state, and time.
- Add a manual calibration mode.
- Add wireless telemetry or monitoring support.

# 2. System Architecture

## Preliminary Components

### ESP32
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/4a22c04c-19d3-498f-ae57-fad035bc46f1" />

### DS3231 RTC Module
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/4c92c0d4-156a-4e21-a24e-b7b587497f45" />

### Servo Motor (MG996R) — Azimuth and Elevation
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/aa6795ad-559a-427c-a378-bdf31d1b2106" />

### Mini Solar Panel
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/55375efa-41a4-4672-b095-23132f66167e" />


## Schematics & Wiring:
The hardware design centers on the ESP32 connected to an RTC module through I2C to provide time and date information for solar position tracking. Two servo motors are used to control the azimuth and elevation axes of the panel mount, while the LCD and push buttons provide a local user interface for monitoring and control. PWM signals are used to drive the two servos, and the system firmware is structured using FreeRTOS tasks to coordinate timekeeping, position calculation, control, and actuation.

## High Level Architectural Diagram

<img width="1364" height="501" alt="image" src="https://github.com/user-attachments/assets/0634500c-9667-4524-b490-b8a5849a3cf3" />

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

## 7.2 Timeline:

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