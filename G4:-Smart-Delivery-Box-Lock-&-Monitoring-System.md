# Project Title: (A clear, descriptive name for your system.)

| Name  | GitHub
| ------------- | ------------- |
| Ahmed Abdelkader | [Ahmed-Fawzy14](https://github.com/Ahmed-Fawzy14) |
| Ahmed Abdeen | [GH_UID2](https://github.com/UID2) |
| Malek Ahmed | [GH_UID3](https://github.com/GH_UID3) |


**Github Repo:** https://github.com/Ahmed-Fawzy14/Smart-Delivery-Lock-Box-Monitoring-System

# 1. The Proposal

## Abstract / Elevator Pitch: 

The increasing reliance on online shopping has made package delivery a routine part of daily life. However, unattended deliveries are often vulnerable to theft and can be inconvenient for homeowners who are not present or who are busy to receive them. This creates a need for a real-time, convenient, and secure solution that allows homeowners to monitor and manage deliveries remotely.

This project proposes a Smart Delivery Lock and Door Monitoring System that detects the presence of a person using a motion sensor and captures timestamped images of visitors. These images are transmitted over Wi-Fi to a mobile application, allowing the homeowner to view activity at their door in real time. When a delivery is made, the homeowner can remotely control access to a secure delivery box through the application.

The system also includes a keypad-based PIN mechanism as a local access backup, ensuring functionality even without the mobile app. This system integrates motion sensing, WiFi communication, and servo actuation to achieve a solution that enhances both the security and convenience of home package deliveries.

## Project Objectives & Scope: 

### Minimum Viable Product (MVP)
* Detect the presence of a person using a PIR motion sensor
* Capture image(s) upon motion detection using an ESP32-CAM
* Transmit captured image(s) to the user over Wi-Fi
* Allow the user to view images through a mobile application
* Enable the user to remotely open and close the delivery box
* Provide local access via a keypad and secure PIN
* Verify entered PIN before unlocking the box
* Automatically relock the box after a predefined time
* Indicate lock status using LED (red = locked, green = unlocked)
* Provide audible feedback using a buzzer when the box is open
### Stretch Goals
* Capture multiple images or image bursts for improved visibility
* Maintain a timestamped log of delivery events and access attempts
* Implement cooldown logic to prevent repeated motion-triggered captures
* Display lock status and system feedback within the mobile application
* Add basic security features such as limiting incorrect PIN attempts
* Improve enclosure design and physical robustness of the lock box and the locking mechanism

# 2. System Architecture

## 2.1 High-Level Block Diagram: 
A visual representation of the entire system (inputs, processing, outputs, and power supply).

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
A clear breakdown of who worked on what (professors usually require this to grade individual contributions).

## 7.2 Timeline: 

| Milestone | Phase | Task | Start Date | End Date | Duration | Progress |
|----------|------|------|------------|----------|----------|----------|
| Milestone 1 | Planning | Team Formation & Project Selection | Apr 14, 2026 | Apr 14, 2026 | 1 day | Completed |
| Milestone 2 | Planning | Problem Definition & Requirements | Apr 14, 2026 | Apr 16, 2026 | 3 days | In Progress |
| Milestone 2 | Planning | Architecture & Component Selection | Apr 17, 2026 | Apr 18, 2026 | 2 days | Not Started |
| Checkpoint A | Setup | Hardware Procurement & Setup | Apr 19, 2026 | Apr 21, 2026 | 3 days | Not Started |
| Milestone 3 | Development | Motion Sensor & Camera Integration | Apr 22, 2026 | Apr 25, 2026 | 4 days | Not Started |
| Milestone 3 | Development | Wi-Fi Communication & Image Transfer | Apr 26, 2026 | Apr 29, 2026 | 4 days | Not Started |
| Milestone 3 | Development | Servo Control & Lock Mechanism | Apr 22, 2026 | Apr 28, 2026 | 7 days | Not Started |
| Milestone 3 | Development | Keypad, LED, and Buzzer Integration | Apr 27, 2026 | Apr 30, 2026 | 4 days | Not Started |
| Checkpoint B | Integration | System Integration (ESP32 ↔ STM32) | May 1, 2026 | May 5, 2026 | 5 days | Not Started |
| Checkpoint B | Testing | System Testing & Debugging | May 6, 2026 | May 10, 2026 | 5 days | Not Started |
| Milestone 4 | Finalization | Final Demo & Presentation Preparation | May 11, 2026 | May 13, 2026 | 3 days | Not Started |
```

# 8. Appendices & References

## 8.1 Source Code Repository: 
Link to your GitHub/GitLab repo.

## 8.2 References: 
Links to datasheets, tutorials, academic papers, and course materials used during development.