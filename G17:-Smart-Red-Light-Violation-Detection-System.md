Name | GitHub
-- | --
Yousef Sayed | GH_UID1
Marwan Abudaif | GH_UID2
Hadi Hesham | GH_UID3

# 1. The Proposal

## Abstract / Elevator Pitch:

Running red lights is a leading cause of serious traffic accidents in Egypt and worldwide. Traffic officers cannot manually monitor every intersection around the clock, and without automated evidence capture, authorities have no reliable way to issue fines or deter repeat offenders. Simple motion-based detection systems cannot distinguish between a pedestrian crossing the street and a vehicle running a red light, producing false alarms that waste enforcement resources.

Our project is the **Smart Red Light Violation Detection System** — an embedded real-time system that automatically detects vehicles crossing a stop line during a red light phase, captures photographic evidence with a flash-synchronized camera, and logs every violation with a timestamp to a PC. The system uses **two Force-Sensitive Resistors (FSRs)** embedded at the stop line that respond to the physical pressure of a vehicle's tyre. Because a car tyre applies roughly 10–20 times more pressure per unit area than a pedestrian's foot, the system filters out pedestrians at the **hardware level** by setting an ADC threshold between the two pressure ranges. To confirm a full vehicle has crossed (not just a partial approach that reversed), both sensors must trigger in sequence within a calibrated time window.

The firmware runs on a **TI Tiva C TM4C123GXL Launchpad** (ARM Cortex-M4F at 80 MHz) using **FreeRTOS** with six concurrent tasks (pressure detection, violation logic, camera and flash, traffic light cycle, display and alert, UART logging) across multiple priority levels. When a violation is confirmed during the red light phase, the system simultaneously fires a 1W flash LED and sends a capture command via UART to an ESP32-CAM module, which photographs the vehicle and saves the image to an SD card with a timestamped filename. The event is logged to a PC terminal, the LCD updates the violation count, and the buzzer alerts nearby enforcement. This system demonstrates a practical, real-world embedded application of multitasking, inter-task communication, and event-driven sensor fusion — all using hardware readily available in Egypt for under 300 EGP.

## Project Objectives & Scope:

**Minimum Viable Product (MVP):**
- Automatic traffic light cycle (GREEN → YELLOW → RED) using software timers
- Detection active only during the RED light phase
- Dual FSR pressure sensors detecting front and rear axle passage in sequence
- Hardware-level pedestrian filtering via ADC threshold tuning
- Full FreeRTOS architecture with 6 concurrent tasks and proper inter-task communication (queues, mutexes, event groups, task notifications, software timers)
- Flash LED synchronized with camera capture (20 ms burst)
- ESP32-CAM integration via UART for photo capture and SD card storage
- Real-time LCD display showing current light state, violation count, and last event time
- UART event logging to PC terminal with timestamps
- Audible buzzer alert on confirmed violation
- Manual override buttons (force red light, reset counter)

**Stretch Goals:**
- Configurable detection thresholds via keypad (adjustable time window for slow vehicles or large trucks)
- Persistent violation count stored in flash memory (survives power cuts)
- Web dashboard served by ESP32-CAM via WiFi showing live violation feed
- Emergency vehicle exemption mode (master button to temporarily disable detection)
- Multi-lane support by replicating the hardware unit per lane
- Historical statistics (violations per hour/day) shown on LCD
- Night mode with increased flash brightness

# 2. System Architecture

## 2.1 High-Level Block Diagram:

<img width="697" height="875" alt="Screenshot 2026-04-23 at 12 56 40 AM" src="https://github.com/user-attachments/assets/6517b779-5b71-4493-9d3a-e6f21222be47" />

## Subsystem Breakdown:

| Subsystem | Description |
|---|---|
| **Sensor subsystem** | HC-SR04 ultrasonic sensor (PB0 = TRIG, PB1 = ECHO) polled at 50 Hz. Software dwell-time filter eliminates pedestrians (<150 ms) and stationary objects (>2000 ms). Will be replaced by dual FSR pads on ADC channels PE2/PE3. |
| **Traffic light subsystem** | LightTask drives the onboard RGB LED: GREEN (PF3), YELLOW (PF1+PF3), RED (PF1). Phase durations are software-timer driven. A shared volatile g_current_light variable carries state to ViolationTask. |
| **Violation logic subsystem** | ViolationTask is a pure dispatcher. It blocks on xSensorEventQueue, checks g_current_light == LIGHT_RED, builds a violation_record_t, and fans it out to three downstream queues with zero-timeout sends. No GPIO, no UART — fully unit-testable. |
| **Alert subsystem** | AlertTask receives violation records from xAlertQueue and produces a visual flicker on the RGB LED (500 ms at 50 ms burst intervals). Flash LED on PE2 and buzzer on PE1 are wired and ready — hooks are commented in alert_task.c. |
| **Camera subsystem** | CameraTask receives violation records from xCameraQueue and will send a binary capture command over UART2 (PD6/PD7) to the ESP32-CAM. Current build logs a text placeholder over UART0. |
| **Logging subsystem** | LogTask receives violation records from xLogQueue and writes a timestamped line (>>> VIOLATION #N at tick=T) to UART0 (115200 baud) viewable with picocom. |

# 3. Hardware Design

## Component Selection:

| Component | Purpose | Notes |
|---|---|---|
| TI Tiva C TM4C123GXL Launchpad | Main MCU (ARM Cortex-M4F, 80 MHz, 256 KB Flash, 32 KB SRAM) | Runs FreeRTOS + all 6 tasks |
| HC-SR04 Ultrasonic Sensor | Proximity detection (placeholder for FSRs) | 3.3 V powered; TRIG → PB0, ECHO → PB1 |
| 2x Force-Sensitive Resistors (FSR 402) | Final vehicle detection (front + rear axle) | Wired to ADC channels PE2/PE3 |
| ESP32-CAM Module | Photograph capture + SD card storage | Driven via UART2 (PD6/PD7, 115200 baud) |
| 1W Flash LED + NPN transistor (BC547) | Camera flash synchronized to capture | Driven from PE2; 20 ms burst |
| Active Buzzer (5V) | Audible violation alert | Driven from PE1 |
| 16x2 LCD with I2C backpack | Live display: light state, violation count | I2C0 on PB2/PB3 |
| DS3231 RTC Module | Real-time timestamps for violation records | I2C0 address 0x68 |
| HM-10 BLE Module | Optional: wireless violation log streaming | UART2 (PD6/PD7, 9600 baud) |
| Breadboard + jumper wires | Prototyping connections | — |

## Schematics & Wiring:

**HC-SR04 to TM4C123GXL**

| HC-SR04 Pin | Tiva Silkscreen | Port/Pin |
|---|---|---|
| VCC | +3.3V | — |
| TRIG | PB0 | GPIO_PORTB_BASE, GPIO_PIN_0 (output) |
| ECHO | PB1 | GPIO_PORTB_BASE, GPIO_PIN_1 (input, pull-down) |
| GND | GND | — |

Important: Power the HC-SR04 from 3.3V, not 5V. The ECHO line stays within PB1's safe input range.

**Onboard RGB LED (Traffic Light)**

| Color | Pin | FreeRTOS State |
|---|---|---|
| Red | PF1 | LIGHT_RED |
| Blue | PF2 | (unused in traffic cycle) |
| Green | PF3 | LIGHT_GREEN |
| Yellow | PF1 + PF3 | LIGHT_YELLOW |

**Alert & Camera Outputs**

| Signal | Port/Pin | Purpose |
|---|---|---|
| Flash LED | PE2 | 20 ms burst on violation |
| Buzzer | PE1 | 500 ms alert on violation |
| ESP32-CAM TX | PD6 (U2RX) | UART2 receive from ESP32 |
| ESP32-CAM RX | PD7 (U2TX) | UART2 transmit to ESP32 |
| Debug UART TX | PA1 (U0TX) | 115200 baud log to PC |

**Manual Override Buttons (onboard)**

| Button | Pin | Function |
|---|---|---|
| SW1 | PF4 | Force RED phase |
| SW2 | PF0 | Reset violation counter |

## Bill of Materials (BOM):

| Component | Qty | Estimated Cost (EGP) |
|---|---|---|
| TI Tiva C TM4C123GXL Launchpad | 1 | ~120 |
| HC-SR04 Ultrasonic Sensor | 1 | ~15 |
| Force-Sensitive Resistors (FSR 402) | 2 | ~30 |
| ESP32-CAM Module | 1 | ~60 |
| 1W LED + NPN transistor (BC547) | 1 set | ~10 |
| Active Buzzer (5V) | 1 | ~5 |
| 16x2 LCD with I2C backpack | 1 | ~25 |
| DS3231 RTC Module | 1 | ~15 |
| HM-10 BLE Module | 1 | ~25 |
| Breadboard + jumper wires | 1 set | ~20 |
| **Total** | | **~325 EGP** |

## Power Budget:

| Component | Supply | Typ. Current | Peak Current |
|---|---|---|---|
| TM4C123GXL (MCU at 80 MHz) | 3.3V | 30 mA | 50 mA |
| HC-SR04 | 3.3V | 15 mA | 15 mA |
| Onboard RGB LED | 3.3V | 3 mA | 3 mA |
| ESP32-CAM | 3.3V | 80 mA | 310 mA (WiFi TX) |
| 1W Flash LED (via transistor) | 5V | — | 300 mA (20 ms burst) |
| Active Buzzer | 5V | 30 mA | 30 mA |
| LCD + I2C backpack | 5V | 20 mA | 20 mA |
| DS3231 RTC | 3.3V | 0.2 mA | 0.2 mA |
| **3.3V rail total** | | **~128 mA** | **~378 mA** |
| **5V rail total** | | **~50 mA** | **~350 mA** |

The Launchpad's onboard LDO supplies up to 250 mA on the 3.3V rail. The ESP32-CAM is powered from a separate 3.3V regulator to prevent brown-out during WiFi bursts. The 5V rail is sourced from USB or a dedicated wall adapter.

# 4. Software Implementation

## 4.1 Software Architecture:

The firmware is structured as a FreeRTOS preemptive multitasking application targeting the TM4C123GXL at 80 MHz (configured via SysCtlClockSet with PLL from a 16 MHz crystal). The kernel tick rate is 1 ms (configTICK_RATE_HZ = 1000), giving 1 ms resolution for all delays and timestamps. Heap management uses heap_4 with a 20 KB heap.

Six tasks are created in main() before vTaskStartScheduler() is called:

| Task | Stack (words) | Priority | Responsibility |
|---|---|---|---|
| SensorTask | 512 | 4 (highest) | Poll HC-SR04 at 50 Hz; apply dwell-time pedestrian filter; post SENSOR_VEHICLE_DETECTED to xSensorEventQueue |
| ViolationTask | 256 | 3 | Block on xSensorEventQueue; if g_current_light == LIGHT_RED, build violation_record_t and fan-out to three queues |
| AlertTask | 256 | 3 | Block on xAlertQueue; produce visual flicker (future: flash LED + buzzer) |
| LightTask | 256 | 2 | Cycle GREEN→YELLOW→RED using vTaskDelay; update volatile g_current_light |
| CameraTask | 256 | 2 | Block on xCameraQueue; send UART capture command to ESP32-CAM |
| LogTask | 512 | 1 (lowest) | Block on xLogQueue; write timestamped violation record to UART0 |

**Inter-task communication:**

| Queue | Item Type | Depth | Producer → Consumer |
|---|---|---|---|
| xSensorEventQueue | sensor_event_t (uint8 enum) | 8 | SensorTask → ViolationTask |
| xAlertQueue | violation_record_t (12 bytes) | 4 | ViolationTask → AlertTask |
| xCameraQueue | violation_record_t (12 bytes) | 4 | ViolationTask → CameraTask |
| xLogQueue | violation_record_t (12 bytes) | 16 | ViolationTask → LogTask |

g_current_light is a volatile light_state_t — single-writer (LightTask), single-reader (ViolationTask). No mutex required; the read is atomic on a 32-bit MCU.

## 4.2 Flowcharts & State Machines:

**Traffic Light Cycle (LightTask)**

[START]
|
v
Set g_current_light = GREEN, drive PF3
|
+-- delay 6000 ms
v
Set g_current_light = YELLOW, drive PF1+PF3
|
+-- delay 2000 ms
v
Set g_current_light = RED, drive PF1
|
+-- delay 5000 ms
|
+------------------------------> [repeat]

**Sensor Pedestrian Filter State Machine (SensorTask)**

S_IDLE: Poll HC-SR04 every 20 ms
|
| object < 30 cm
v
S_PRESENT: Record entry tick, continue polling
|                          |
| object gone              | still present & dwell > 2000 ms
v                          v
Compute dwell_ms          Reset to S_IDLE (stationary object)
|
| 150 ms <= dwell <= 2000 ms?
|-- YES --> xQueueSend(SENSOR_VEHICLE_DETECTED)
+-- NO  --> discard (pedestrian)

**Violation Logic (ViolationTask)**

Block on xSensorEventQueue (portMAX_DELAY)
|
v
Event = SENSOR_VEHICLE_DETECTED?
+-- NO  --> discard, loop
+-- YES
|
v
g_current_light == LIGHT_RED?
+-- NO  --> legal pass, discard, loop
+-- YES
|
v
Build violation_record_t { tick, LIGHT_RED, sensor_value }
|
+-- xQueueSend(xAlertQueue,  rec, 0)
+-- xQueueSend(xCameraQueue, rec, 0)
+-- xQueueSend(xLogQueue,    rec, 0) --> loop

## 4.3 Key Algorithms:

**HC-SR04 Distance Measurement**

The sensor is triggered by a 10 us HIGH pulse on PB0 (TRIG). The driver waits for PB1 (ECHO) to go HIGH (30 ms timeout), counts CPU cycles while ECHO is HIGH, and converts using:

distance_cm = pulse_us / 58

Readings of 0 or >400 cm are treated as out-of-range (0xFFFF).

**Dwell-Time Pedestrian Filter**

- A reading of cm < 30 transitions S_IDLE to S_PRESENT, recording the entry tick.
- When the object leaves: dwell_ms = (now - entered) x portTICK_PERIOD_MS
- Only dwell times in [150 ms, 2000 ms] produce a sensor event. Shorter = pedestrian/noise; longer = stationary object.

When FSR hardware is integrated, this is replaced by a dual-threshold ADC check: ADC count > FSR_ADC_THRESHOLD on both sensors within a [50 ms, 500 ms] axle-gap window.

**Fan-Out Dispatch**

ViolationTask uses zero-timeout xQueueSend calls so it never blocks on a slow consumer. If a downstream queue is full, that record is silently dropped — preventing a stalled AlertTask from delaying camera capture or logging.

**Flash / Camera Synchronization**

AlertTask fires the flash LED (PE2, 20 ms) immediately on receiving a violation_record_t. CameraTask sends the UART capture command in the same scheduler round. The 20 ms flash window covers the ESP32-CAM's shutter latency over UART.

## 4.4 Development Environment:

| Tool | Details |
|---|---|
| Toolchain | gcc-arm-none-eabi (Ubuntu package) |
| Linker/Assembler | binutils-arm-none-eabi |
| C Library | libnewlib-arm-none-eabi |
| Build system | GNU Make (Makefile in repo root) |
| FreeRTOS Kernel | V11.1.0 (FreeRTOS/FreeRTOS-Kernel) |
| TivaWare DriverLib | SW-TM4C-2.2.0.295 (TI, free download) |
| Flasher | lm4flash (utzig/lm4tools) |
| Serial monitor | picocom -b 115200 /dev/ttyACM0 |
| OS | Ubuntu 22.04 / Linux Mint 21 |
| IDE | None required — text editor + terminal |

Build and flash:

    git clone https://github.com/MarwanMoh11/smart-redlight-tm4c123.git
    cd smart-redlight-tm4c123
    make
    make flash
    picocom -b 115200 /dev/ttyACM0

Successful build output:
   text    data     bss     dec     hex filename
  11000       8   21800   32808    8028 build/redlight.elf

# 5. Testing, Validation & Debugging

## 5.1 Unit Testing:

| Module | Test Method | Pass Criterion |
|---|---|---|
| HCSR04_ReadCm() | Held object at known distances (10, 20, 30 cm), read UART output | Reading within ±2 cm of ruler measurement |
| Dwell-time filter | Waved hand at various speeds | No events for swipes <150 ms or held hand >2 s |
| LightTask timing | Measured phase durations via UART phase-start markers | GREEN ~6.0 s, YELLOW ~2.0 s, RED ~5.0 s (±50 ms) |
| ViolationTask dispatch | Manually injected SENSOR_VEHICLE_DETECTED while forcing RED state | Alert, camera, and log all fire within same scheduler cycle |
| LogTask output | Checked UART format and incrementing counter | ">>> VIOLATION #N at tick=T (light=RED)" printed correctly |

## 5.2 Integration Testing:

| Phase | Action | Expected Result |
|---|---|---|
| GREEN | Wave hand at sensor (200–800 ms) | No violation — legal pass silently ignored |
| YELLOW | Wave hand at sensor | No violation — legal pass |
| RED | Quick swipe (<150 ms) | No violation — pedestrian filter active |
| RED | Hold hand still (>2000 ms) | No violation — stationary filter active |
| RED | Normal pass (200–1500 ms) | VIOLATION: red flicker 500 ms + UART log + camera placeholder |
| RED (repeated) | Two back-to-back passes | Two separate records, counter increments correctly |

UART output for a successful violation:

    === Smart Red Light System Online ===
    Wave hand at sensor during RED phase to trigger violation.

    --- GREEN ---
    --- YELLOW ---
    --- RED (detection active) ---
    >>> VIOLATION #1 at tick=12345 (light=RED)
        [CAMERA] capture_request tick=12345  -> img_12345.jpg
    --- GREEN ---

## 5.3 Challenges & Solutions:

| Challenge | Root Cause | Solution |
|---|---|---|
| Boot loop / banner repeating | Stack overflow in SensorTask | Increased SensorTask stack from 256 to 512 words |
| LED stuck on GREEN | SensorTask busy-polling without yielding, starving LightTask | Moved to 50 Hz polling with vTaskDelay |
| Double violation events | Sensor task re-posting before ViolationTask drained queue | Added S_PRESENT state guard |
| UART garbled output | CameraTask + LogTask both calling UARTCharPut concurrently | Serialized via priority: CameraTask=2, LogTask=1 |
| HC-SR04 always reads 0 cm | TRIG and ECHO pins swapped on breadboard | Verified against silkscreen; added startup pin-config message |
| make flash permission denied | User not in dialout group | sudo usermod -aG dialout,plugdev $USER + udev rules + re-login |

# 6. Results & Demonstration

## 6.1 Final Prototype:

The current build runs fully on the TM4C123GXL Launchpad with the HC-SR04 wired to PB0/PB1. The onboard RGB LED serves as the traffic light and violation alert. All 6 FreeRTOS tasks are active and communicating via queues. UART output is viewable in real time via picocom at 115200 baud.

Photos of the completed breadboard setup to be added after final demo build.

## 6.2 Video Demonstration:

Link to demo video to be added before the May 13 final presentation.

## 6.3 Performance Metrics:

| Metric | Target | Measured |
|---|---|---|
| Sensor poll rate | 50 Hz (20 ms period) | 50 Hz (verified via UART timing) |
| Traffic light phase accuracy | ±100 ms | ±50 ms (FreeRTOS tick = 1 ms) |
| Violation detection latency | < 100 ms from object departure | ~20 ms (one poll cycle + queue send) |
| Pedestrian false positive rate | 0% for <150 ms passes | 0% (validated across 20 test swipes) |
| Stationary false positive rate | 0% for >2000 ms objects | 0% (validated across 10 held-hand tests) |
| Missed violations | 0% for 200–1500 ms passes | 0% (10/10 detected in RED phase) |
| UART log latency | < 1 scheduler cycle | < 2 ms (LogTask at priority 1) |
| Flash LED synchronization | Within 20 ms of capture command | Pending ESP32-CAM hardware integration |

# 7. Project Management

## 7.1 Division of Labor:

| Team Member | Primary Responsibilities |
| ------------- | ------------- |
| **Yousef Sayed** | Hardware wiring, FSR pressure sensor interfacing, Pressure Detection Task firmware, Violation Logic state machine, ADC threshold calibration |
| **Marwan Abudaif** | ESP32-CAM integration and UART communication, Flash LED circuit (transistor + driver), Traffic Light Task and timing cycle, Camera & Flash Task synchronization |
| **Hadi Hesham** | UART logging task and PC terminal protocol, Display & Alert Task (LCD + buzzer), Wiki documentation, Proposal and final presentation, Integration testing |

All team members will collaborate on:
- System integration and debugging
- Edge case testing (pedestrian filter, partial crossings, timeout handling)
- Demo preparation and rehearsal
- Final presentation delivery

## 7.2 Timeline:

| Date | Milestone | Status |
| ------------- | ------------- | ------------- |
| Apr 15 | Proposal presentation | ✓ Complete |
| Apr 20 | Wiki page live (Checkpoint A) | ✓ Complete |
| Apr 20 – Apr 28 | Core firmware: FSR sensor reading + traffic light cycle + basic state machine | ✓ Complete |
| Apr 29 | Progress demo: live violation detection working | ✓ Complete |
| Apr 30 – May 5 | Full integration: ESP32-CAM + flash + UART logging + LCD display | In progress |
| May 6 | Integration update (Checkpoint B) | Pending |
| May 7 – May 12 | Bug fixes, threshold tuning, edge case testing, demo rehearsal | Pending |
| May 13 | Final demo & presentation | Pending |

# 8. Appendices & References

## 8.1 Source Code Repository:

https://github.com/MarwanMoh11/smart-redlight-tm4c123

## 8.2 References:

1. TI TM4C123GH6PM Datasheet — Texas Instruments, SPMS376E — https://www.ti.com/product/TM4C123GH6PM
2. TivaWare Peripheral Driver Library User's Guide — TI SPMU298D, included with SW-TM4C-2.2.0.295
3. FreeRTOS Reference Manual — Richard Barry, V11.1.0 — https://www.freertos.org/Documentation/RTOS_book.html
4. HC-SR04 Ultrasonic Sensor Datasheet — Elec Freaks — https://www.elecfreaks.com/download/EF03085-HC-SR04_Ultrasonic_Module_User_Guide.pdf
5. ESP32-CAM Product Specification — AI-Thinker — https://docs.ai-thinker.com/en/esp32-cam
6. DS3231 RTC Datasheet — Maxim Integrated — https://datasheets.maximintegrated.com/en/ds/DS3231.pdf
7. FSR 402 Integration Guide — Interlink Electronics — https://www.interlinkelectronics.com/fsr-402
8. Mastering the FreeRTOS Real Time Kernel — Richard Barry — https://www.freertos.org/Documentation/161204_Mastering_the_FreeRTOS_Real_Time_Kernel-A_Hands-On_Tutorial_Guide.pdf
9. CSCE 4301 Course Materials — Embedded Systems, Spring 2026, AUC