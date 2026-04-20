# Project Title:

| Name  | GitHub
| ------------- | ------------- |
| Ahmed Abdelkader | [Ahmed-Fawzy14](https://github.com/Ahmed-Fawzy14) |
| Ahmed Abdeen | [AhmedAbdeen7](https://github.com/AhmedAbdeen7) |
| Malek Ahmed | [malekrouk](https://github.com/malekrouk) |


**Github Repo:** https://github.com/Ahmed-Fawzy14/Smart-Delivery-Lock-Box-Monitoring-System

**Propsal Slides**: https://docs.google.com/presentation/d/1eLvIkONmYr2NY5PZvl5hPXKz1PDDI2tfJN_-Vr4RIww/edit?usp=sharing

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

## Real Life Examples: 

### Generic Amazon Example

![Generic Amazon Example](https://m.media-amazon.com/images/I/51Hi1CcSplL._AC_.jpg)

Link to Product: https://www.amazon.com/Package-Delivery-Prevention-Solution-Bluetooth/dp/B09SH5WM95

###  i-ParcelBox

![i-ParcelBox](https://www.iparcelbox.com/wp-content/uploads/2024/04/Main-scaled.jpg)

Link to Product: https://www.iparcelbox.com/product/iparcelbox-large/



# 2. System Architecture

## 2.1 High-Level Block Diagram: 
![High level block diagram](https://github.com/Ahmed-Fawzy14/Smart-Delivery-Lock-Box-Monitoring-System/blob/doc/diagrams/block_diagram_updated.png?raw=true)

<!-- ## 2.2 Flowchart: 

![Flowchart](https://github.com/Ahmed-Fawzy14/Smart-Delivery-Lock-Box-Monitoring-System/blob/doc/diagrams/flowchart.png?raw=true) -->



## Subsystem Breakdown: 

The system is organized around a single ESP32-CAM, which serves as the central embedded controller and integrates the sensing, communication, and access-control functions. On the input side, the ESP32-CAM interfaces with a push button, an RTC module over I2C, and a keypad through GPIO. The push button acts as the event trigger for visitor detection, causing the ESP32-CAM to capture an image using its onboard camera. The RTC provides the current date and time so that each captured image and access event can be associated with an accurate timestamp. The keypad provides a local user input path for PIN-based access when remote control is not used.

The wireless communication subsystem supports both primary remote connectivity and local fallback control. Under normal operation, the ESP32-CAM communicates with a cloud server over Wi-Fi/HTTP. After a trigger event, the ESP32-CAM uploads the captured image and its timestamp to the cloud server, which then makes this information available to the mobile application. The mobile application also sends user commands, such as lock and unlock requests, to the cloud server, which forwards them to the ESP32-CAM. In addition to this cloud-based path, the system includes a Bluetooth fallback link between the mobile application and the ESP32-CAM. This allows direct local control if internet connectivity is unavailable while the user remains within Bluetooth range.

The access-control and actuation subsystem is implemented directly on the ESP32-CAM. When a valid unlock request is received either from the cloud-connected mobile application, the Bluetooth link, or the keypad after successful PIN verification, the ESP32-CAM drives the electric latch through a GPIO-controlled output stage to unlock or lock the delivery box door. The ESP32-CAM also enforces local control logic such as relocking after a predefined timeout. The status indication subsystem consists of an LED and a buzzer, both controlled by the ESP32-CAM through GPIO. The LED provides continuous visual feedback on the current lock state, while the buzzer provides audible feedback during lock and unlock operations. Overall, the architecture consolidates event triggering, image acquisition, timestamping, cloud communication, local backup communication, and physical lock control into a single embedded platform.

# 3. Hardware Design

## Component Selection:

## Schematics & Wiring: 
Circuit diagrams, pinout tables, and breadboard layouts.

## Bill of Materials (BOM): 
A table listing component names, part numbers, quantities, costs, and links to datasheets.

## Power Budget: 
Calculations ensuring your power supply can handle the peak current draw of all components combined.

# 4. Software Implementation

## 4.1 Functional Requirements:

1. The system shall be able to detect the presence of a delivery person at the door using a button peripheral connected to the ESP32-CAM.
2. The ESP32-CAM shall capture one or more images when the button is pressed.
3. The ESP32-CAM shall transmit captured images to a cloud server over Wi-Fi.
4. The system shall be able to timestamp captured images using an RTC peripheral interfaced with the ESP32-CAM.
5. The cloud server shall transmit captured images and event data to the mobile application.
6. The user shall be able to view captured images through a mobile application.
7. The user shall be able to send a control signal over Wi-Fi from the mobile application through the cloud server to the ESP32-CAM to open or close the delivery box.
8. The user shall also be able to send a backup control signal directly to the ESP32-CAM using Bluetooth through the mobile application to open or close the delivery box.
9. The ESP32-CAM shall control an electric latch to lock and unlock the delivery box.
10. The ESP32-CAM shall automatically relock the delivery box after a predefined time interval.
11. The ESP32-CAM shall control a buzzer peripheral that activates while the delivery box is in the unlocked state.
12. The ESP32-CAM shall control an LED peripheral that indicates system status, where:

* green indicates the box is unlocked
* red indicates the box is locked

13. The user shall be able to set a PIN through the mobile application via the cloud server and the ESP32-CAM.
14. The ESP32-CAM shall interface with a keypad peripheral to receive user PIN input.
15. The ESP32-CAM shall verify the entered PIN and unlock the delivery box only if the PIN is correct.
16. The system shall be able to maintain a timestamped record of captured images and delivery box access events on the mobile application through the cloud server.
17. The system shall be able to indicate the current lock status (locked/unlocked) to the user via the mobile application through the cloud server and the ESP32-CAM.

## 4.2 Software Architecture: 
Description of the firmware design (e.g., Bare-metal Superloop, Interrupt-driven, or RTOS).

## 4.3 Flowcharts & State Machines: 
Visual diagrams mapping out the core logic, state transitions, and interrupt service routines (ISRs).

## 4.4 Key Algorithms: 
Explanations of any complex logic used (e.g., PID control loops, digital filtering, sensor fusion).

## 4.5 Development Environment: 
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

| Date | Milestone | Deliverable / Task | Duration | Progress |
|------|-----------|--------------------|----------|----------|
| Mon, Mar 30, 2026 | Project Kick-off | Project handout issued. Start forming teams and brainstorming ideas. | 1 day | Completed |
| Tue, Apr 14, 2026 | Milestone 1: Team Formation | Team formation deadline. | 1 day | Completed |
| Wed, Apr 15, 2026 | Milestone 2: Proposal Presentation | In-class proposal presentation. | 1 day | In Progress |
| Mon, Apr 20, 2026 | Checkpoint A: Wiki/Page Setup | Team project page on the course wiki must be created and populated with the approved proposal. | 5 days | In Progress |
| Wed, Apr 29, 2026 | Milestone 3: Progress Presentation & Demo | In-class progress presentation and live demo of at least one major subsystem. | 9 days | Not Started |
| Wed, May 6, 2026 | Checkpoint B: Integration Update | Wiki update showing integration status, testing evidence, and remaining issues. | 7 days | Not Started |
| Wed, May 13, 2026 | Milestone 4: Final Demo & Presentation | Final in-class presentation, live demo, final code, and completed wiki page due. | 7 days | Not Started |
# 8. Appendices & References

## 8.1 Source Code Repository: 
Link to your GitHub/GitLab repo.

## 8.2 References: 
Links to datasheets, tutorials, academic papers, and course materials used during development.