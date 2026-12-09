# Project Title: Glove Robotic Hand

| Name  | GitHub |
| ------------- | ------------- |
| Seif Elwan | [SeifElwan](https://github.com/SeifElwan) |
| Omar Leithy | [omar-leithym](https://github.com/omar-leithym) |
| Karim Selim | [karimfady](https://github.com/karimfady) |
| Youssef Hawash | [YoussefHawash](https://github.com/YoussefHawash) |

**Github Repo:** https://github.com/omar-leithym/Embedded-Systems-Project

# 1. The Proposal

## Abstract:
Remote and prosthetic robotic hands need to be controlled in a way that is intuitive and happens in real time. Most operator-driven robotic hands today are controlled with joysticks or buttons, which is unnatural for controlling individual fingers. They also have no sense of contact, so they keep squeezing after they touch an object, which can crush the object or damage the hand itself.

Our project is a robotic hand that mirrors the fingers of a glove worn by the user and stops each finger when it touches an object. The glove has five flex sensors, one on each finger. An ESP32 on the glove reads them, converts each one to a bend value between 0 and 180, and sends the values over Bluetooth to a second ESP32 inside the 3D-printed hand. The hand ESP32 moves one servo per finger to match the glove.

Each fingertip of the robotic hand has a FlexiForce pressure sensor. When a fingertip presses on an object hard enough, that finger is locked at its current angle. It can still open, but it cannot close any further. This lets the hand grip an object without crushing it or stalling the servo. The project is based on Viral Science's [Flex Sensor controlled Robo Hand](https://www.youtube.com/watch?v=Fvg-v8FPcjg), which uses a single Arduino with the glove wired directly to the hand.

## Project Objectives:
* Mirror the user's five fingers on a 3D-printed robotic hand in real time.
* Stop each finger when its fingertip touches an object, so the hand can grip without crushing it.
* Remove the cable between the glove and the hand by using two ESP32 boards that talk over Bluetooth.
* Calibrate both the glove and the grip force without a laptop, using the onboard button and LED, and save the calibration so it survives power-off.
* Filter the noisy flex sensor readings so the hand does not twitch while the user's hand is still.

## Functional Requirements:
1. The robotic hand follows the glove's fingers.
2. A finger stops closing when its fingertip presses on an object, but can still open.
3. The glove and the hand are not connected by any wire.
4. The robotic fingers do not twitch while the user's hand is still.
5. The glove and the grip force can be calibrated without a laptop, and the calibration is saved after power-off.
6. If the Bluetooth link drops, the hand holds its last position and the glove reconnects on its own.
7. Corrupted data from the glove never moves a servo.

# 2. System Architecture

## 2.1 Hardware Block Diagram:

```mermaid
flowchart LR
    subgraph GLOVE["GLOVE UNIT"]
        F["5 flex sensors (ADC)"] --> G["Glove MCU (ESP32)"]
    end
    subgraph HAND["HAND UNIT"]
        P["5 FlexiForce (ADC)"] --> H["Hand MCU (ESP32)"]
        H --> S["5 servos (PWM)"]
        H -. "5V pin" .-> S
    end
    G -- "finger angles<br/>Bluetooth" --> H
```

Three things changed from the block diagram in our proposal. We replaced the wired UART link between the glove and the hand with Bluetooth, so there is no cable between the user and the robot. We also dropped the PCA9685 servo driver, because the ESP32 has enough PWM channels to drive the five servos directly. Finally, we did not end up using a separate supply for the servos. They are powered from the 5V pin of the hand ESP32, which gets its power over USB. A separate supply would have been better, as explained in section 3.4.

## 2.2 Subsystem Breakdown:
* **Glove:** The ESP32 reads the five flex sensors, filters the readings and maps each one to a bend value from 0 to 180. Around 50 times a second, it sends the five values to the hand in a small packet with a checksum.
* **Bluetooth link:** The glove connects to the hand by its Bluetooth name (`FlexHand`). If the link drops, the hand holds its last position and the glove keeps trying to reconnect.
* **Hand:** The ESP32 reads the packets from the glove and moves each servo to the angle it receives. It also reads the five fingertip pressure sensors on every loop, and stops any finger that is pressing too hard.
* **Calibration:** Both boards use the onboard LED and the BOOT button to calibrate without a laptop, and they save the result in flash.

# 3. Hardware Design

## 3.1 Component Selection:
* **ESP32 (x2):** It has built-in Bluetooth, so we did not need a separate wireless module. It also has a 12-bit ADC, which gives four times the resolution of the Arduino Uno's ADC. This matters because the flex sensors only change by a few hundred counts across the full bend of a finger.
* **Flex sensors (x5):** Their resistance rises as they bend. They are thin enough to attach to the fingers of a glove.
* **FlexiForce pressure sensors (x5):** They are thin and flexible enough to fit on the fingertips of the robotic hand. Their resistance drops as force increases.
* **Servo motors (x5):** One per finger. Each servo pulls a fishing-line tendon that closes its finger.
* **3D-printed hand:** An open-source design with fishing-line tendons.
* **Servo power:** The servos take their power from the 5V pin of the hand ESP32. This was the simplest option, but it is not ideal (see section 3.4).

## 3.2 Connections:
Every sensor is wired as a voltage divider. One side of the sensor goes to 3.3V, the other side goes to a GPIO pin, and a resistor connects that same GPIO pin to ground. The ESP32 reads the voltage at the middle point.

### Glove

```mermaid
flowchart LR
    V["ESP32 3.3V"]
    V --> FT["Thumb flex"] --> GT["GPIO 32"] --> RT["100 kΩ"] --> G["ESP32 GND"]
    V --> FI["Index flex"] --> GI["GPIO 33"] --> RI["100 kΩ"] --> G
    V --> FM["Middle flex"] --> GM["GPIO 34"] --> RM["100 kΩ"] --> G
    V --> FR["Ring flex"] --> GR["GPIO 35"] --> RR["100 kΩ"] --> G
    V --> FP["Pinky flex"] --> GP["GPIO 36"] --> RP["100 kΩ"] --> G
```

### Hand: pressure sensors

```mermaid
flowchart LR
    V["ESP32 3.3V"]
    V --> FT["Thumb FlexiForce"] --> GT["GPIO 32"] --> RT["10 kΩ"] --> G["ESP32 GND"]
    V --> FI["Index FlexiForce"] --> GI["GPIO 34"] --> RI["10 kΩ"] --> G
    V --> FM["Middle FlexiForce"] --> GM["GPIO 33"] --> RM["10 kΩ"] --> G
    V --> FR["Ring FlexiForce"] --> GR["GPIO 35"] --> RR["10 kΩ"] --> G
    V --> FP["Pinky FlexiForce"] --> GP["GPIO 39"] --> RP["10 kΩ"] --> G
```

### Hand: servos
Each servo has three wires: power, ground and signal.

```mermaid
flowchart LR
    V5["ESP32 5V pin"] --> ST & SI & SM & SR & SP
    ST["Thumb servo"] -- signal --> P21["GPIO 21"]
    SI["Index servo"] -- signal --> P18["GPIO 18"]
    SM["Middle servo"] -- signal --> P22["GPIO 22"]
    SR["Ring servo"] -- signal --> P19["GPIO 19"]
    SP["Pinky servo"] -- signal --> P23["GPIO 23"]
    ST & SI & SM & SR & SP --> G["ESP32 GND"]
```

### Summary

| Finger | Glove: flex sensor | Hand: FlexiForce | Hand: servo |
|--------|--------------------|------------------|-------------|
| Thumb  | GPIO 32 | GPIO 32 | GPIO 21 |
| Index  | GPIO 33 | GPIO 34 | GPIO 18 |
| Middle | GPIO 34 | GPIO 33 | GPIO 22 |
| Ring   | GPIO 35 | GPIO 35 | GPIO 19 |
| Pinky  | GPIO 36 | GPIO 39 | GPIO 23 |

* The flex sensors use 100 kΩ resistors. When a finger bends, the flex sensor's resistance rises, so the reading drops.
* The FlexiForce sensors use 10 kΩ resistors. When the force increases, the FlexiForce's resistance drops, so the reading rises.
* All the sensors are on ADC1 pins (GPIO 32 to 39), because ADC2 cannot be read while Bluetooth is on.
* All the sensors run on 3.3 V, because the ESP32 pins are not 5 V tolerant.
* The servos are powered from the 5V pin of the hand ESP32, and share its ground.
* Both boards use the onboard LED (GPIO 2) and the BOOT button (GPIO 0) for calibration.

## 3.3 Bill of Materials (BOM):
Prices are from [RAM Electronics](https://www.ram-e-shop.com) in December 2026, except the FlexiForce sensors. These are not sold in Egypt, so their price is in US dollars from [DigiKey](https://www.digikey.com/en/products/detail/tekscan/A201-25/14565599).

| Component | Qty | Unit price | Total | Link |
|-----------|-----|------------------|-------------|------|
| ESP32 development board (ESP-32S, 30 pin) | 2 | 280 EGP | 560 EGP | [RAM](https://www.ram-e-shop.com/shop/kit-esp32-esp32s-30pin-esp-32s-30pin-development-board-wifi-bluetooth-with-new-cp2102-chip-7433) |
| Flex sensor 2.2" | 5 | 950 EGP | 4,750 EGP | [RAM](https://www.ram-e-shop.com/shop/sf10264-short-flex-bending-sensor-2-2-56mm-6738) |
| FlexiForce A201 pressure sensor | 5 | $22 | $110 | [DigiKey](https://www.digikey.com/en/products/detail/tekscan/A201-25/14565599) |
| MG90S servo motor * | 5 | 150 EGP | 750 EGP | [RAM](https://www.ram-e-shop.com/shop/servo-mg90s-180-mg90s-micro-servo-motor-180deg-2-2-kg-cm-metal-gears-9060) |
| **Total** | | | **6,060 EGP + $110** | |

\* The SG90, which has plastic gears, costs 75 EGP at [RAM](https://www.ram-e-shop.com/shop/servo-sg90-sg90-micro-servo-motor-180deg-1-8-kg-cm-plastic-gears-7222). With SG90 servos the total is 5,685 EGP + $110.

## 3.4 Power Budget:
These numbers are typical values from the datasheets, not our own measurements.

| Part | Current |
|------|---------|
| Each ESP32 with Bluetooth on | about 100 mA, with peaks of about 250 mA |
| All sensors on one board | less than 2 mA |
| 5 servos moving at the same time | about 0.75 to 1.25 A |
| 5 servos stalled | about 3.3 to 3.75 A |

The servos are powered from the 5V pin of the ESP32, which comes straight from the USB port. A USB port usually gives up to 500 mA, which is less than five servos draw when they move at the same time. This is the main reason the ESP32 kept resetting (Challenge 5). A separate 5 V supply of at least 2 A for the servos, with its ground connected to the ESP32 ground, would solve this, and it is the first thing we would change. The grip stop also helps, because it stops a finger from pushing into an object, so its servo does not sit at stall current.

# 4. Software Implementation

## 4.1 Software Architecture:
Both boards run a simple superloop written in the Arduino framework. The Bluetooth stack runs in its own background tasks that are managed by the ESP32 core, and our code only reads from and writes to it like a serial port. We do not use interrupts. The button is only checked during calibration, and all the timing uses `millis()` and `delay()`.

* **Glove (`flex_glove_bt.ino`):** Every 20 ms (about 50 times a second), it reads the five flex sensors, filters them, maps them to bend values and sends a packet to the hand.
* **Hand (`flex_hand_bt.ino`):** Every 2 to 3 ms, it reads any bytes that arrived over Bluetooth, reads the five pressure sensors and updates the servos. Since this loop runs about ten times faster than the packets arrive, a finger stops as soon as it touches an object, without waiting for the next packet from the glove.

## 4.2 Flowcharts & State Machines:

### Glove

```mermaid
flowchart TD
    A([Power on]) --> B{Saved calibration?}
    B -- No --> FULL
    B -- Yes --> C{"BOOT pressed<br/>within 3 s?"}
    C -- Yes --> FULL["Full calibration:<br/>hold hand open, then make a fist<br/>save to flash"]
    C -- No --> Q["Quick calibration:<br/>hold hand open"]
    FULL --> BT
    Q --> BT["Connect to FlexHand over Bluetooth"]
    BT --> L["Read 5 flex sensors<br/>filter and map to 0-180"]
    L --> D{Connected?}
    D -- Yes --> S["Send packet"]
    D -- No --> R["Try to reconnect"]
    S --> W["Wait 20 ms"]
    R --> W
    W --> L
```

### Hand: grip stop for each finger

```mermaid
stateDiagram-v2
    [*] --> Free
    Free --> Blocked: pressure reaches the stop level
    Blocked --> Free: pressure falls below the release level
    Free: finger follows the glove
    Blocked: finger can open, but cannot close past where it touched
```

## 4.3 Key Algorithms:

### Filtering the flex sensors
Each flex sensor is read 8 times and the readings are averaged. The average then goes through a low-pass filter: `filt += 0.15 × (raw − filt)`. Finally, the filtered value is mapped from the calibrated open and fist values to a bend between 0 and 180.

Flex sensors also drift slightly after they are bent and released, which made the robotic fingers twitch while the user's hand was relaxed. To fix this, the first 20% of each finger's range is treated as fully open. This means the hand ignores small movements near the open position.

### Bluetooth packet
The glove sends one 7-byte packet every 20 ms:

| Byte | Content |
|------|---------|
| 0 | `0xFF`, marks the start of a packet |
| 1 to 5 | bend for index, ring, thumb, middle and pinky (0 to 180) |
| 6 | checksum = sum of the bends mod 251 |

The bends can never be more than 180 and the checksum can never be more than 250, so `0xFF` only ever appears at the start of a packet. If a byte is lost, the hand simply waits for the next `0xFF` and continues from there. The hand drops any packet with a bend above 180 or a wrong checksum, so a corrupted packet never moves a servo.

### Grip stop
During calibration, the hand first measures each pressure sensor's resting value with nothing touching it. Then, for each finger, the user presses the sensor as hard as that finger should grip. From these two values, the hand sets two levels:

* stop level = rest + 70% of (press − rest)
* release level = rest + 40% of (press − rest)

When the pressure reaches the stop level, the finger is blocked at its current angle. It stays blocked until the pressure falls below the release level. If we used only one level, a finger resting right at that level would keep switching between blocked and free because of sensor noise, and it would vibrate against the object. The gap between the two levels prevents this.

## 4.4 Development Environment:
* Arduino IDE with the esp32 board package by Espressif Systems (core 3.x)
* Board: ESP32 Dev Module, Partition Scheme: Huge APP (3MB No OTA), because the Bluetooth stack does not fit in the default partition
* Libraries: `ESP32Servo` (hand only), `BluetoothSerial` and `Preferences` (included with the ESP32 core)
* Serial Monitor at 115200 baud for debugging

# 5. Testing, Validation & Debugging

## 5.1 Challenges & Solutions:

### Challenge 1: Fingers twitching while the hand is still
**Problem:** Noise and drift in the flex sensors made the robotic fingers twitch even when the user's hand was not moving.
**Solution:** We average 8 readings, use a low-pass filter, treat the first 20% of each finger's bend as fully open, and only move a servo when its angle changes by at least 3 degrees.

### Challenge 2: Inconsistent flex sensor readings
**Problem:** In our early tests, the middle finger only changed by 100 to 200 counts, and its open value moved by about 160 counts between runs. The pinky reached the maximum ADC value as soon as it bent, and the ring finger's sensor did not work at first. Every time something moved, the values we had written into the code were wrong.
**Solution:** We rewired the voltage dividers so every finger has a usable range, and replaced the hard-coded values with a calibration that runs on the glove and saves to flash. A finger whose range is under 400 counts is rejected, which usually means a wiring problem.

### Challenge 3: ADC2 does not work with Bluetooth
**Problem:** In the first version, four of the pressure sensors were on ADC2 pins. ADC2 is shared with the radio, so it cannot be read while Bluetooth is on.
**Solution:** We moved all the sensors on both boards to ADC1 pins. Splitting the system into two boards also gave us enough ADC1 pins for this.

### Challenge 4: The code does not fit in flash
**Problem:** With Bluetooth included, the code was too large for the ESP32's default partition.
**Solution:** We changed the partition scheme to Huge APP (3MB No OTA).

### Challenge 5: The ESP32 resetting when the servos move
**Problem:** When the servos started moving and Bluetooth was transmitting at the same time, the supply voltage dropped for a moment, and the ESP32's brownout detector reset the board.
**Solution:** We disabled the brownout detector on both boards, which stopped the resets. The proper fix is a separate 5 V supply for the servos, since they draw more current than the ESP32's USB power can give. We did not have time to add one, but we recommend it.

### Challenge 6: Fingers vibrating against an object
**Problem:** With one pressure level, a fingertip touching an object kept switching between stopped and moving because of noise, so the finger vibrated.
**Solution:** We used two levels, one to stop the finger and a lower one to release it, as explained in section 4.3.

### Challenge 7: Tension of the strings
Each finger is closed by a fishing-line string pulled by its servo. If the string was too loose, the servo turned without fully closing the finger. If it was too tight, the string broke when the servo pulled the finger closed. We broke several strings before we found a tension that was tight enough to close the finger fully, but loose enough not to break.

# 6. Results & Demonstration

## 6.1 Final Prototype:

https://github.com/user-attachments/assets/89c829f3-afcc-4c77-93c0-7e3964016d7f

## 6.2 Video Demonstration:

https://github.com/user-attachments/assets/88fd3f5a-d960-436b-9c8d-a331ae6bdd39

### Mirroring the glove
The robotic hand follows the user's fingers as they open and close the glove.

### Stopping on pressure
A finger stops closing when its fingertip pressure sensor is pressed, while the user keeps closing the glove.

# 7. Project Management

## 7.1 Division of Labor:

| Member | Contributions |
|--------|---------------|
| Seif Elwan | 3D printed the hand, wrote the first ESP32 version of the code with Omar, and helped assemble the hand and set up the strings and servos |
| Omar Leithy | Created the GitHub repository, wrote the first ESP32 version of the code with Seif, added the remaining 2 flex sensors on the glove, added the pressure sensors and the grip stop, and helped assemble the hand |
| Karim Selim | Helped with the wiring, and helped assemble the hand and set up the strings and servos |
| Youssef Hawash | Tested the flex sensors, fixed the twitching, added calibration on start-up, split the system into two wireless boards over Bluetooth, and helped assemble the hand |

## 7.2 Timeline:

| Date | Milestone | Who |
|------|-----------|-----|
| November 19, 2026 | 3D printed the hand | Seif |
| November 22, 2026 | Created the GitHub repository | Omar |
| November 23, 2026 | First ESP32 version of the code, on a single board | Omar and Seif |
| November 25, 2026 | Assembled the hand and set up the strings and servos | All of us |
| November 28 to 29, 2026 | Tested the flex sensors, fixed twitching and added calibration on start-up | Youssef |
| December 2, 2026 | Split into two wireless boards over Bluetooth | Youssef |
| December 4, 2026 | Added the remaining 2 flex sensors on the glove | Omar |
| December 6 to 8, 2026 | Added the pressure sensors and stopping the fingers on high pressure | Omar |
| December 9, 2026 | Final demo | All of us |

# 8. Appendices & References

## 8.1 Source Code Repository:
https://github.com/omar-leithym/Embedded-Systems-Project

## 8.2 Presentation Slides:
[Project Proposal](https://docs.google.com/presentation/d/1VppwvLf1kcSXikmHe2aM22HWq57-xfjtrCJCqKwJ7YQ/edit)

## 8.3 References:
* Viral Science, [Flex Sensor controlled Robo Hand](https://www.youtube.com/watch?v=Fvg-v8FPcjg)
* Espressif, [ESP32 Technical Reference Manual](https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf)
* Espressif, [Arduino-ESP32 ADC documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html)
* Espressif, [Arduino-ESP32 Preferences documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/preferences.html)
* Kevin Harrington, [ESP32Servo library](https://github.com/madhephaestus/ESP32Servo)
