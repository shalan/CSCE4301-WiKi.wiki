<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Title: Smart Home Control System</h1>

Name | GitHub
-- | --
Mostafa Gaafar | 900214463
Omar Saqr | 900223343
Farida Bey | 900212071


<h2>Photos and Video of Current Status</h2>
<p><a href="https://drive.google.com/file/d/1XtwsTU6gqStstqRr7I1ZO6zfc_lLLOCN/view?usp=drive_link">Demo video (Google Drive)</a></p>
<p>&lt;img
width="600"
height="620"
alt="Current build — overhead view (May 3, 2026)"
src="https://github.com/user-attachments/assets/4f5ac5fd-aaa0-4683-88cb-caf03594a5f1"
/&gt;</p>
<p>&lt;img
width="800"
height="600"
alt="Current build — wiring detail (May 3, 2026)"
src="https://github.com/user-attachments/assets/11d74c08-fa64-49a8-aaf3-14af3e549326"
/&gt;</p>
<blockquote>
<p>Refer to <strong>Schematics and Wiring</strong> for the breadboard layout.</p>
</blockquote>
<h1>9. Appendices &amp; References</h1>
<h2>9.1 Source Code Repository:</h2>
<p><strong>Github Repo:</strong> https://github.com/mostafa21314/Guest-Comfort-Management-System</p>
<h2>9.2 Proposal Presentation:</h2>
<p><a href="https://github.com/user-attachments/files/26911953/Embedded.Project.Proposal.SP26.pdf">Embedded Project Proposal SP26.pdf</a></p>
<h2>9.3 Milestone Presentation:</h2>
<p><a href="https://github.com/user-attachments/files/27316103/Progress.presentation.pdf">Progress presentation .pdf</a></p>
<h2>9.4 References:</h2>
<p>Links to datasheets, tutorials, academic papers, and course materials used during development.</p></body></html><!--EndFragment-->
</body>
</html># Project Title: Smart Home Control System

| Name  | GitHub
| ------------- | ------------- |
| Mostafa Gaafar | [[900214463](https://github.com/mostafa21314)](https://github.com/mostafa21314) |
| Omar Saqr | [[900223343](https://github.com/omarsaqr12)](https://github.com/omarsaqr12) |
| Farida Bey | [[900212071](https://github.com/FaridaBey)](https://github.com/FaridaBey) |


**Github Repo:** https://github.com/mostafa21314/Guest-Comfort-Management-System
## Table of Contents

## Table of Contents

1. [[The Proposal](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#1-the-proposal)](#1-the-proposal)  
   - [[Abstract / Elevator Pitch](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#abstract--elevator-pitch)](#abstract--elevator-pitch)  
   - [[Project Objectives & Scope](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#project-objectives--scope)](#project-objectives--scope)  
   - [[Minimum Viable Product (MVP)](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#minimum-viable-product-mvp)](#minimum-viable-product-mvp)  
   - [[Functional Requirements](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#functional-requirements)](#functional-requirements)  

2. [[System Architecture](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#2-system-architecture)](#2-system-architecture)  
   - [[High-Level Block Diagram](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#21-high-level-block-diagram)](#21-high-level-block-diagram)  
   - [[System Visualization](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#22-system-visualization)](#22-system-visualization)  
   - [[Subsystem Breakdown](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#23-subsystem-breakdown)](#23-subsystem-breakdown)  

3. [[Hardware Design](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#3-hardware-design)](#3-hardware-design)  
   - [[Component Selection](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#component-selection)](#component-selection)  
   - [[Schematics & Wiring](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#schematics--wiring)](#schematics--wiring)  
   - [[Bill of Materials (BOM)](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#bill-of-materials-bom)](#bill-of-materials-bom)  
   - [[Power Budget](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#power-budget)](#power-budget)  

4. [[Software Implementation](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#4-software-implementation)](#4-software-implementation)  
   - [[Software Architecture](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#41-software-architecture)](#41-software-architecture)  
   - [[Flowcharts & State Machines](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#42-flowcharts--state-machines)](#42-flowcharts--state-machines)  
   - [[Key Algorithms](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#43-key-algorithms)](#43-key-algorithms)  
   - [[Development Environment](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#44-development-environment)](#44-development-environment)  

5. [[Testing, Validation & Debugging](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#5-testing-validation--debugging)](#5-testing-validation--debugging)  
   - [[Unit Testing](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#51-unit-testing)](#51-unit-testing)  
   - [[Integration Testing](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#52-integration-testing)](#52-integration-testing)  
   - [[Challenges & Solutions](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#53-challenges--solutions)](#53-challenges--solutions)  

6. [[Results & Demonstration](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#6-results--demonstration)](#6-results--demonstration)  
   - [[Final Prototype](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#61-final-prototype)](#61-final-prototype)  
   - [[Video Demonstration](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#62-video-demonstration)](#62-video-demonstration)  
   - [[Performance Metrics](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#63-performance-metrics)](#63-performance-metrics)  

7. [[Project Management](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#7-project-management)](#7-project-management)  
   - [[Division of Labor](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#71-division-of-labor)](#71-division-of-labor)  
   - [[Timeline](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#72-timeline)](#72-timeline)  

8. [[Progress Status](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#8-progress-status)](#8-progress-status)  
   - [[Current Diagram Status](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#current-diagram-status)](#current-diagram-status)  
   - [[Implementation Progress](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#implementation-progress)](#implementation-progress)  
   - [[Photos and Video of Current Status](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#photos-and-video-of-current-status)](#photos-and-video-of-current-status)  

9. [[Appendices & References](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#9-appendices--references)](#9-appendices--references)  
   - [[Source Code Repository](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#91-source-code-repository)](#91-source-code-repository)  
   - [[Proposal Presentation](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#92-proposal-presentation)](#92-proposal-presentation)  
   - [[Milestone Presentation](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#93-milestone-presentation)](#93-milestone-presentation)  
   - [[References](https://claude.ai/chat/32c99b7b-57c3-4efe-99a9-7cbb3d2578ad#94-references)](#94-references)  

# 1. The Proposal

## Abstract / Elevator Pitch: 
Walking into a poorly lit, stuffy, cold, or hot room is a common experience, especially if we forgot to open the windows or adjust the thermostat. Adjusting lights, temperature, and air quality manually is inconvenient and slow to take effect. Despite the rise of smart homes, most solutions either require constant manual control or are overly complex and expensive for everyday needs. No unified system handles presence awareness, automated control, and energy savings together.
 
We propose a **Presence-Aware Home Control System** that automatically manages the ambience of a space based on occupancy and environmental conditions, with remote control for effects that take time. As soon as someone enters, the system welcomes them, turns on the lights, and activates the air atomizer. When the space is vacated, the system automatically powers down all actuators to conserve energy. Users can also remotely pre-configure the environment(especially temperature) before arrival via a WiFi-connected mobile interface.

## Project Objectives & Scope

### Minimum Viable Product (MVP)
- Detect human presence using sensors
- Automatically turn on lights when someone enters
- Play a welcome message/music through a speaker
- Activate an air freshener system upon entry
- Count the number of people entering and leaving the room
- Automatically turn off lights, speaker, and air freshener when the room is empty
- Remote control via Wi-Fi to allow users to set the environment before arriving
- Mobile app interface for user-friendly control

### Functional Requirements
| # | Requirement | Description |
|---|-------------|-------------|
| FR-1 | Presence Detection | Detect guest entry/exit and maintain an accurate room occupancy count |
| FR-2 | Automated Lighting | Turn on LED/Desk Lamp when occupied and dim; turn off when empty |
| FR-3 | Climate Control(stretch goal) | Activate AC remotely and report temperature readings from DHT22 |
| FR-4 | Air Quality Control | Activate air atomizer based on occupancy or user command; deactivate when room is empty |
| FR-5 | Audio Feedback | Play welcome sound or music on first entry |
| FR-6 | Remote Control | Allow user to send manual override commands and receive live status updates via WiFi/MQTT |
| FR-7 | Auto Shutdown | Power down all actuators automatically when room is unoccupied |


**Stretch Goals:**
* Start an AC using the remote control feature
* Multi-room extension by replicating the sensor/actuator setup across more than one room simultaneously

# 2. System Architecture

## 2.1 High-Level Block Diagram: 
<img width="800"  alt="Blank diagram-8" src="https://github.com/user-attachments/assets/3a983f1e-6073-4068-ba0a-381a266cab34" />

## 2.2 System Visualization:
<img width="800" alt="smart_home_room_clean" src="https://github.com/user-attachments/assets/bb6237e5-abb4-469e-b66d-1ac50206acc8" />

## 2.3 Subsystem Breakdown

### Entrance/Exit Detection and Occupancy Counting

This subsystem detects people entering or leaving the room and maintains an accurate count of occupants. It consists of:

- **Two IR transmitter–receiver pairs** configured as beam-break sensors, mounted on the door frame, one on the exterior side and one on the interior side. The order in which the beams are broken determines the direction of movement (entry vs. exit).
- **A PIR (passive infrared) motion sensor** used to validate detections and filter out false triggers, such as pets passing through or accidental beam interruptions.
- **An occupancy counter** that increments on confirmed entries and decrements on confirmed exits, maintaining a real-time count of people inside the room.


# 3. Hardware Design

## Component Selection

> Sourcing will be through **RAM Electronics** and the **CSCE department** primarily.

| Component | Image | Category | Purpose | Cost | Datasheet |
|-----------|-------|----------|---------|------|-----------|
| IR Beam Break | <img width="150" alt="IR Beam Break" src="https://github.com/user-attachments/assets/2b2a5824-3444-42d6-88d1-c218469ebc7e" /> | Sensor | Detect entry/exit direction, count occupants | 50 EGP | — |
| PIR Sensor | <img width="150" alt="PIR Sensor" src="https://github.com/user-attachments/assets/2e6a8707-6fcb-48dc-8974-1e86c878083c" /> | Sensor | Supplementary presence detection | — | [[HC-SR501 Datasheet](https://www.mpja.com/download/31227sc.pdf)](https://www.mpja.com/download/31227sc.pdf) |
| DHT22 | <img width="150" alt="DHT22" src="https://github.com/user-attachments/assets/9ef561bd-da59-481d-ae6e-6015d9c02e74" /> | Sensor | Monitor ambient temperature and humidity | 150 EGP | [[DHT22 Datasheet](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf)](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf) |
| ESP32 | <img width="150" alt="ESP32" src="https://github.com/user-attachments/assets/7f771abe-5382-4a97-8ff3-de2df47c58dc" /> | Processing | Run all logic, FreeRTOS tasks, WiFi/MQTT | ~$6 (≈300 EGP) | [[ESP32-WROOM-32 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf)](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf) |
| STM32 Nucleo *(if needed)* | <img width="150" alt="STM32" src="https://github.com/user-attachments/assets/adab3b6d-8c9e-4b2f-92c8-2c3a6d031b62" /> | Processing | Secondary MCU for distributed control | ~$15 (≈750 EGP) | [[STM32 Nucleo-64 User Manual](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf) |
| Relay Module | <img width="150" alt="Relay Module" src="https://github.com/user-attachments/assets/2877220f-5695-472b-afa2-0c5d2458f46f" /> | Actuator | Switch lights and mist maker | $2 (≈100 EGP) | [[SRD-05VDC Relay Datasheet](https://components101.com/sites/default/files/component_datasheet/5V%20Relay%20Datasheet.pdf)](https://components101.com/sites/default/files/component_datasheet/5V%20Relay%20Datasheet.pdf) |
| TSOP382 IR Receiver | <img width="150" alt="TSOP382" src="https://github.com/user-attachments/assets/722a1c49-76c6-41ce-bca6-33b7e136c55c" /> | Actuator | Receive IR signals | 30 EGP | [[TSOP382 Datasheet](https://www.vishay.com/docs/82491/tsop382.pdf)](https://www.vishay.com/docs/82491/tsop382.pdf) |
| TSAL6200 IR Emitter | <img width="150" alt="TSAL6200" src="https://github.com/user-attachments/assets/a51820d9-2526-4687-b704-e6c353ddf801" /> | Actuator | Send IR commands to AC unit | 5 EGP | [[TSAL6200 Datasheet](https://www.vishay.com/docs/81006/tsal6200.pdf)](https://www.vishay.com/docs/81006/tsal6200.pdf) |
| Ultrasonic Atomizer | <img width="150" alt="Ultrasonic Atomizer" src="https://github.com/user-attachments/assets/609d8438-f879-4a92-b6e9-7fc163c32e6e" /> | Actuator | Scent and humidity control | 250 EGP | — |
| DFPlayer Mini | <img width="150" alt="DFPlayer Mini" src="https://github.com/user-attachments/assets/c78f11f1-f04d-4584-8bce-ffba032eec9c" /> | Actuator | Welcome/goodbye audio playback via MicroSD | ~$5.50 (≈275 EGP) | [[DFPlayer Mini Datasheet (DFRobot)](https://www.dfrobot.com/product-1121.html)](https://www.dfrobot.com/product-1121.html) |


## Schematics & Wiring

**Board layout - entrance/exit and occupancy counting subsystem:**

<img
  width="1163"
  height="777"
  alt="Board layout for entrance/exit and occupancy counting subsystem"
  src="https://github.com/user-attachments/assets/7ceedfff-b76f-4e4f-b4a0-824f740ec9a9"
/>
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
ESP-IDF, Kiel, and STM-CubeMX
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
| Name  | Contribution
| ------------- | ------------- |
| Mostafa Gaafar | Project Proposal, Sensors and Actuators needed, Timeline|
| Omar Saqr | System Architecture, Timeline|
| Farida Bey | System Architcture, Project Proposal|
## 7.2 Timeline: 
## Milestones

### April 14 — Milestone 1 (Team Formation)
- Formed team of three: Mostafa Gaafar, Omar Mokhtar, and Farida Bey
- Decided on project idea: Presence-Aware Guest Comfort Management System
- Submitted team formation through the wiki page

### April 15 — Milestone 2 (Proposal Presentation)
- Delivered in-class proposal presentation
- Prepared hardware/software block diagram
- Refined proposal according to comments and feedback

### April 20 — Checkpoint A
- Finalize problem statement & proposed solution
- Prepare component list and confirm sourcing
- Define functional and non-functional requirements

### April 29 — Milestone 3
- Implement guest presence detection (IR beams)
- Implement ultrasonic mist maker control
- Implement LED lighting control via relay
- Implement DFPlayer speaker for greeting
- Implement temperature regulation using DHT22 and AC IR emitter

### May 6 — Checkpoint B
- Add humidity sensing to regulate mist output
- Implement temperature regulation using DHT22 and AC IR emitter
- Implement people counter with entry/exit logic
- Report integration status; run scenario tests & power check

### May 13 — Milestone 4
- Add WiFi remote control; allow pre-arrival environment adjustment
- Finalize mobile app interface and complete wiki & final presentation


# 8. Progress Status

## Current Diagram Status
*To be added.*

## Implementation Progress

| Subsystem | Status |
|---|---|
| Entrance/exit detection and occupancy counting | Done |
| Mist maker control | Partially done |
| Speaker control | To be done |
| Lights control | To be done |
| Wi-Fi connectivity | Partially done |
| Temperature control | To be done |

## Photos and Video of Current Status

[[Demo video (Google Drive)](https://drive.google.com/file/d/1XtwsTU6gqStstqRr7I1ZO6zfc_lLLOCN/view?usp=drive_link)](https://drive.google.com/file/d/1XtwsTU6gqStstqRr7I1ZO6zfc_lLLOCN/view?usp=drive_link)

<img
  width="600"
  height="620"
  alt="Current build — overhead view (May 3, 2026)"
  src="https://github.com/user-attachments/assets/4f5ac5fd-aaa0-4683-88cb-caf03594a5f1"
/>

<img
  width="800"
  height="600"
  alt="Current build — wiring detail (May 3, 2026)"
  src="https://github.com/user-attachments/assets/11d74c08-fa64-49a8-aaf3-14af3e549326"
/>

> Refer to **Schematics and Wiring** for the breadboard layout.

# 9. Appendices & References

## 9.1 Source Code Repository: 
**Github Repo:** https://github.com/mostafa21314/Guest-Comfort-Management-System

## 9.2 Proposal Presentation: 
[[Embedded Project Proposal SP26.pdf](https://github.com/user-attachments/files/26911953/Embedded.Project.Proposal.SP26.pdf)](https://github.com/user-attachments/files/26911953/Embedded.Project.Proposal.SP26.pdf)

## 9.3 Milestone Presentation: 
[[Progress presentation .pdf](https://github.com/user-attachments/files/27316103/Progress.presentation.pdf)](https://github.com/user-attachments/files/27316103/Progress.presentation.pdf)

## 9.4 References: 
Links to datasheets, tutorials, academic papers, and course materials used during development.