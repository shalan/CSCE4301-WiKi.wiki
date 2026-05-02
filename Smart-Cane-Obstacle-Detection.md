# Project Title: Smart Cane Obstacle Detection Attachment

| Name  | GitHub |
| ------------- | ------------- |
| Youssef Elhagg | [GH_YoussefElhagg](https://github.com/useframi1) |
| Mariam ElGhobary | [GH_MariamElGhobary](https://github.com/Mariam-ElG) |
| Nour Tamer | [GH_NourTamer](https://github.com/nourtamerr) |

**Github Repo:** https://github.com/useframi1/smart-cane-obstacle-detection.git

---

# 1. The Proposal

## Abstract / Elevator Pitch

Traditional white canes allow visually impaired individuals to detect ground-level obstacles through physical contact. However, they provide no warning for obstacles at chest or head height, such as tables, shelves, open cabinets, and more. A cane can also only detect the direction it is swept towards at any point in time, which means full spatial awareness requires constant manual scanning. This leaves the user's surroundings never fully covered. Such gaps make indoor navigation dangerous and stressful.

The Smart Cane Attachment is a compact, clip-on device for the upper grip of a standard white cane. Three VL53L1X laser Time-of-Flight sensors continuously scan for obstacles at body height in three directions (forward, left, and right) and deliver real-time feedback to warn the user. Three coin vibration motors mounted on the grip (one per sensor direction) pulse to indicate where the obstacle is, with pulse rate scaling with proximity: slow when far, faster when close, continuous at very close range. A companion mobile app additionally delivers spoken alerts via Text-to-Speech through the user's own paired audio device (earbuds, bone-conduction headset, hearing aid, or phone speaker).

The device complements the white cane rather than replacing it. The cane handles ground-level detection, and the attachment handles everything above. A physical button on the grip toggles the on-cane vibration on or off. When vibration is off, the system continues to sense and stream distance data over Bluetooth, so spoken TTS alerts via the companion app remain available (useful in meetings, prayer, or libraries where on-cane vibration would be intrusive).

## Proposal Presentation Slides
[Presentation.pdf](https://github.com/user-attachments/files/26911570/Presentation.pdf)

## Project Objectives & Scope

**Minimum Viable Product (MVP):**
- Three VL53L1X laser Time-of-Flight sensors measuring distance in three directions (forward, left, right)
- Three coin vibration motors providing directional haptic feedback (forward, left, right), with pulse rate proportional to proximity
- A physical button toggling the on-cane vibration on or off
- HM-10 BLE module streaming live distance codes to a paired phone
- Companion mobile app (React Native, iOS-first) converting distance codes to spoken TTS alerts through the user's own paired audio device
- Integrated 18650 Li-ion cell with TP4056 charger and MT3608 boost converter providing approximately 8–12 hours of runtime

**Stretch Goals:**
- Tunable distance thresholds via Bluetooth commands from the phone
- Battery voltage monitoring with low-battery warning
- Compact 3D-printed enclosure that clips securely onto a standard white cane

---

# 2. System Architecture

## 2.1 High-Level Block Diagram

![block-diagram](https://github.com/user-attachments/assets/19dd191e-e240-431a-9f06-f5d34bf1ae14)

The system is organized into four stages:

- **Sensing:** Three VL53L1X laser ToF sensors measure the distance to the nearest obstacle in the forward, left, and right directions. A physical button provides user input to toggle the on-cane vibration on or off.
- **Processing:** The STM32L432KC microcontroller reads the sensor data over a shared I²C bus, maps each reading to a feedback intensity level, and drives the actuators and Bluetooth output accordingly.
- **Feedback:** Three coin vibration motors (one per sensor direction) deliver directional haptic alerts on the grip. An HM-10 BLE module streams distance codes to the companion mobile app for spoken TTS alerts via the user's paired audio device.
- **Power:** An 18650 Li-ion cell supplies power via a TP4056 charging module and MT3608 boost converter. The boosted 5 V rail feeds the Nucleo's VIN (whose onboard LDO produces a clean 3.3 V for the MCU, ToF sensors, and HM-10), and the vibration motors are powered directly from the battery rail.

## 2.2 Subsystem Breakdown

*To be completed during implementation.*

---

# 3. Hardware Design

## 3.1 Component Selection

*To be completed during implementation.*

## 3.2 Schematics & Wiring

*To be completed during implementation.*

## 3.3 Bill of Materials (BOM)

*To be completed during implementation.*

## 3.4 Power Budget

*To be completed during implementation.*

---

# 4. Software Implementation

## 4.1 Software Architecture

*To be completed during implementation.*

## 4.2 Flowcharts & State Machines

*To be completed during implementation.*

## 4.3 Key Algorithms

*To be completed during implementation.*

## 4.4 Development Environment

*To be completed during implementation.*

---

# 5. Testing, Validation & Debugging

## 5.1 Unit Testing

*To be completed during testing phase.*

## 5.2 Integration Testing

*To be completed during testing phase.*

## 5.3 Challenges & Solutions

*To be completed throughout development.*

---

# 6. Results & Demonstration

## 6.1 Final Prototype

*To be completed at project end.*

## 6.2 Video Demonstration

*To be completed at project end.*

## 6.3 Performance Metrics

*To be completed at project end.*

---

# 7. Project Management

## 7.1 Division of Labor

| Member | Responsibility |
|---|---|
| Youssef Elhagg | **Sensor subsystem.** VL53L1X driver development, I²C configuration, XSHUT address assignment at boot, distance reading. |
| Nour Tamer | **Actuator subsystem.** PWM configuration for the three vibration motors (forward, left, right), distance-to-feedback mapping logic, vibration on/off state machine, transistor driver circuits (hardware and software). |
| Mariam ElGhobary | **Communication and companion app.** HM-10 BLE link over UART, BLE GATT protocol, companion mobile app (React Native, iOS-first), TTS integration. |

## 7.2 Timeline

| Date | Milestone | Deliverable |
|---|---|---|
| Tue, Apr 14 | Team formation | Team submitted. |
| Wed, Apr 15 | Proposal presentation | 5 to 7 min in-class presentation of project scope and plan. |
| Mon, Apr 20 | Wiki/page setup | This wiki page live with approved proposal content. |
| Wed, Apr 29 | Progress demo | At least one major subsystem working (e.g., sensors reading distance, or buzzer responding to proximity). Presentation + live demo. |
| Wed, May 6 | Integration update | Wiki updated with integration status, testing evidence, remaining issues. |
| Wed, May 13 | Final demo | Final presentation, full live demo, complete codebase, polished wiki. |

---

# 8. Appendices & References

## 8.1 Source Code Repository

*Link to be added.*

## 8.2 References

*To be added throughout development.*