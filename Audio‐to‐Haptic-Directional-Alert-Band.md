# Project Title

Audio-to-Haptic Directional Alert Band

| Name  | GitHub |
|-------|--------|
| Ahmed El Dessouky Hafez | https://github.com/AhmedDessouky |
| Adham Mohamed Hassan | https://github.com/adham-khalil |

**Github Repo:** https://github.com/adham-khalil/Audio-to-Haptic-Directional-Alert-Band

---

# 1. The Proposal

## Abstract / Elevator Pitch:

Individuals with severe hearing impairment often face difficulty detecting and localizing critical environmental sounds such as approaching vehicles, emergency sirens, or car horns. This limitation poses significant safety risks in dynamic environments.

The Audio-to-Haptic Directional Alert Band is a wearable embedded system that enhances situational awareness by converting directional audio cues into intuitive haptic feedback. The system uses multiple microphones positioned around the user to capture sound from different directions. By comparing sound intensity and frequency behavior across these microphones, it estimates the direction of dominant sound sources and conveys this information through localized vibration motors.

The current implementation focuses specifically on detecting emergency siren-like sounds. The system samples audio from three analog microphones, performs frequency analysis using FFT, checks whether the detected dominant frequency falls within a siren frequency range, and then activates the vibration motor corresponding to the microphone receiving the strongest signal.

The system operates in real time using an RTOS-based architecture on the ESP32, enabling concurrent sensing, signal processing, and motor actuation. By integrating embedded sensing, real-time processing, and human-machine interaction, this system provides a practical assistive solution that improves user safety and environmental awareness.

## Project Objectives & Scope:

### Minimum Viable Product (MVP):
- Capture ambient sound using multiple microphones  
- Estimate direction of sound based on relative intensity across sensors  
- Generate localized haptic feedback corresponding to detected direction  
- Vary vibration response based on sound amplitude and detection result  
- Implement RTOS-based multitasking for system operation  
- Perform real-time audio frequency analysis using FFT  
- Detect emergency siren-like sounds using frequency range and sweep behavior  

### Stretch Goals:
- Improve detection of emergency sounds such as ambulance sirens, car horns, and alarms  
- Integrate Bluetooth Low Energy (BLE) for configuration and monitoring  
- Implement adaptive sensitivity thresholds  
- Add battery monitoring and low-power modes  
- Improve directional accuracy through calibration  
- Add more microphones for better 360-degree direction detection  
- Add enclosure and wearable band design for real-life testing  

---

# 2. System Architecture

## 2.1 High-Level Block Diagram:
<img width="521" height="401" alt="ES_Propject_BD drawio" src="https://github.com/user-attachments/assets/39aaa6bb-f4cd-4f46-b5ca-21ae477859b0" />


## 2.2 Detailed Design

The system is built around an ESP32 microcontroller running an ESP-IDF project. The ESP32 reads audio signals from three analog microphone modules placed in different directions: left, front, and right. These microphones act as the input sensing layer of the system.

The software continuously samples the microphone signals using the ESP32 ADC in continuous conversion mode. The sampled audio data is stored in buffers and then separated into three FFT input arrays, one for each microphone channel. After enough samples are collected, the system performs FFT analysis on each channel using the ESP-DSP library.

The system extracts the dominant frequency and magnitude from each microphone channel. A sound is treated as a possible siren when its dominant frequency falls within the configured siren range of 500 Hz to 4000 Hz and its magnitude passes the defined threshold. The system also keeps a short frequency history for each microphone channel to check whether the frequency is changing over time, which helps detect siren-like sweeping behavior.

After siren detection, the direction is selected based on the microphone with the highest magnitude. If the left microphone has the strongest magnitude, the left vibration motor is activated. If the front microphone has the strongest magnitude, the front motor is activated. If the right microphone has the strongest magnitude, the right motor is activated.

The haptic feedback layer uses three vibration motors connected through a ULN2003 motor driver board. The ESP32 GPIO pins do not directly power the motors. Instead, they send control signals to the ULN2003 driver inputs, and the driver handles the motor switching. Each motor represents a physical direction. The motors are controlled by FreeRTOS tasks so that motor vibration timing does not block the main audio processing loop.

The final wearable band integration was not completed. The current implementation was tested as a functional prototype using the ESP32, microphones, ULN2003 motor driver, and vibration motors connected externally.

### Main Processing Flow:
1. ESP32 starts and initializes GPIO pins connected to the ULN2003 motor driver.
2. ADC continuous mode is configured for three microphone channels.
3. Audio samples are collected from the left, front, and right microphones.
4. Samples are placed into separate FFT buffers.
5. FFT is performed on each microphone signal.
6. Dominant frequency and magnitude are calculated for each channel.
7. The system checks whether the sound matches siren-like behavior.
8. The loudest detected channel is selected as the sound direction.
9. The corresponding vibration motor is activated through the ULN2003 driver.
10. The motor vibrates for 800 ms.
11. The system repeats continuously in real time.

### Current Software Constants:
| Parameter | Value |
|----------|-------|
| Sample Rate | 20,000 Hz |
| FFT Size | 1024 samples |
| Number of Microphone Channels | 3 |
| Siren Low Frequency | 500 Hz |
| Siren High Frequency | 4000 Hz |
| Siren Magnitude Threshold | 70000 |
| Frequency History Size | 15 frames |
| Minimum Siren Sweep | 200 Hz |
| Motor Vibration Duration | 800 ms |

## 2.3 Hardware/Software Partitioning

| Component | Hardware Responsibility | Software Responsibility |
|----------|--------------------------|--------------------------|
| Microphones | Capture surrounding sound as analog voltage signals | Sample signals through ADC continuous mode |
| ESP32 | Main processing unit, ADC input, GPIO output, RTOS execution | Run sampling, FFT, siren detection, direction decision, and motor control |
| ADC | Convert analog microphone signals into digital samples | Configure channels, read raw sample buffer, split samples by channel |
| FFT Processing | N/A | Analyze frequency content of each microphone signal |
| Direction Detection | Physical microphone placement gives directional information | Compare magnitudes and select strongest direction |
| ULN2003 Motor Driver | Switches motor current using ESP32 control signals | Receives GPIO control signals from ESP32 |
| Vibration Motors | Convert electrical control signal into haptic vibration | Activate selected motor for 800 ms |
| FreeRTOS | N/A | Manage motor tasks without blocking audio processing |
| Power System | Supply ESP32, microphones, motor driver, and motors | Future work: monitor battery and optimize power usage |
| Wearable Band | Intended final physical form | Not completed in current prototype |

# 3. Hardware Design

The hardware design uses the ESP32 as the central microcontroller. Three analog microphones are connected to ADC-capable pins on the ESP32. Each microphone is assigned to one direction around the user.

### Microphone Connections:

| Direction | ADC Channel | ESP32 GPIO |
|----------|-------------|------------|
| Left Microphone | ADC_CHANNEL_6 | GPIO34 |
| Front Microphone | ADC_CHANNEL_7 | GPIO35 |
| Right Microphone | ADC_CHANNEL_4 | GPIO32 |

The microphone modules output analog signals that vary according to the detected sound. These analog signals are sampled by the ESP32 ADC. The microphones were tested as separate directional inputs for left, front, and right sound detection.

### Motor Driver Used:

The project uses a **ULN2003 motor driver board** as the interface between the ESP32 and the vibration motors. This was important because the ESP32 GPIO pins should not directly drive motors that require more current than the microcontroller can safely provide.

The ESP32 sends low-current GPIO control signals to the ULN2003 input pins. The ULN2003 driver then switches the motor outputs. This makes the hardware safer and more reliable than connecting the motors directly to the ESP32 pins.

### Vibration Motor Connections:

| Direction | ESP32 GPIO | Driver Input | Output Function |
|----------|------------|--------------|----------------|
| Left Motor | GPIO25 | ULN2003 input | Activates left vibration motor |
| Front Motor | GPIO26 | ULN2003 input | Activates front vibration motor |
| Right Motor | GPIO27 | ULN2003 input | Activates right vibration motor |

Each vibration motor represents a direction. When a sound is detected from the left, the left motor vibrates. When a sound is detected from the front, the front motor vibrates. When a sound is detected from the right, the right motor vibrates.

The motor activation time was updated to **800 ms**. This duration was chosen because it gives the user a noticeable haptic alert while keeping the response short enough for repeated detections.

### Hardware Notes:
- The motors are driven through the ULN2003 motor driver board.
- The ESP32 GPIO pins are used only as control signals.
- The motors should be powered through the motor driver supply path, not directly from GPIO.
- All components must share a common ground.
- Microphones should be physically separated to improve directional accuracy.
- The current prototype supports three directions: left, front, and right.
- The final wearable band integration was not completed.
- The project was tested as an external working prototype rather than a fully enclosed wearable device.

### Main Hardware Components:
- ESP32 development board
- 3 analog microphone modules
- 3 vibration motors
- ULN2003 motor driver board
- Jumper wires
- Breadboard or prototype wiring
- USB power supply or external supply
- Future work: wearable band/enclosure

---

# 4. Software Design

The software is implemented as an ESP-IDF C project. The repository includes the main application source file `ES_project.c`, a main component CMake file, and a top-level ESP-IDF CMake configuration.

The software uses:
- ESP-IDF framework
- FreeRTOS
- ESP32 ADC continuous driver
- ESP-DSP FFT functions
- GPIO driver for ULN2003 motor driver control
- CMake build system

## Main Software Modules:

### 1. Motor Driver Initialization Module

The function `motors_init()` configures the three ESP32 GPIO pins connected to the ULN2003 driver inputs as outputs. It also ensures that all driver inputs are set low when the system starts so that no motor is active at startup.

Motor control pins:
- Left motor driver input: GPIO25
- Front motor driver input: GPIO26
- Right motor driver input: GPIO27

### 2. Motor Control Module

The motor control system activates the selected motor through the ULN2003 driver for **800 ms**. Each motor activation is handled by a separate FreeRTOS task. This prevents the main FFT and audio detection loop from being blocked while a motor is vibrating.

The software also uses motor-running flags to prevent the same motor from being triggered repeatedly while it is already active.

### 5. Siren Detection Module

The siren detection logic checks two main conditions:

1. The dominant frequency must be between 500 Hz and 4000 Hz.
2. The magnitude must be greater than the threshold value of 70000.

To reduce false detection, the software also stores a history of recent dominant frequencies. A sound is treated as siren-like if enough recent frames were inside the siren range and the frequency changed by at least 200 Hz across the history window.

### 6. Direction Detection Module

After a siren-like sound is detected, the system compares the magnitudes of the left, front, and right microphone channels.

Direction logic:
- If left magnitude is highest → activate left motor
- If front magnitude is highest → activate front motor
- If right magnitude is highest → activate right motor
- If no clear maximum exists → print direction as unknown

### 7. Debug Output

The system prints the detected dominant frequency and magnitude for each microphone channel. When a siren is detected, it also prints the detected direction.

Example output format:

`Left: 1200.0 Hz (85000) | Front: 980.0 Hz (60000) | Right: 700.0 Hz (50000)`

If a siren is detected:

`SIREN DETECTED! | Direction: LEFT`

---

# 5. Integration and Testing

## Integration Plan

The system was integrated in stages to reduce debugging complexity.

### Stage 1: Microphone ADC Reading
The first step was to connect the microphone modules to the ESP32 ADC pins and verify that the ADC was reading changing values when sound was present.

### Stage 2: Multi-Channel Sampling
After individual microphone readings were confirmed, all three microphone channels were configured together using ADC continuous mode. The raw ADC buffer was then separated into left, front, and right sample streams.

### Stage 3: FFT Verification
FFT processing was added to identify the dominant frequency in each microphone channel. Debug printing was used to verify that the detected frequencies changed when different tones or siren-like sounds were played.

### Stage 4: Siren Detection Logic
The siren detection range was set between 500 Hz and 4000 Hz. A magnitude threshold was added to avoid triggering on weak background noise. A history-based sweep check was added to improve detection of siren-like sounds instead of reacting to any single steady tone.

### Stage 5: ULN2003 Motor Driver Testing
The ULN2003 motor driver board was connected between the ESP32 and the vibration motors. Each motor was tested independently by activating GPIO25, GPIO26, and GPIO27 and confirming that the corresponding motor vibrated.

### Stage 6: Full System Test
The full system was tested by playing siren-like sounds from different directions and checking that the correct motor vibrated based on the strongest microphone magnitude. The motor vibration duration was set to 800 ms.

### Stage 7: Wearable Band Integration
The final band integration was planned but not completed. The working prototype remained as a wired hardware setup rather than a fully mounted wearable band.

## Testing Methodology

| Test | Expected Result |
|------|-----------------|
| Clap or loud sound near one microphone | Corresponding channel magnitude increases |
| Play tone below 500 Hz | No siren detection |
| Play tone above 4000 Hz | No siren detection |
| Play siren-like sound in valid range | Siren detection message appears |
| Play siren-like sound from left | Left motor vibrates for 800 ms |
| Play siren-like sound from front | Front motor vibrates for 800 ms |
| Play siren-like sound from right | Right motor vibrates for 800 ms |
| Keep sound active for several seconds | Motor does not create duplicate overlapping tasks |
| No sound / normal background noise | No motor activation |
| Test motor driver inputs | ULN2003 correctly switches the selected motor |
| Wearable band test | Not completed |

## Debugging Observations

- The ADC continuous driver allowed repeated sampling without manually triggering each conversion.
- FFT analysis made the system more selective than simple amplitude-only detection.
- Comparing magnitudes between microphones gave a simple but functional direction estimation method.
- The ULN2003 driver made motor control more reliable than direct GPIO driving.
- Motor control had to be placed in separate FreeRTOS tasks because a blocking motor delay inside the main loop would reduce responsiveness.
- Motor-running flags were added so the same motor is not triggered again while it is already vibrating.
- The 800 ms motor drive time gave a shorter and cleaner haptic response than the earlier longer vibration time.
- Final physical integration into a wearable band was not completed.

---

# 6. Results and Evaluation

The final implemented system successfully demonstrates the main concept of the Audio-to-Haptic Directional Alert Band. The ESP32 collects sound from three analog microphones, performs frequency-domain analysis using FFT, detects siren-like sounds, estimates the direction based on the strongest microphone signal, and activates the matching vibration motor through a ULN2003 motor driver board.

The project was completed as a working external prototype. However, the final wearable band integration was not completed.

## Achieved Features

| Feature | Status |
|--------|--------|
| ESP32 project setup using ESP-IDF | Completed |
| Three microphone input channels | Completed |
| Continuous ADC sampling | Completed |
| FFT-based frequency analysis | Completed |
| Siren frequency range detection | Completed |
| Frequency sweep/history check | Completed |
| Direction decision using magnitude comparison | Completed |
| ULN2003 motor driver integration | Completed |
| Three vibration motor outputs | Completed |
| 800 ms motor vibration feedback | Completed |
| FreeRTOS motor task implementation | Completed |
| Debug serial output | Completed |
| BLE configuration | Not implemented |
| Battery monitoring | Not implemented |
| Low-power optimization | Not implemented |
| Full wearable band integration | Not completed |

## System Strengths

- Real-time embedded implementation using ESP32 and FreeRTOS.
- Uses FFT instead of only raw amplitude, making detection more meaningful.
- Separates sensing, processing, and actuation logically.
- Directional haptic feedback is simple and intuitive for the user.
- ULN2003 driver improves motor switching reliability.
- Motor tasks prevent vibration timing from blocking the main detection loop.
- The 800 ms vibration duration provides a clear but short alert.
- The design can be expanded to more directions or more advanced sound classification.

## System Limitations

- Direction detection is based on relative loudness only, so accuracy can be affected by reflections, microphone placement, and background noise.
- The system currently detects siren-like frequency behavior rather than fully classifying different sound types.
- Only three directions are supported: left, front, and right.
- The current threshold is fixed and may need calibration for different environments.
- The prototype does not yet include battery monitoring or low-power operation.
- The final wearable band/enclosure was not completed.
- The current version is a functional hardware prototype, not a finished wearable product.

---

# 7. Project Management

## 7.1 Division of Labor:

- **Adham Hassan:**
  - System architecture design  
  - RTOS implementation and task scheduling  
  - Signal processing and direction detection  
  - FFT-based siren detection logic  
  - ADC continuous sampling configuration  

- **Ahmed El Dessouky:**
  - Hardware integration: microphones, motors, and power connections  
  - Haptic feedback control  
  - Motor output testing and debugging  
  - Physical testing of directional behavior  
  - Prototype validation and wiki documentation  

---

## 7.2 Timeline:

| Date | Milestone | Deliverable |
|------|----------|------------|
| Tue, Apr 14 | Team formation | Team submitted. |
| Wed, Apr 15 | Proposal presentation | 5 to 7 min in-class presentation of project scope and plan. |
| Mon, Apr 20 | Wiki/page setup | Wiki page live with approved proposal content. |
| Wed, Apr 29 | Progress demo | Microphones reading audio levels and vibration motors responding to detected direction. Presentation + live demo. |
| Wed, May 6 | Integration update | Full system integration: audio sensing, FFT processing, siren detection, direction detection, and haptic feedback. Wiki updated with testing results and remaining issues. |
| Wed, May 13 | Final demo | Final presentation, full live demo of directional haptic feedback system, complete codebase, polished wiki. |

---

## 7.3 Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Microphone readings are noisy | False direction detection or false alerts | Use magnitude thresholding, FFT filtering, and calibration constants |
| Background sounds trigger the system | Unwanted motor vibration | Detect only sounds within siren frequency range and require frequency sweep behavior |
| Motors draw more current than GPIO can safely provide | Possible ESP32 damage or unstable operation | Use the ULN2003 motor driver board instead of direct GPIO motor driving |
| Motor vibration blocks audio processing | Missed samples or slow response | Use separate FreeRTOS motor tasks instead of blocking the main loop |
| Same motor triggers repeatedly | Overlapping motor tasks and unstable feedback | Use motor-running flags to prevent duplicate motor tasks |
| Direction detection is inaccurate in real environments | Wrong motor feedback | Improve physical microphone spacing, add calibration, and test in multiple environments |
| ADC sampling rate is too low or unstable | Poor FFT frequency resolution | Use ADC continuous mode and maintain a 20 kHz sampling rate |
| Threshold value does not work in all locations | System may be too sensitive or not sensitive enough | Add adaptive thresholding or user configuration in future versions |
| Wearable power consumption is high | Short battery life | Add sleep modes, lower-power sampling, and battery monitoring in future work |
| Limited number of directions | User receives incomplete directional awareness | Add rear microphone and rear vibration motor in future versions |
| Band integration not completed | Prototype is less practical as a wearable device | Treat current system as proof of concept and complete enclosure/band mounting as future work |