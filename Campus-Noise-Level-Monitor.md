# Project Title: Campus Noise Level Monitor
 
| Name | GitHub |
| ------------- | ------------- |
| Mohab Bahnassy | 900212050 |
| Kirollos Zikry | 900213037 |
| Farida Said | 900221087 |
 
**Course:** CSCE 4301 - Embedded Systems
**Semester:** Spring 2026
**Primary contact:** Mohab Bahnassy - mohabbahnassy@aucegypt.edu
 
---
 
# 1. The Proposal
 
## Abstract / Elevator Pitch
 
The Campus Noise Level Monitor is an STM32L4-based embedded system that continuously samples ambient sound in a room, classifies it into one of three states (QUIET, WARN, ALARM), and responds with coordinated visual and display feedback. Sound is captured via an analog microphone module processed through the STM32 internal ADC. A push-button allows occupants to cycle through threshold presets suited to different room types (Library, Study Room, Lab), while a UART interface lets facility staff log data and fine-tune thresholds from a connected PC terminal.
 
The system encourages awareness of noise levels in shared academic spaces. By providing real-time feedback through LEDs and a Pmod CLP 16x2 LCD display, it gives occupants immediate, unambiguous signals without requiring interaction with a remote system.
 
## Project Objectives & Scope
 
**Minimum Viable Product (MVP):**
*   Analog sound sampling at 10 Hz via internal ADC (PB0).
*   Three-state classification system: QUIET, WARN, ALARM.
*   Pmod CLP LCD display showing live noise index, a visual intensity bar, and active preset.
*   Red and green LED indicators signaling threshold status.
*   Push-button preset cycling: Library (quietest), Study Room, Lab (loudest).
*   UART logging of every sample to a PC terminal at 115200 baud.
*   UART runtime threshold override commands (`SET THR WARN <n>` / `SET THR ALARM <n>`).

**Stretch Goals:**
*   Persistent threshold storage in Flash/EEPROM so settings survive power cycles.
*   CSV export mode for UART log output for easier data analysis.

---
 
# 2. System Architecture
 
## 2.1 High-Level Block Diagram
<img width="900" height="900" alt="diagram(1)" src="https://github.com/user-attachments/assets/01a5b348-1ca3-4dc1-9eec-c5f7e47998d6" />
 
## Subsystem Breakdown
 
The system is organized around the **Nucleo-L432KC** as the central processing unit. The microphone connects to an ADC-capable pin (PB0), where a burst of 64 samples is taken every 100ms to calculate a peak-to-peak value. A moving-average filter is then applied to prevent transient spikes from triggering false alarms.
 
The classification result drives two output subsystems: the GPIO-controlled red and green LEDs (PB4, PB5) and the Pmod CLP 16x2 LCD connected via an 8-bit parallel data bus. A push-button on PA10 is polled with software debounce to cycle through presets.
 
The UART2 peripheral (PA2/PA15) serves as the primary interface for facility staff. It transmits logs and receives text commands to allow runtime threshold adjustment without reflashing the device.
 
---
 
# 3. Hardware Design
 
## Bill of Materials (BOM)

| Component | Role | Interface | Source | Image |
| :--- | :--- | :--- | :--- | :--- |
| **Nucleo-L432KC** | Main MCU | — | CSCE workshop | <img width="150" alt="Nucleo-L432KC" src="https://th.bing.com/th/id/OIP.wsFNZ_owvn7I0waJjG-xkwHaFj?w=211&h=180&c=7&r=0&o=5&pid=1.7" /> |
| **Analog Microphone (MAX9812)** | Sound input | ADC / PB0 | CSCE workshop | <img width="150" alt="MAX9812" src="https://th.bing.com/th/id/OIP.1W7y0FH_KiRAcDBjKs9GdgHaHa?w=195&h=195&c=7&r=0&o=5&pid=1.7" /> |
| **Pmod CLP 16x2 LCD** | Live noise display | Parallel / PA0-PA9, PC14-15 | CSCE workshop | <img width="150" alt="Pmod CLP" src="https://th.bing.com/th/id/OIP.b2UcvM3-8_KfOnZJrrksRQHaHa?w=172&h=180&c=7&r=0&o=5&pid=1.7" /> |
| **Push-button** | Preset cycling | GPIO / PA10 | CSCE workshop | <img width="100" alt="Push-button" src="https://github.com/user-attachments/assets/90b313a9-ed3d-4b5c-acf0-a66a32af09bc" /> |
| **Red LED** | WARN/ALARM indicator | GPIO / PB5 | On-hand | <img width="100" alt="Red LED" src="https://github.com/user-attachments/assets/05179c7c-2b28-4963-be72-f936785fd27f" /> |
| **Green LED** | QUIET indicator | GPIO / PB4 | On-hand | <img width="100" alt="Green LED" src="https://github.com/user-attachments/assets/7c4f21a1-c797-4c69-a5ad-78b0e5e84912" /> |
| **USB Cable** | Power + UART | UART2 / PA2, PA15 | On-hand | <img width="100" alt="USB Cable" src="https://github.com/user-attachments/assets/c27d01ec-80c8-44cc-97fc-39bb317089ff" /> |
 
---
 
# 4. Software Implementation
 
## 4.1 Software Architecture
 
The firmware uses a bare-metal superloop with interrupt-driven sampling. The TIM2 interrupt fires every 100 ms to set a tick flag. The main loop performs the ADC read, updates the 8-sample moving-average buffer, and evaluates state transitions. UART reception is handled by an interrupt that appends characters to a ring buffer, which is processed by a command handler in the main loop.
 
## 4.2 Key Algorithms
 
*   **Peak-to-Peak Sampling:** Samples the ADC 64 times in a tight loop to find the maximum and minimum values, providing an amplitude index that is independent of DC offset.
*   **Hysteresis Logic:** To prevent rapid state oscillation, the system must stay above the ALARM threshold for 5 consecutive ticks (0.5s) to trigger an ALARM, and must remain below the WARN threshold for 30 ticks (3s) to return to QUIET.
*   **LCD Visual Bar:** A custom character or high-block mapping translates the current average noise level into a 6-segment bar on the top row of the LCD for quick visual reference.

---

# 5. Status, Testing & Progress
 
## 5.1 Subsystem Integration Status
| Subsystem | Status | Notes |
|---|---|---|
| **ADC / Mic** | **Integrated** | Successfully sampling at 10Hz; peak-to-peak logic verified. |
| **LCD (Pmod CLP)** | **Integrated** | Parallel 8-bit driver fully functional; displays bar graph and presets. |
| **UART (Log/Cmd)** | **Integrated** | Logging active; `SET THR` commands successfully update thresholds in RAM. |
| **FSM / Logic** | **Integrated** | Hysteresis and state transitions working as intended. |
| **Buzzer** | **DEPRECATED** | Removed from design to comply with quiet-space requirements. |

## 5.2 Testing Evidence
*   **Command Parsing:** Sending `SET THR WARN 500` via PuTTY results in an `OK` response and immediate update to the logic.
*   **State Stability:** Verified that short claps do not trigger an ALARM due to the 500ms delay logic, while sustained talking correctly triggers the WARN state.
*   **LCD Refresh:** Confirmed the display updates every 100ms without flickering, providing a smooth visual bar movement.

## 5.3 Remaining Bugs or Technical Risks
*   **LCD Wiring Density:** The 8-bit parallel interface requires many jumpers; physical stability is a risk until moved to a more permanent mount.
*   **ADC Sensitivity:** The current analog microphone is sensitive to power rail noise; hardware filtering or a larger software moving average may be needed.

## 5.4 Plan for Final Completion
1.  **Calibration:** Finalize default thresholds for "Library" and "Lab" environments through empirical testing.
2.  **Persistence:** Implement Flash memory writing for thresholds to ensure user settings survive a reboot.
3.  **Final Assembly:** Secure all wiring and mount the Nucleo and LCD into a prototype enclosure.

---

---
 
# 6. Results & Demonstration
 
## 6.1 Video Demonstration
 
Video Link: https://drive.google.com/file/d/15Q9QZDULCEa5W6xXgrDfJHFNiTUalKZ8/view?usp=sharing
 
> *   The video covers:
> *   The startup sequence and UART banner.
> *   State transitions from QUIET to WARN and ALARM (including the 5s hysteresis).
 
## 6.2 Performance Metrics
 
*   **Sampling Rate:** 10 Hz (Confirmed via SysTick/TIM2).

---
 
# 8. Appendices
 
## 8.2 Functional Requirements
 
| ID | Requirement |
|---|---|
| FR-1 | Sample ambient sound at 10 Hz via internal ADC |
| FR-2 | Apply 8-sample moving-average filter before threshold comparison |
| FR-3 | Maintain QUIET / WARN / ALARM states with defined hysteresis |
| FR-4 | Drive green LED in QUIET; red LED in WARN; blinking red LED in ALARM |
| FR-5 | Display noise index, intensity bar, and preset name on LCD |
| FR-6 | Cycle through three presets via button press |
| FR-7 | Accept SET THR UART commands to override thresholds at runtime |
| FR-8 | Transmit UART log entry for every sample |
| **FR-9** | **REMOVED: Audio feedback/Buzzer removed to prevent further noise.** |

---
 
> **May 3, 2026** — Wiki updated with current STM32 implementation status. Audio feedback removed. Integration verified.