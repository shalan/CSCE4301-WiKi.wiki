# Smart Food Freshness Monitor

| Name       | GitHub                                   |  
| ---------- | ---------------------------------------- |  
| Amal Fouda | [amalfouda](https://github.com/amalfouda)  |  
| Omar Saleh | [omaranwar1](https://github.com/omaranwar1) |

**Github Repo:** https://github.com/amalfouda/Smart-Food-Freshness-Monitor.git

# 1. The Proposal

Food waste is a growing problem in Egyptian households, made worse by rising food prices and frequent power cuts that raise refrigerator temperatures without the owner noticing. The average family discards food simply because they had no way of knowing it was spoiling until it was already too late by the time a human detects the smell, the food is gone.

The Smart Food Freshness Monitor is an embedded system that detects food spoilage before it becomes visible or smellable. It continuously monitors the gases that spoiling food releases ammonia, ethanol, and volatile organic compounds alongside temperature and humidity, and computes a live freshness score from 0 to 100. When the score drops below a critical threshold, the system immediately alerts the user through an LCD display showing the live score and freshness label. The system runs on an STM32L432KC microcontroller (NUCLEO-L432KC development board), powered by an onboard 18650 lithium battery circuit, and is designed to be placed inside or next to any food storage container.

**Proposal Slides:** [View on Canva](https://www.canva.com/design/DAHG3Of8Qoo/uljURaxH-Jk8hjjwKH2Ybg/edit)

## Project Objectives & Scope:

- Read ammonia and VOC levels continuously using MQ-135 sensor  
- Read ethanol and fermentation gases using MQ-3 sensor  
- Read temperature and humidity using DHT22 sensor  
- Allow user to select food type (meat, bread, fruit, or dairy) using a push button, loading the correct gas weight profile for that food  
- Compute a weighted freshness score (0–100) updated every 30 seconds  
- Display live score, temperature, humidity, freshness label, and active food mode on LCD 16×2  
- Self calibrate in clean air and store baseline to EEPROM  
- Power the system from an 18650 lithium cell via a TP4056 charge module and MT3608 boost converter, providing 5V to the ESP32 without requiring a power bank or external adapter

## Food Type Threshold Reference Table

The freshness score algorithm loads a different gas weight profile depending on the selected food type. The thresholds below are grounded in published food science literature and sensor characterization studies, and define what the MQ-135 (ammonia/VOCs), MQ-3 (ethanol), and DHT22 (temperature/humidity) are expected to read at each freshness stage inside a small sealed enclosure for a time suggested as 20 min.

| Food | Primary Spoilage Gases | MQ-135 Fresh (ppm) | MQ-135 Borderline (ppm) | MQ-135 Spoiled (ppm) | MQ-3 Fresh (ppm) | MQ-3 Borderline (ppm) | MQ-3 Spoiled (ppm) | Safe Temp | Danger Temp | Safe RH | Danger RH |  
|------|----------------------|-------------------|------------------------|---------------------|-----------------|----------------------|-------------------|-----------|-------------|---------|-----------|  
| **Meat** | NH₃, TMA, H₂S, amines | < 25 | 25–100 | > 100 | < 10 | 10–50 | > 50 | ≤ 4 °C | > 4 °C | 75–85% | > 85% |  
| **Bread** | Ethanol (yeast), mold VOCs | < 50 | 50–150 | > 150 | < 20 | 20–100 | > 100 | 15–20 °C | > 25 °C | < 75% | > 85% |  
| **Fruit** | Ethanol, acetaldehyde, esters | < 50 | 50–150 | > 150 | < 30 | 30–150 | > 150 | 0–13 °C | > 20 °C | 80–95% | < 70% or > 95% |  
| **Dairy** | Ethanol, acetaldehyde, DMS, NH₃ | < 30 | 30–100 | > 100 | < 15 | 15–80 | > 80 | ≤ 4 °C | > 7 °C | 85–90% | > 90% |

### Sensor Weight Profile per Food Type

The weighted freshness score is computed as: `score = w_MQ135 × s_MQ135 + w_MQ3 × s_MQ3 + w_Temp × s_Temp + w_RH × s_RH`

| Food | w_MQ135 (NH₃/VOC) | w_MQ3 (Ethanol) | w_Temp | w_RH | Primary Reasoning |  
|------|-------------------|-----------------|--------|------|-------------------|  
| **Meat** | 0.50 | 0.15 | 0.25 | 0.10 | NH₃/amines are the canonical spoilage marker (TVB-N ≤ 15 mg/100 g, GB 2707); temperature governs bacterial doubling rate (USDA 4 °C Danger Zone) |  
| **Bread** | 0.15 | 0.25 | 0.20 | 0.40 | Mold dominates spoilage; RH > 85% is the strongest predictor; yeast-ethanol is secondary |  
| **Fruit** | 0.20 | 0.45 | 0.25 | 0.10 | Climacteric fruits emit ethanol as they overripen; MQ-3 is the most accessible overripeness marker; temperature sets respiration rate (Q₁₀ ≈ 2–3) |  
| **Dairy** | 0.30 | 0.35 | 0.30 | 0.05 | Ethanol and acetaldehyde rise ~81% at consumer rejection threshold (7.3 log CFU/mL); NH₃ appears late; temperature is the dominant kinetic driver (≤ 4 °C rule) |

> **Sources:** TVB-N thresholds from Chinese National Standard GB 2707 and Bekhit et al. (Meat Science, 2021); meat headspace NH₃ from Nastiti et al. (Food Research, 2023) — 42 ppm NH₃ at chicken spoilage; TVOC fuzzy boundaries from E-Sniffer (IIETA, 2025); milk VOC rejection data from MDPI Beverages (2023); bread mold thresholds from Puratos Group and PMC7824337; fruit ethanol from Postharvest Biology and Technology (ethanol vapor 250–500 ppm range); USDA FSIS Danger Zone (40–140 °F); MQ-135 and MQ-3 sensitivity ranges from Hanwei datasheets.

# Milestone Update — Current Design Status & Implementation Progress

## Current Design Status

The system is built around the **STM32L432KC (NUCLEO-L432KC)** running at 80 MHz with FreeRTOS CMSIS-RTOS v2. All core hardware is wired and confirmed functional. The freshness scoring pipeline is fully implemented and producing correct results across all four food modes.

## Implementation Progress

**Working and confirmed on hardware:**

- MQ-135 (NH₃/VOC) and MQ-3 (ethanol) sensors reading continuously via ADC1 DMA circular buffer  
- LCD 16×2 via PCF8574 I2C backpack — showing food mode, FRESH/WARN/SPOIL status, score percentage, and live PPM estimates for both sensors  
- Push button cycling through MEAT / BREAD / FRUIT / DAIRY modes with interrupt-driven debounce  
- Freshness score computed every 5 seconds using a sigmoid-based weighted scoring algorithm  
- Score correctly differentiates modes: hand sanitizer (ethanol) drops BREAD to SPOIL but leaves MEAT as FRESH — matching the food science rationale that ethanol is not a meat spoilage indicator

**Scoring algorithm — what was implemented:**

The score is computed as `score = 100 − Σ(sensor_spoilage × weight)`. Each sensor's raw ADC reading is passed through a logistic (sigmoid) curve centred between the fresh and borderline PPM thresholds from the reference table, giving ~5% spoilage at the fresh boundary and ~95% at the spoil boundary. The weighted sum uses per-food profiles from the literature table.

Temperature and RH weights are currently set to zero pending DHT22 integration. The weight budget is redistributed proportionally between the two gas sensors to keep scores on the correct scale — for example MEAT runs at 77% MQ-135 / 23% MQ-3 (preserving the 50:15 literature ratio) until temperature (25%) and RH (10%) are restored.

MQ-135 calibration was adjusted after bench testing: the sensor's observed ADC ceiling is ~200 counts is used to map the sensor's actual dynamic range onto the PPM scale.

**Pending:**

- DHT22 temperature and humidity: sensor is wired (PA5, 2kΩ pull-up, 3.3V), driver is implemented, but sensor reading are wrong could be related to a faulty sensor or a code change. This edit is pending for the next milestone.
- Once DHT22 is working: restore full weight table including temperature and RH contributions

## Diagrams

![Board and Sensor Connections](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/Image%20of%20the%20connections%20of%20board%20and%20sensors.jpeg)

## Photos & Demo Media

**Hardware connections:**

![Board and Sensor Connections](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/Image%20of%20the%20connections%20of%20board%20and%20sensors.jpeg)

**Demo videos:**

- [Changing Food Modes Demo](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/Changing%20Food%20Modes%20Demo.mp4)
- [Spoiled Dill](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/Spoiled%20Dill.mp4)

---

# 2. System Architecture

## 2.1 High-Level Block Diagram:

![Block Diagram](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/image-1.png)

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

![Timeline](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/image-3.png)

# 8. Appendices & References

## 8.1 Source Code Repository:   
Link to your GitHub/GitLab repo.

## 8.2 References:   
Links to datasheets, tutorials, academic papers, and course materials used during development.

[1] Y. Xu, Z. Liu, J. Lin, J. Zhao, N. D. Hoa, N. V. Hieu, A. A. Ganeev, V. Chuchina, A. Jouyban, D. Cui, Y. Wang, and H. Jin, "Integrated Smart Gas Tracking Device with Artificially Tailored Selectivity for Real-Time Monitoring Food Freshness," *Sensors*, vol. 23, no. 19, p. 8109, Sep. 2023. [Online]. Available: https://doi.org/10.3390/s23198109

[2] H. Jayan, R. Zhou, C. Sun, C. Wang, L. Yin, and X. Zou, "Intelligent Gas Sensors for Food Safety and Quality Monitoring: Advances, Applications, and Future Directions," *Foods*, vol. 14, no. 15, p. 2706, Aug. 2025. [Online]. Available: https://doi.org/10.3390/foods14152706

[3] D. M. G. Preethichandra, M. D. Gholami, E. L. Izake, A. P. O'Mullane, and P. Sonar, "Conducting Polymer Based Ammonia and Hydrogen Sulfide Chemical Sensors and Their Suitability for Detecting Food Spoilage," *Advanced Materials Technologies*, vol. 8, p. 2200841, Nov. 2022. [Online]. Available: https://doi.org/10.1002/admt.202200841  
