![alt](url)# Smart Doorbell

| Name  | GitHub
| ------------- | ------------- |
| Hoda Magdy | [Hoda-Magdy](https://github.com/Hoda-Magdy) |
| Laila Sayed | [LAILA102](https://github.com/LAILA102) |
| Yasmina Mahdy | [Yasmina-Mahdy](https://github.com/Yasmina-Mahdy) |

**Github Repo:** https://github.com/Yasmina-Mahdy/ESP32-Smart-Doorbell.git

# 1. The Proposal

## Abstract / Elevator Pitch: 
Most commercial smart doorbells are expensive, cloud-dependent, and bloated with features most people never use. A typical Ring or Nest doorbell costs upwards of $100, requires a subscription for any meaningful functionality, and sends your footage to third-party servers. For a family that just wants to know who is at the door and maybe let them in, this is overkill. There is a clear gap for a cheap, self-contained, privacy-first alternative. 

This project builds a low-cost smart doorbell around the ESP32-S3 (with a camera) that runs face recognition entirely on-device, no cloud required. When someone presses the button, the system captures an image, detects and crops the face, runs a quantized and lightweight face detection model to generate an embedding, and matches it against a local database of known individuals. The result, a labeled JPEG with a name or [Unknown] tag, is pushed to a local web dashboard along with an optional audio clip captured from the I2S microphone. 

The core bet here is that TinyML has matured enough to make this feasible on a microcontroller. INT8 quantization, ESP-WHO's built-in detection pipeline, and careful memory management should let us squeeze a usable face recognition system into the ESP32-S3's constraints. The stretch goals push further: automatic triggering via a PIR sensor, and a relay-controlled door lock that opens automatically for recognized family members.


## Project Objectives & Scope: 

- Use an ESP32-S3 with OV2640 camera as the main embedded device.
- Wake the ESP32-S3 from deep sleep using PIR motion detection.
- Wake the ESP32-S3 from deep sleep using a doorbell push button.
- Ring a passive buzzer when the doorbell button is pressed.
- Connect to WiFi after wakeup.
- Run the ESP-WHO face detection pipeline.
- Capture a frame when a face is detected.
- Upload the detected image to the local server using HTTP POST.
- Publish PIR and doorbell events using MQTT.
- Display uploaded images and event information on the server dashboard.
- Return to deep sleep after the upload/MQTT work is completed.

### Stretch Goals / Not Fully Implemented

- Full face recognition with known/unknown identity matching.
- Mobile push notifications.
- Audio recording / push-to-talk.
- Electric door lock relay integration.



# 2. System Architecture

## 2.1 High-Level Block Diagram: 
A visual representation of the entire system (inputs, processing, outputs, and power supply).
![alt](https://github.com/user-attachments/assets/14135e68-6397-4400-a453-7c68732decb4)




## Subsystem Breakdown:

**Trigger subsystem** — push button and PIR sensor  both fire GPIO interrupts that wake the pipeline. Either source produces identical downstream behavior.

**Camera & capture** — on trigger, the OV2640 captures a JPEG frame into a PSRAM framebuffer via the DVP interface and passes it to detection.

**Face detection** — ESP-WHO scans the frame for a face. If none found, the pipeline halts. If found, the cropped face region is passed forward.

**Face recognition** — MobileFaceNet generates a 128-dimensional embedding from the cropped face. Cosine similarity matching against the flash-stored database produces a name or [Unknown] label.

**Audio** — push-to-talk records a voice clip via I2S microphone into PSRAM (stretch goal). A buzzer provides the audible doorbell tone on button press.

**Web server & dashboard** — runs on Core 0 continuously, independent of the inference pipeline on Core 1. Serves the labeled visitor photo, timestamp, and audio clip to any browser on the local network. Also exposes a face enrollment endpoint for adding new known faces.

<details>
  <summary>Final presentation Section </summary>
 
[Presentation 1- Embedded systems.pdf](https://github.com/user-attachments/files/26911947/Presenetation.1-.Embedded.systems.pdf)

</details>
 
# 3. Hardware Design

## Component Selection:
| Component | GPIO | Purpose |
|---|---:|---|
| FireBeetle2 ESP32-S3 | Main board | Main microcontroller |
| OV2640 Camera | Internal DVP camera pins | Captures visitor images |
| PIR Sensor | GPIO 10 | Motion wakeup source |
| Doorbell Push Button | GPIO 12 | Doorbell wakeup and trigger |
| Passive Buzzer | GPIO 3 | Doorbell sound using LEDC PWM | 

## Schematics & Wiring: 
Circuit diagrams, pinout tables, and breadboard layouts.

## Bill of Materials (BOM): 
A table listing component names, part numbers, quantities, costs, and links to datasheets.

## Power Budget: 
Calculations ensuring your power supply can handle the peak current draw of all components combined.

# 4. Software Implementation

## 4.1 Software Architecture: 
The system runs on a single **ESP32-S3** that handles both PIR motion detection and face detection, with firmware written in C++ using ESP-IDF v5.4 and esp-who. On the backend, a **Python/Flask + SocketIO** server subscribes to MQTT, stores events in SQLite, and serves a real-time dashboard. The full server stack (Mosquitto MQTT broker + Flask) runs via Docker Compose.
 
The data flow looks like this:
```
PIR triggered  ->  MQTT publish      ->  Flask logs motion event  ->  Dashboard updates live
Face detected  ->  HTTP POST JPEG    ->  Flask saves image + logs event  ->  Dashboard updates live
OR
Bush Button triggered  -> Buzzer rings -> MQTT publish      ->  Flask logs motion event  ->  Dashboard updates live
Face detected  ->  HTTP POST JPEG    ->  Flask saves image + logs event  ->  Dashboard updates live
```

## 4.2 Flowcharts & State Machines: 
Visual diagrams mapping out the core logic, state transitions, and interrupt service routines (ISRs).

## 4.3 Key Algorithms: 
Explanations of any complex logic used (e.g., PID control loops, digital filtering, sensor fusion).

## 4.4 Development Environment: 
All firmware runs on the **ESP32-S3** using **ESP-IDF** as the toolchain and build system. The ESP32-S3 face detection firmware is built from the `esp-who/examples/human_face_detection/terminal/` directory. Docker Desktop is required to run the backend stack.
 
**Project structure:**
```
project/
|-- docker-compose.yml
|-- pir_mqtt/                          # ESP32-S3 PIR firmware
|   |-- main/main.c
|-- esp-who/                           # ESP32-S3 face detection firmware
|   |-- examples/human_face_detection/
|       |-- terminal/
|           |-- main/app_main.cpp
|-- mosquitto/
|   |-- config/
|       |-- mosquitto.conf
|       |-- pwfile
|-- webserver/                         # Flask server and dashboard
    |-- app.py
    |-- database.py
    |-- mqtt_client.py
    |-- Dockerfile
    |-- requirements.txt
    |-- static/style.css
    |-- templates/dashboard.html
```
 
**Running the backend:**
```bash
docker compose up --build
```
Open the dashboard at `http://localhost:5000`, or from any device on the same network at `http://<your-pc-ip>:5000`.
 
**Flashing the ESP32-S3 PIR firmware:**
 
Open `pir_mqtt/main/main.c` and update the network credentials:
```c
#define WIFI_SSID      "your-network"
#define WIFI_PASS      "your-password"
#define MQTT_BROKER    "your-pc-local-ip"
```
Then flash:
```bash
idf.py set-target esp32s3
idf.py build flash monitor
```
 
**Flashing the ESP32-S3 face detection firmware:**
 
Open `esp-who/examples/human_face_detection/terminal/main/app_main.cpp` and update:
```c
#define WIFI_SSID   "your-network"
#define WIFI_PASS   "your-password"
```
And update the server IP:
```c
snprintf(url, sizeof(url), "http://<your-pc-local-ip>:5000/upload/image");
```
Then flash:
```bash
cd esp-who/examples/human_face_detection/terminal
idf.py set-target esp32s3
idf.py build flash monitor
```
When a face is detected, the ESP32-S3 captures a JPEG and POSTs it to the server automatically. Images are saved under `uploads/images/` and logged in the dashboard.
### Deep Sleep Logic

The ESP32-S3 uses deep sleep to reduce power consumption when no work is required. According to the ESP32-S3 datasheet, deep sleep can reach around 10 µA depending on configuration, while wakeup can take around 200–500 ms.

The sleep task returns the system to deep sleep in the following cases:

- If a face is detected: wait until both image upload and MQTT publish are complete.
- If no face is detected: wait until the detection timeout occurs, then wait a short grace period.
- If a timer wakeup occurs: image upload completion alone may be enough depending on the wakeup cause.

Before entering deep sleep, the firmware waits for the PIR signal to go LOW to avoid immediate re-wakeup. It then enables EXT1 wakeup on the PIR and button pins and starts a backup timer wakeup.

# 5. Testing, Validation & Debugging

 
## 5.1 Unit Testing
 
Each major subsystem was tested in isolation before integration to isolate failure points and verify correct behavior independently.
 
---
 
### Face Detection
 
**Goal:** Confirm that the ESP-WHO human face detection pipeline correctly identifies faces and produces no false positives under normal indoor lighting.
 
**Method:**
- Monitored serial output (`idf.py monitor`) while standing in front of the camera at close range (under 1m) and at an angle, confirming detection fired correctly in both cases.
- Also left the camera running with no one in frame for several minutes to check for false positives.
**AXP313A power-on verification:** Before testing the model itself, confirmed the camera rails came up correctly by reading back AXP313A register `0x10` over I2C after `axp313a_power_on()` and checking the enable bits matched what was written. Failure here produces `esp_camera_init() FAILED`. Once rails were verified stable, this error disappeared.
 
**Results:** Detection fired reliably for frontal faces at close range. At steep angles or distances beyond ~1m, detection became inconsistent, which is expected given the model is optimized for frontal 240×240 input. No false positives were observed with an empty frame.
 
**Frame buffer timeout fix:** During early testing, `cam_hal: Failed to get frame: timeout` appeared frequently. Isolated this to a single frame buffer (`fb_count = 1`) being held by the detection pipeline while the upload task also tried to acquire it. Fix: set `fb_count = 2` in `camera_config_t`. After this change, the timeout error did not appear in 50+ subsequent detection cycles.
 
**JPEG corruption fix:** Initial upload images showed horizontal scan-line artifacts. Isolated to `fmt2jpg()` being called with a hardcoded `PIXFORMAT_RGB565` argument that didn't match the actual buffer format in some build configurations. Replaced with `frame2jpg(fb, ...)`, which reads `fb->format` directly. Corruption disappeared entirely after the change.


## 5.2 Integration Testing: 

- PIR sensor was tested by checking whether motion could wake the ESP32-S3.
- Doorbell button was tested as both an interrupt trigger and EXT1 wakeup source.
- Passive buzzer was tested using LEDC PWM, because a passive buzzer requires a frequency signal and cannot ring properly with only `gpio_set_level()`.
- Camera capture and ESP-WHO detection were tested using serial monitor output.
- HTTP image upload was tested by checking whether images arrived at the server.
- MQTT publishing was tested by checking broker/server logs.
- Deep sleep was tested by confirming that the device returned to sleep after detection/upload work completed.


## 5.3 Challenges & Solutions: 
### Challenge 1: Camera never initializes, AXP313A power rails
 
**Symptom:** `esp_camera_init()` returned `ESP_FAIL` every time, regardless of pin configuration.  
**Root cause:** The FireBeetle 2 ESP32-S3 uses an AXP313A PMIC to control the camera's power rails (AVDD, DVDD, DOVDD). The `esp-who` library assumes the camera is always powered; on this board it is not.  
**Solution:** Wrote a custom `axp313a_power_on()` function that initializes the I2C master bus on GPIO 1/2, writes the enable and voltage registers (`0x10`, `0x16`, `0x17`), and waits 500ms for rails to stabilize before calling `esp_camera_init()`. Added a second I2C bus scan after power-on to confirm the OV2640 became visible at address `0x30`.
 
---
 
### Challenge 2: `cam_hal: Failed to get frame: timeout`
 
**Symptom:** Intermittent frame grab timeouts appearing in serial logs during face detection + upload testing.  
**Root cause:** `fb_count = 1` meant the single frame buffer was held by the detection pipeline at the same time the upload task called `esp_camera_fb_get()`.  
**Solution:** Increased `fb_count` to 2 and set `fb_location = CAMERA_FB_IN_PSRAM`. With two buffers in the 8MB PSRAM, the pipeline and upload task can each hold a buffer simultaneously. Timeouts did not recur after this change.
 
---
 
### Challenge 3: Corrupted JPEG images (horizontal scan lines)
 
**Symptom:** Images arriving at Flask had visible horizontal bands of noise across the frame.  
**Root cause:** `fmt2jpg()` was called with a hardcoded `PIXFORMAT_RGB565` argument. In some build configurations the actual frame buffer format differed, causing the JPEG encoder to misinterpret the pixel data.  
**Solution:** Replaced `fmt2jpg(fb->buf, fb->len, fb->width, fb->height, PIXFORMAT_RGB565, ...)` with `frame2jpg(fb, 80, &jpeg_buf, &jpeg_len)`. The latter reads `fb->format` directly from the frame buffer struct, eliminating any format mismatch. Corruption was completely resolved.
 
---
 
### Challenge 4: Excessive serial logging from detection model
 
**Symptom:** Serial monitor was flooded with `Stage 1 candidates: 0` lines at every frame, making it impossible to read meaningful debug output.  
**Root cause:** The `human_face_detection` component logs at `ESP_LOG_INFO` level by default, printing candidate counts every frame.  
**Solution:** Added `esp_log_level_set("human_face_detection", ESP_LOG_NONE)` at startup to suppress all output from that component. Meaningful application logs (detection events, upload status, WiFi events) remained visible.
 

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
### Now → Apr 15 (Proposal Presentation)
* Finalize pipeline design and block diagram for presentation
* Wiki page live with approved proposal and block diagram
* Apr 15 → Apr 20 (Checkpoint A: Wiki Setup)
* Board ordered and arriving this window
* Set up ESP-IDF toolchain and verify it builds for ESP32-S3 target
* Research ESP-WHO native ESP-IDF integration and OV2640 camera component
* Begin MobileFaceNet TFLite model conversion offline
* Write camera initialization and GPIO config code in ESP-IDF ready to flash on arrival
### Apr 20 → Apr 29 (Milestone 3: Progress Demo)
* Board arrives: immediately flash and verify OV2640 streams via ESP-IDF camera driver
* Continue offline model quantization work
* Integrate ESP-WHO natively on ESP-IDF
* Configure FreeRTOS tasks: Core 0 for web server, Core 1 for camera/inference pipeline
* Wire doorbell button with GPIO interrupt handler
* Wire PIR sensor GPIO interrupt for passive detection
Demo target: PIR or button triggers capture → ESP-WHO detects face → cropped JPEG served to dashboard with [Unknown] label
### Apr 29 → May 6 (Checkpoint B: Integration)
* TFLite Micro inference arena allocated explicitly in PSRAM
* MobileFaceNet embedding generation running on Core 1
* Cosine similarity matching against flash-stored embedding database
* Name or [Unknown] label appearing on dashboard
* FreeRTOS queues handling data passing between tasks cleanly
* Wiki updated with memory map, task architecture, testing evidence
### May 6 → May 13 (Final Demo)
* Full pipeline stable across extended testing in demo environment
* Stretch goals: relay door lock, I2S microphone audio capture and playback on dashboard
* Final code cleaned, commented and submitted
* Wiki completed with full system documentation

# 8. Appendices & References

## 8.1 Source Code Repository: 
Link to your GitHub/GitLab repo.

## 8.2 References: 
Links to datasheets, tutorials, academic papers, and course materials used during development.