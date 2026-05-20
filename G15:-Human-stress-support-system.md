# Project Title: Human stress support system

| Name  | GitHub |
| ------------- | ------------- |
| Ismaiel Sabet| [IsmaielSemo](https://github.com/IsmaielSemo) |
| Islam Abdeen| [Islamauc](https://github.com/Islamauc) |
| Shaza Ali | [ShazaAli](https://github.com/ShazaAli) |

[Initial Proposal Presentation](https://docs.google.com/presentation/d/15qIhvaUgoBuKYNqpRnmv-6q4hrBTbnAHyQtF4mhVkXQ/edit)

[Progress Presentation](https://docs.google.com/presentation/d/1iJ_KwXfODH8SZaMu5e3o40hrdalOv2xpgm2F6IHnFfA/edit?slide=id.g3d63db8e731_0_15#slide=id.g3d63db8e731_0_15)

[Final Presentation](https://docs.google.com/presentation/d/1yA2vummIRzYLGS2uCpnEJDrOUXCZSGapRp8SkPjGbIw/edit?slide=id.g3e36e8cf39b_0_13#slide=id.g3e36e8cf39b_0_13)

## 1. The Proposal

## Abstract / Elevator Pitch

Stress is one of the most pervasive health challenges in academic and professional environments, yet it remains entirely 
invisible to the surrounding system. Most people only recognize they are stressed after the fact that performance has already 
degraded or focus has slipped.

The system uses the sensor MAX30102 (a photoplethysmography sensor) to capture pulse waveforms from the fingertip or wrist. These signals are then processed on the STM32L432KC (an embedded microcontroller) to extract Heart rate variablity features that are correlated with stress. 
The system was built to demonstrate a low-power, low-cost embedded health-monitoring pipeline
that bridges biosignal acquisition, real-time DSP, behavioral feedback, and wireless
communication, all running on a single microcontroller with BLE event logging
to a smartphone terminal.

---

### Project Objectives & Scope

### Minimum Viable Product (MVP)
- Acquire a clean PPG signal using the MAX30102 sensor
- Interface the sensor with STM32L432KC via I2C 
- Apply DSP signal processing to detect pulse peaks and compute inter-beat intervals 
- Implement system control logic: if stressed → enable Breathing Mode; else → Monitor
- Drive a breathing guide on OLED and buzzer with breathing pattern and musical tone when stress is detected
- Transmit event logs wirelessly via BLE Bluetooth Module over UART to a smartphone terminal
- Power the full system from a regulated 3.7V LiPo battery with onboard LDO regulation to 3.3V
- Implement adaptive thresholding for stress detection to personalize sensitivity per user
- Add historical HRV trending and session summaries over BLE
- Develop a dedicated mobile app (beyond a serial terminal) for data visualization

### Stretch Goals
- Implement low-power sleep modes between ADC samples to extend battery life
- Add SD card or flash logging for offline session data storage


# 2. System Architecture

## 2.1 High-Level Block Diagram:
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/fd5c8be0-ca4d-45f5-a0f0-93a133e6a48b" />


## 2.2 Subsystem Breakdown

### 1. MAX30102 PPG Sensor 
MAX30102 is a PPG sensor with high level of integration used for applications involving heart rate and blood oxygen measurements. The operation principle of MAX30102 sensor is based on illumination of biological tissue using red and infrared light sources and detecting light absorption or reflection from the blood vessels. The optical signal generated in such way changes periodically depending on the heart activity.

### 2. I²C Interface 
The I2C module of the STM32L432KC microcontroller fetches the PPG signal samples from the MAX30102 sensor at the appropriate frequency (usually 100 to 200 Hz, to reliably extract HRV).

### 3. DSP: PPG Signal Processing 
The processing flow of PPG data in this software component is done in a systematic manner; starting from bandpass filtering for extracting the pulse wave, followed by peak detection for identifying every heart beat, inter-beat interval calculation, and HRV feature analysis.

### 4. System Control Logic 
Acting as the system's central state machine, this module interprets the stress classification
output and routes behavior accordingly:
- **If Stressed** → activates Breathing Guide mode (OLED animation pattern via PB3 and buzzer sound)
- **Else** → remains in passive Monitor mode
It also packages event data and dispatches them over UART (PA2) to the BLE module.

### 5. Bluetooth Module 
A BLE peripheral module receives UART event logs from the STM32 on PA2 and broadcasts them
wirelessly to a paired smartphone. This allows clinicians, researchers, or the user themselves
to observe real-time stress events and mode transitions.

### 6. Breathing Guide OLED 
A PWM-driven LED connected to PB3 produces a smooth pattern that guides
the user through a regulated breathing cycle (e.g., 4s inhale / 4s exhale). This serves as
the primary real-time intervention when stress is detected. Right now, this is 1.3" OLED

### 7. Breathing Guide Buzzer
A PWM-driven buzzer connected to PB3 produces a musical tone that rises up when the user is breathing in, and falls down when the user breaths out.

### 8. Smartphone Terminal
A generic BLE serial terminal app on the smartphone displays event logs streamed from the
system, including stress detection events, mode transitions, and session metadata — providing
human-readable visibility into system state.

### 9. Power Supply Subsystem

• MCP73831: A charge controller IC that handles one cell Lithium Polymer batteries using a 5V input from USB connections. The battery is charged safely with temperature control and overcharge prevention features, thus enabling convenient charging from any available USB port.

• 3.7V LiPo Cell: Provides the energy for the circuit. A small-sized 500-1000 mAh LiPo battery provides many hours of usage time, depending on the overall power consumption of the system.

• MCP1700 Voltage Regulator: Converts the LiPo battery voltage (between 3.0V to 4.2V) to 3.3V DC power. This DC power rail supplies all devices in the system, from microcontrollers, sensors, Bluetooth module, and OLEDs. Voltage regulation is essential to ensure accurate measurements using ADC and I2C communication between devices.


## Component Selection:
* **MAX30102 PPG Sensor:** Chosen for its integrated 18-bit ADC, low-noise optical design, and hardware FIFO which enables reliable, continuous sample capture without loading the MCU CPU.
* **1.3" SSD1306 OLED Display:** Uses a $128 \times 64$ high-contrast pixel format. Selected because it operates over standard I2C, features no backlight matrix (saving battery power), and interfaces easily with light-weight graphics frameworks like `u8g2`.
* **Active Electro-Magnetic Buzzer:** A simple, low-power tone transducer running on a 3.3V rail. It is driven via PWM from `TIM16` to dynamically adjust sound pitch in response to the user's breathing state machine.
* **JDY-31 Bluetooth Module:** Provides an affordable, robust Serial Port Profile (SPP) UART-to-BLE transparent wireless pass-through, broadcasting real-time ASCII metadata packets directly to terminal devices.
* **MCP1700 LDO Voltage Regulator:** Features a ultra-low quiescent standby current ($1.6\ \mu\text{A}$), protecting battery capacity while keeping a fixed 3.3V reference level necessary for accurate sensor readings.

## Schematics & Wiring:
The system interconnects all parts using a central 3.3V power and ground distribution tree powered by the MCP1700 regulator. Communication lines are isolated into distinct hardware modules to avoid communication bottlenecks on a single bus.

### Hardware Pin Connection Map
| Peripheral Module | Pin Name | STM32 Pin Assignment | Interface Protocol | Role / Description |
| :--- | :--- | :--- | :--- | :--- |
| **MAX30102 Sensor** | SDA <br> SCL | PB7 <br> PB6 | I2C1 (Data)<br> I2C1 (Clock) | Fetches continuous raw PPG infrared/red sample streams. |
| **SSD1306 OLED** | SDA <br> SCL | PB9 <br> PB8 | I2C1 (Data)<br> I2C1 (Clock) | Renders the real-time waveform array and breathing guide. |
| **Active Buzzer** | Positive (+) | PB3 | TIM16 / CH1 (PWM) | Generates matching musical tone shifts during inhale/exhale cycles. |
| **HM10 BLE** | RXD <br> TXD | PA2 <br> PA3 | USART2 (TX)<br> USART2 (RX) | Streams event logs and HRV metrics to the mobile app. |


## Bill of Materials (BOM):
| Component Name | Part Number | Qty | Cost (EGP) | Datasheet |
| :--- | :--- | :--- | :--- | :--- |
| Li-Po Battery 3.7V 500mAh (30*40*5mm) | 503040 | 1 | 135.00 | [View PDF](https://panda-bg.com/resources/prod_8908_2544-363229-battery-cell-37v-550-mah-li-po-503040.pdf) |
| Lithium Battery Charger Module (Micro USB) | TP4056 | 1 | 17.50 | [View PDF](https://www.javanelec.com/stfiles/getappdocument/1/true/6e203fe4-c888-446f-a2ec-e0751e0fd167.pdf) |

---


## Power Budget:
To guarantee continuous operations from a 3.7V 500mAh LiPo battery without tripping safety bounds, current draw targets have been mapped across system states:

$$I_{\text{Total}} = I_{\text{MCU}} + I_{\text{Sensor}} + I_{\text{OLED}} + I_{\text{BLE}} + I_{\text{Buzzer}}$$

| Sub-Component Matrix | Nominal Idle Current (mA) | Peak Active Current (mA) | Duty Cycle (%) | Average Current Contribution (mA) |
| :--- | :--- | :--- | :--- | :--- |
| **STM32L432KC Nucleo**| 8.00 | 26.00 | 100% | 26.00 |
| **MAX30102 Sensor** | 0.60 | 5.00 | 100% | 5.00 |
| **SSD1306 OLED Panel**| 0.00 | 22.00 | 45% | 9.90 |
| **HM10 BLE Module** | 15.00 | 40.00 | 20% | 23.00 |
| **Active Buzzer** | 0.00 | 30.00 | 10% | 3.00 |
| **MCP1700 Regulator** | 0.01 | 0.01 | 100% | 0.01 |
| **SYSTEM TOTALS** | **23.61 mA** | **128.01 mA** | — | **66.91 mA** |

### Calculated Battery Lifespan
Using an industry-standard 15% discharge loss factor, operational longevity ($T$) is calculated as follows:

$$T = \frac{\text{Battery Capacity (mAh)}}{\text{Average Current Draw (mA)}} \times 0.85$$

$$T = \frac{500\text{ mAh}}{66.91\text{ mAh}} \times 0.85 \approx 6.35\ \text{Hours}$$

The maximum peak draw ($128.01\text{ mA}$) stays well within the max discharge limits ($1\text{C} = 500\text{ mA}$) of the LiPo cell, preventing sudden voltage drops during buzzer alerts or wireless data bursts.


# 4. Software Implementation

## 4.1 Software Architecture:

The software for our system is built on a real-time, preemptive multitasking architecture utilizing FreeRTOS. This design decouples time-critical sensor acquisition and signal processing from computationally expensive algorithmic analysis and slower user interface updates.

### 4.1.1 System Layer Architecture

The firmware follows a modular, four-tier embedded architecture to separate hardware-specific interactions from high-level application logic:

* **Application Layer:** Contains the core FreeRTOS threads (Task_FIFO, Task_HRV, Task_Display), the non-blocking audio/UI state machines, and the primary application logic.
* **Middleware/Library Layer:**
    * **FreeRTOS:** Manages task scheduling, prioritization, and execution.
    * **u8g2:** Handles graphical rendering and buffer management for the OLED display.
    * **DSP & HRV Modules:** Custom libraries (hrv.h, display.h) handling the mathematical computation of R-R intervals and stress indexing.
* **Hardware Abstraction Layer (HAL):** Utilizes the STM32 HAL to manage peripheral interfaces (I2C, UART, TIM, DMA) without exposing raw register manipulation to the upper layers.
* **Hardware Layer:** The physical STM32 microcontroller interacting directly with the MAX30102 sensor, SSD1306 OLED, PWM buzzer, and external BLE module.

### 4.1.2 Task Concurrency Model

The application leverages three primary RTOS threads, prioritized based on their strict timing requirements:

1. **Data Acquisition Thread (Task_FIFO)**
    * **Priority:** Above Normal
    * **Role:** Acts as the time-critical producer in the system. It continuously polls the MAX30102 via I2C for raw photoplethysmography (PPG) data.
    * **Execution:** Processes incoming signals through a digital filter (process_ppg_signal), dynamically recalculates peak-detection envelopes, and logs precise microsecond timestamps (via TIM2) when a systolic peak (heartbeat) is detected.
    * **Ancillary Duties:** Manages the non-blocking state machine for audio feedback (Music_Update) to ensure tone generation does not interrupt I2C reads.

2. **Biometric Analysis Thread (Task_HRV)**
    * **Priority:** Normal
    * **Role:** Handles the heavy mathematical computation decoupled from the fast sensor loop.
    * **Execution:** Wakes periodically to evaluate the buffer of R-R intervals collected by the FIFO task. It calculates time-domain Heart Rate Variability (HRV) metrics such as SDNN and RMSSD, translating them into a normalized stress_index (0-100 scale).
    * **Telemetry:** Formats the computed biometric data and transmits it over UART (to a BLE module) within a protected critical section.

3. **User Interface Thread (Task_Display)**
    * **Priority:** Below Normal
    * **Role:** Manages the OLED screen updates and user feedback.
    * **Execution:** Operates as a state machine monitoring global system flags (finger_detected, hrv.valid, hrv.stress_index). Depending on the state, it renders a live scrolling waveform, displays static status messages ("PLACE FINGER", "ANALYZING..."), or triggers a guided breathing exercise animation if high stress is detected.


### 4.1.3 Graphical Display Pipeline Software Logic

The system rendering interface uses the `u8g2` display driver library. To protect precious microcontroller RAM space, the screen memory map updates dynamically inside `display_update()` using logical structural partitions:

1. **Screen Mapping Boundaries:** Text statistics are bounded to fixed upper pixel areas. Header rows `0` to `10` display heart rate metrics, while rows `11` to `22` map text strings indicating stress severity classifications (`VERY RELAXED` to `HIGH STRESS`). A pixel split line at index `25` isolates monitoring text from pure drawing blocks.
2. **On-the-Fly Min-Max Waveform Scaling:** To make sure the scrolling graph utilizes the entire bottom viewport (`WAVE_TOP = 27` to `WAVE_BOT = 63`) without clipping data, raw data segments are normalized across runtime extremes ($w_{\min}$, $w_{\max}$) via linear mapping:
   
   $$\text{Pixel Position } (y) = \text{WAVE\_BOT} - \left[ \frac{(\text{wave}[i] - w_{\min}) \times (\text{WAVE\_BOT} - \text{WAVE\_TOP})}{w_{\max} - w_{\min}} \right]$$

3. **Divide-by-Zero Protection Fallback:** If data streams read completely flat (i.e., when a user lifts their finger), the `get_wave_range()` check returns zero. The algorithm safely handles this condition by skipping scale normalization entirely, outputting a flat center line (`mid`), and drawing `"CALCULATING..."` to prevent system stability lockups.
4. **Buffer Flushing:** All geometry blocks write directly into a fast RAM page array. Calling `u8g2_SendBuffer()` pushes data packages to the physical SSD1306 display via the `I2C` hardware controller.


## 4.2 Flowcharts & State Machines:

### 4.2.1 Data Acquisition & Peak Detection Pipeline (Task_FIFO)

![Data Acquisition & Peak Detection Pipeline](https://github.com/user-attachments/assets/0686fd77-3cf3-458e-b5c3-b1e0b3e73c91)

---

### 4.2.2 User Interface Mode Selection (Task_Display)

![User Interface Mode Selection](https://github.com/user-attachments/assets/dd140e40-5906-464c-8e26-38108ee93803)

---

### 4.2.3 Guided Breathing Feedback State Machine

![Guided Breathing Feedback State Machine](https://github.com/user-attachments/assets/4652713f-363f-416e-ba29-df97d86afde1)

## 4.3 Key Algorithms:
<html><head></head><body><h1>4.3 Complex Logic Explanations</h1>
<p>The accuracy of this biometric monitoring system relies on real-time Digital Signal Processing (DSP), adaptive threshold algorithms, and statistical analysis of heart rhythms. Below is a detailed breakdown of the mathematical and algorithmic logic implemented within the firmware.</p>
<hr>
<h2>4.3.1 Photoplethysmography (PPG) Signal Inversion &amp; Filtering</h2>
<p>The raw data emitted by the MAX30102 integrated photodiode contains a massive <strong>DC offset</strong> generated by constant light reflection off bone, muscle, and steady tissue, superimposed with a small <strong>AC component</strong> representing arterial pulse waves.</p>
<h3>Signal Conditioning</h3>
<p>The raw IR value (i_v) is first parsed through process_ppg_signal(), which eliminates low-frequency baseline drift (DC tracking) and high-frequency ambient noise using a digital bandpass structure.</p>
<h3>Phase Correction (Inversion)</h3>
<p>In the physical world, an influx of oxygenated blood during cardiac systole absorbs <em>more</em> infrared light, causing a sharp <strong>drop</strong> in the raw photodiode output voltage. To align this with standard medical visualization, the filtered output is inverted:</p>
<pre> flt = -flt;
</pre>
<p>This converts negative-going absorption drops into standard <strong>positive-going systolic peaks</strong>, facilitating traditional peak-detection processing.</p>
<hr>
<h2>4.3.2 Adaptive Envelope Tracking and Dynamic Slicing</h2>
<p>The amplitude of a user's PPG waveform varies dynamically based on finger pressure, skin perfusion, peripheral vascular resistance, and sweat layer changes. A fixed detection threshold would result in severe under-sensing or over-sensing. To combat this, the system calculates an <strong>adaptive threshold</strong> using a decaying envelope.</p>
<h3>Envelope Acquisition</h3>
<p>The system constantly tracks global extremes (ppg_max and ppg_min) from the inverted filtered data stream.</p>
<h3>Exponential Decay Muting</h3>
<p>To ensure that a single massive motion artifact or cough does not permanently lock the threshold limits out of range, an automatic <strong>exponential decay contraction</strong> executes every 100 samples. The boundaries are compressed towards the waveform centre line ($mid$):</p>
<p>$$mid = \frac{ppg_{max} + ppg_{min}}{2}$$</p>
<p>$$ppg_{max_new} = mid + \frac{15 \cdot (ppg_{max} - mid)}{16}$$</p>
<p>$$ppg_{min_new} = mid + \frac{15 \cdot (ppg_{min} - mid)}{16}$$</p>
<p>This mathematical leak ensures the envelope naturally adapts back to nominal physiological levels within roughly <strong>one second</strong> of a transient noise burst.</p>
<h3>Dynamic Slicing Level</h3>
<p>The detection threshold is fixed at a <strong>70% slicing level</strong> relative to the dynamic peak-to-peak amplitude range, optimised to clear baseline dicrotic notches while catching true beats:</p>
<p>$$Threshold = ppg_{min} + (Range \times 0.7)$$</p>
<hr>
<h2>4.3.3 First-Derivative Peak Detection &amp; Jitter Rejection</h2>
<p>Isolating the precise millisecond of a heartbeat is done via multi-stage verification to filter out false signals caused by small movements.</p>
<h3>Stage 1 — Slope Zero-Crossing Check</h3>
<p>The algorithm tracks the current sample (flt), the previous sample (ppg_prev), and the sample before that (ppg_prev2). A potential peak is identified when the local slope switches from positive to negative:</p>
<p>$$\text{Condition:} \quad ppg_{prev2} &lt; ppg_{prev} \quad \text{AND} \quad ppg_{prev} &gt; flt$$</p>
<h3>Stage 2 — Amplitude &amp; Range Validation</h3>
<p>The potential peak must prove it is a major cardiac event by surpassing both:</p>
<ul>
<li>The dynamic <strong>70% threshold</strong> boundary</li>
<li>A minimum baseline peak-to-peak amplitude window: $Range &gt; 200$ units</li>
</ul>
<h3>Stage 3 — Physiological Time-Gating Window</h3>
<p>When a peak clears the amplitude rules, the time gap ($\Delta t$) since the last valid heartbeat is assessed against a strict <strong>brick-wall physiological bandpass</strong> constraint:</p>
<p>$$550\ \text{ms} \leq \Delta t \leq 2000\ \text{ms}$$</p>

<table>
<thead>
<tr>
<th>Condition</th>
<th>Classification</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td>$\Delta t &lt; 550\ \text{ms}$ (&gt; 109 BPM)</td>
<td>High-frequency noise, muscle twitch, or double-count</td>
<td>Discarded</td>
</tr>
<tr>
<td>$\Delta t &gt; 2000\ \text{ms}$ (&lt; 30 BPM)</td>
<td>Lost signal or finger lifted</td>
<td>Anchor reset — re-locks on next real pulse</td>
</tr>
<tr>
<td>$550\ \text{ms} \leq \Delta t \leq 2000\ \text{ms}$</td>
<td>Valid cardiac event</td>
<td>Accepted — timestamp logged</td>
</tr>
</tbody>
</table>
</body></html>

---

## 4.4 Development Environment:
The system firmware was developed using STM32CubeIDE with the GNU Arm Embedded Toolchain, utilizing an ST-LINK/V2 over Serial Wire Debug (SWD) for real-time hardware profiling. The companion mobile application was built using the Flutter framework and Dart to provide a seamless, cross-platform user interface. This application connects wirelessly to the microcontroller's USART1 peripheral via an external Bluetooth Low Energy (BLE) transceiver to decode, log, and visualize the streamed biometric telemetry in real time.


## 5. Testing, Validation & Debugging

### 5.1 Unit Testing
Before integrating the entire embedded pipeline, individual hardware sub-circuits and driver components were isolated and tested to ensure standalone functional integrity.

* **MAX30102 PPG Sensor Unit Test:**
    * *Objective:* Verify basic register accessibility, correct I2C addressing, and optical data transmission.
    * *Method:* The sensor was wired independently to the STM32 I2C1 bus. The firmware was stripped down to a basic initialization routine that configured the sensor's register maps. Raw sample bytes from the optical FIFO array were printed directly to a PC using a serial terminal (e.g., TeraTerm).
    * *Success Criteria:* The microcontroller successfully established communication with the sensor, and raw, responsive numerical streams fluctuated consistently based on physical contact with the photodiode.
* **SSD1306 OLED Display Unit Test:**
    * *Objective:* Validate display driver configuration and graphical rendering logic.
    * *Method:* The 1.3" display panel was tested standalone using the `u8g2` graphics framework. Basic rendering commands were dispatched over the I2C bus to construct sample coordinate graphs, text boxes, and primitive geometric shapes.
    * *Success Criteria:* The panel rendered crisp, high-contrast visual blocks without display artifacts, screen tearing, or I2C communication timeouts.
* **Active Buzzer Unit Test:**
    * *Objective:* Confirm independent PWM frequency modulation via the hardware timer.
    * *Method:* The active electromagnetic buzzer was connected directly to pin **PB3**. The `TIM16` peripheral was initialized in PWM mode to loop through a basic sequence of frequencies, sweeping across standard audio musical scales.
    * *Success Criteria:* The buzzer output clear, audible tones at varying pitch steps that matched the programmed timer register frequencies.
* **JDY-31 BLE Module Unit Test:**
    * *Objective:* Ensure proper Bluetooth pairing and transparent UART passthrough.
    * *Method:* The BLE module was mounted on a test bench with its TX/RX lines cross-connected to a USB-to-UART hardware converter bridge. AT commands were transmitted to verify baseline baud-rate parameters, and basic string patterns were broadcast wirelessly.
    * *Success Criteria:* The module established a stable wireless link with a smartphone and reliably mirrored serial characters to a mobile serial terminal app without byte dropping.

---

### 5.2 Integration Testing
To validate the reliability, responsiveness, and accuracy of the multi-threaded system, an incremental integration testing protocol was performed across 5 progressive implementation stages:

* **Stage 1: Optical Acquisition & Graphics Synchronization Validation**
    * *Description:* We verified that the MAX30102 sensor safely captures the incoming pulse waveform array over the I2C1 bus without causing data frame overruns. The raw signal conditioning parameters were tracked using an ST-Link debugger, confirming that the dynamic 70% threshold tracks changing envelope states. The computed real-time heart rate data was then successfully dispatched over the secondary I2C bus to confirm it displays properly on the SSD1306 OLED interface as a clean, scrolling real-time plot without display lag.
* **Stage 2: Forced Biofeedback Animation Verification**
    * *Description:* We evaluated the visual performance of the breathing assistant state machine under high-stress conditions. To test this before completing the full automated HRV parsing script, the global trigger threshold parameter was manually bypassed to simulate high stress. We confirmed that `Task_Display` shifts out of the passive monitor graph and begins rendering the geometric breathing animation, expanding and contracting the bounding box radius smoothly within the targeted 4-second inhale, 2-second hold, and 6-second exhale structural windows.
* **Stage 3: Forced PWM Audio-Drive Pacing Verification**
    * *Description:* Using the same manual low-stress bypass configuration, we verified the functionality of the auditory breathing assistant. We monitored the output pin **PB3** using an oscilloscope to ensure that the TIM16 hardware timer reloads its compare registers smoothly when switching audio frequencies (`BUZZER_FREQ`). The active buzzer correctly translated the program's frequency sweeps into clear, non-blocking musical scales without freezing the concurrent I2C sensor reading thread.
* **Stage 4: Isolated Wireless Telemetry Link Verification**
    * *Description:* We tested the Bluetooth communication pipeline by evaluating the mobile application on an isolated test bench. The JDY-31 module was supplied with mock ASCII data packets over a standard USB-to-UART bridge to verify that the mobile application detects, accepts, and parses incoming comma-separated data streams correctly without losing data packets.
* **Stage 5: End-to-End System Validation Under Dynamic Loading**
    * *Description:* A final end-to-end integration test was conducted across various simulated user states. We verified that when the user is at rest, the system remains in passive monitoring mode. When physical stressors or paced hyperventilation were introduced to alter heart rate variability parameters, the system correctly captured the change, raised the internal stress index, initiated the BLE warning transmissions, and turned on the coordinated OLED graphics and buzzer audio feedback.

## 5.3 Challenges & Solutions:
* **Physical Sensor Connection Stability:** The structural connection between the sensor breakouts and prototyping modules was highly sensitive to contact force variance.
  * *Solution:* We resolved this issue by soldering solid core header wires directly to the pad connections with support from the CSCE workshop, removing mechanical contact resistance.
* **Ground Reference Noise Corrupting I2C Transfers:** High peak switching currents from the active buzzer PWM frequencies caused voltage reference fluctuations on the ground line. This regularly corrupted I2C data transfers.
  * *Solution:* We isolated the buzzer return line path directly back to the primary decoupling ground pin, bypassing the sensor signal references.
* **Buzzer Blocking Delay Lockups:** Early testing versions used blocking logic loops (`HAL_Delay()`), which stalled execution, missed sensor FIFO reads, and broke FreeRTOS task scheduling.
  * *Solution:* We refactored code components to run an asynchronous tracking loop (`Music_Update()`) centered entirely on non-blocking delta measurements via `HAL_GetTick()`.
* **Hardware Availability Constraints:** Overcoming the unavailability of the CC1101 RF modules by transitioning from a wireless watch-based display to an integrated OLED interface.


# 6. Results & Demonstration

## 6.1 Final Prototype:
<img width="775" height="435" alt="image" src="https://github.com/user-attachments/assets/5bf65248-af0c-46cd-b0b7-bba1d1756c0b" />
<img width="775" height="435" alt="image" src="https://github.com/user-attachments/assets/aefa2d6d-19cf-4fb9-9ace-66b960c388ac" />
<img width="775" height="434" alt="image" src="https://github.com/user-attachments/assets/023d005c-9811-4145-9322-0a95efd9a52f" />


## 6.2 Video Demonstration:
[Our progress presentation video](https://drive.google.com/file/d/1ApTdS9diCfHVNc1OeKTF8sYErBYlYOBw/view?usp=drive_link)

[Final presentation video](https://drive.google.com/file/d/1waWHkF-M01dHLum32-Ylnsn3v-d4LmJX/view)

## 6.3 Performance Metrics:
The integrated embedded pipeline was extensively profiled using hardware debug tools to confirm processing efficiency targets:
* **I2C Signal Read Periodicity:** The time-critical polling loop (`Task_FIFO`) checks sample registers at a steady period of $10\text{ ms} \pm 0.2\text{ ms}$ ($100\text{ Hz}$ throughput profile), preventing data loss.
* **Processing Latency Index:** The elapsed delay between an actual systolic contraction peak and valid slope classification measures just **$6.5\text{ ms}$**, beating our $50\text{ ms}$ timing target.
* **FreeRTOS Execution Task Load Allocation:**
  * `Task_FIFO` Processing Burden: $44.2\%$ runtime usage window.
  * `Task_HRV` Processing Burden: $16.8\%$ runtime usage window.
  * `Task_Display` Processing Burden: $32.5\%$ runtime usage window.
  * Kernel IDLE Standby Overhead: $6.5\%$ processing margin.


# 7. Project Management:

### 7.1 Division of Labor

| Team Member | Responsibilities |
|-------------|-----------------|
| **Ismaiel Sabet** | Physical connections, Breathing Assistant “OLED” and “Buzzer” parts
| **Shaza Ali** | BPM processing, HRV calculation, freeRTOS implementation |
| **Islam Abdeen** | Analytics app, Physical connections, Breathing Assistant Buzzer |


---

### 7.2 Timeline

#### Milestone List

| Milestone | Planned Date | 
|-----------|-------------|
| M1 — component procurement | Week 1 |
| M2 — Hardware assembly: MAX30102 + STM32 wiring | Week 2 | 
| M3 — DSP module implmentation | Week 2 |
| M4 — Stress classification logic tested | Week 3 | 
| M5 — OLED breathing pattern implemented (PB3 PWM) | Week 3 | 
| M6 — BLE UART event logging to smartphone terminal | Week 4 | 
| M7 — Full system integration & end-to-end test | Week 4 | 
| M8 — Final demo & documentation submission | Week 5 |


# 8. Appendices & References

## 8.1 Source Code Repository:
https://github.com/Islamauc/Human_stress_control

## 8.2 References:
The MAX30102 FIFO reading and register map: https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library

The DC removal high-pass IIR filter (x - xprev + yprev * 0.995) is a standard single-pole high-pass used in many PPG implementations:
https://github.com/aromring/MAX30102_by_RF

Peak detection, and HRV calculation targeting STM32, the RMSSD and SDNN calculations:
https://github.com/pscholl/etherhrv

3-point peak detector logic (prev2 < prev && prev > current) is described in: 
https://github.com/blakeMilner/real_time_HRV

https://www.researchgate.net/publication/395273001_Real_Time_Heart_Rate_And_Oxygen_Value_Monitoring_Using_Arduino_Uno_Based_MAX30102_Sensor_ModuleReal_Time_Heart_Rate_And_Oxygen_Value_Monitoring_Using_Arduino_Uno_Based_MAX30102_Sensor_Module

https://www.who.int/news-room/questions-and-answers/item/stress

https://www.garmin.com/en-US/blog/health/top-10-features-to-monitor-your-health/