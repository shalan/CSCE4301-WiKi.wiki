# Smart Food Freshness Monitor

| Name       | GitHub                                       |
| ---------- | -------------------------------------------- |
| Amal Fouda | [amalfouda](https://github.com/amalfouda)    |
| Omar Saleh | [omaranwar1](https://github.com/omaranwar1)  |

**GitHub Repo:** https://github.com/amalfouda/Smart-Food-Freshness-Monitor.git

---

# 1. The Proposal

## Abstract / Elevator Pitch

The Smart Food Freshness Monitor is a small device you put inside or next to
a food container that tells you when food is starting to go off, before you
can see or smell it. It reads the gases that spoiling food gives off using two
gas sensors (an MQ-135 for ammonia and general VOCs, and an MQ-3 for ethanol),
plus a DHT22 for temperature and humidity, and turns all of that into one
freshness score from 0 to 100 on a small LCD screen.

We built it because food waste is a growing problem in Egyptian households,
made worse by rising food prices and frequent power cuts that quietly raise
refrigerator temperatures without the owner noticing. People end up tossing things only once
they already look or smell bad. By then it's too late. We wanted a way
to catch food while it's still on the way down, so it can be used or frozen in
time.

To make the score actually meaningful, you press a button to pick what kind of
food you're checking (meat, bread, fruit, or dairy). Each option uses
different sensor weights, since for example ethanol matters a lot for fruit
but barely matters for meat. The screen then shows FRESH, WARN, or SPOIL as
things change. It all runs on an STM32L432KC (NUCLEO-L432KC) board with
FreeRTOS, and we power it from an 18650 battery so it doesn't need to be
plugged into anything.

**Presentation Slides:**
- Proposal: [View on Canva](https://canva.link/37slgwo965ofa90)
- First Milestone: _placeholder_
- Final: [View on Canva](https://canva.link/37slgwo965ofa90)

## Project Objectives & Scope

### Minimum Viable Product (MVP) *delivered*

- Read ammonia and VOC levels continuously using **MQ-135**
- Read ethanol and fermentation gases using **MQ-3**
- Read temperature and humidity using **DHT22**
- Allow the user to select a food type (meat, bread, fruit, or dairy) using
  a push button, loading the correct gas-weight profile for that food
- Compute a **weighted freshness score (0–100)** updated every 5 s
- Display live score, temperature, humidity, freshness label, and active food
  mode on a 16×2 LCD
- Self-calibrate in clean air and snap the score to 100 when sensors are
  near baseline
- Power the system from an 18650 lithium cell via a TP4056 charge module
  and MT3608 boost converter (5 V) 

### Stretch Goals *future work*

- Wireless alerting to push a notification when a food drops to
  WARN/SPOIL while the user is away
- On-device data logging and a companion app to chart freshness trends over
  time
- Per-sensor  calibration against reference gases for true (lab-grade)
  PPM readings instead of relative estimates
- Expanded food library beyond the four base profiles (e.g. fish, cooked
  leftovers, vegetables)

## Functional Requirements

Each requirement below is testable and is traced to the evidence in
[§6.3 Performance Metrics](#63-performance-metrics) and the testing tables
in [§5](#5-testing-validation--debugging).

| ID    | Requirement |
|-------|-------------|
| FR-1  | The system shall continuously sample MQ-135 (NH₃/VOC) and MQ-3 (ethanol) without blocking the UI |
| FR-2  | The system shall read temperature and humidity from the DHT22 |
| FR-3  | The user shall be able to select one of four food types (meat, bread, fruit, dairy) via a push button | 
| FR-4  | Selecting a food type shall load that food's gas-weight profile |
| FR-5  | The system shall compute a 0–100 freshness score and refresh it at least every 10 s | 
| FR-6  | The LCD shall display the active food mode, freshness label, score %, and sensor readings | 
| FR-7  | The score shall classify freshness into FRESH / WARN / SPOIL bands | 
| FR-8  | In clean air the system shall report a score of 100 (FRESH) |
| FR-9  | The system shall run on its  18650 battery circuit |

## Food Type Threshold Reference Table

The freshness score algorithm loads a different gas-weight profile depending
on the selected food type. The thresholds below are grounded in published
food-science literature and sensor characterization studies, and define what
the MQ-135 (ammonia/VOCs), MQ-3 (ethanol), and DHT22 (temperature/humidity)
are expected to read at each freshness stage inside a small sealed enclosure
over a ~20-minute observation window.

| Food | Primary Spoilage Gases | MQ-135 Fresh (ppm) | MQ-135 Borderline (ppm) | MQ-135 Spoiled (ppm) | MQ-3 Fresh (ppm) | MQ-3 Borderline (ppm) | MQ-3 Spoiled (ppm) | Safe Temp | Danger Temp | Safe RH | Danger RH |
|------|------------------------|--------------------|-------------------------|----------------------|------------------|-----------------------|--------------------|-----------|-------------|---------|-----------|
| **Meat**  | NH₃, TMA, H₂S, amines      | < 25 | 25–100  | > 100 | < 10 | 10–50  | > 50  | ≤ 4 °C    | > 4 °C  | 75–85%   | > 85%           |
| **Bread** | Ethanol (yeast), mold VOCs | < 50 | 50–150  | > 150 | < 20 | 20–100 | > 100 | 15–20 °C  | > 25 °C | < 75%    | > 85%           |
| **Fruit** | Ethanol, acetaldehyde, esters | < 50 | 50–150 | > 150 | < 30 | 30–150 | > 150 | 0–13 °C   | > 20 °C | 80–95%   | < 70% or > 95%  |
| **Dairy** | Ethanol, acetaldehyde, DMS, NH₃ | < 30 | 30–100 | > 100 | < 15 | 15–80 | > 80 | ≤ 4 °C    | > 7 °C  | 85–90%   | > 90%           |

### Sensor Weight Profile per Food Type

The weighted freshness score is computed as:
`score = w_MQ135 × s_MQ135 + w_MQ3 × s_MQ3 + w_Temp × s_Temp + w_RH × s_RH`

| Food   | w_MQ135 (NH₃/VOC) | w_MQ3 (Ethanol) | w_Temp | w_RH | Primary Reasoning |
|--------|-------------------|-----------------|--------|------|-------------------|
| **Meat**  | 0.50 | 0.15 | 0.25 | 0.10 | NH₃/amines are the most significant spoilage marker (TVB-N ≤ 15 mg/100 g, GB 2707); temperature governs bacterial doubling rate (USDA 4 °C Danger Zone) |
| **Bread** | 0.15 | 0.25 | 0.20 | 0.40 | Mold dominates spoilage; RH > 85% is the strongest predictor; yeast-ethanol is secondary |
| **Fruit** | 0.20 | 0.45 | 0.25 | 0.10 | Climacteric fruits emit ethanol as they overripen; MQ-3 is the most accessible overripeness marker; temperature sets respiration rate (Q₁₀ ≈ 2–3) |
| **Dairy** | 0.30 | 0.35 | 0.30 | 0.05 | Ethanol and acetaldehyde rise ~81% at consumer rejection threshold (7.3 log CFU/mL); NH₃ appears late; temperature is the dominant kinetic driver (≤ 4 °C rule) |

> **Sources:** TVB-N thresholds from Chinese National Standard GB 2707 and
> Bekhit et al. (Meat Science, 2021); meat headspace NH₃ from Nastiti et al.
> (Food Research, 2023) 42 ppm NH₃ at chicken spoilage; TVOC fuzzy
> boundaries from E-Sniffer (IIETA, 2025); milk VOC rejection data from MDPI
> Beverages (2023); bread mold thresholds from Puratos Group and PMC7824337;
> fruit ethanol from *Postharvest Biology and Technology* (ethanol vapor
> 250–500 ppm range); USDA FSIS Danger Zone (40–140 °F); MQ-135 and MQ-3
> sensitivity ranges from Hanwei datasheets.

---

# 2. System Architecture

## 2.1 High-Level Block Diagram

![Block diagram](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/docs/images/block-diagram.png?raw=true)

## 2.2 Subsystem Breakdown

The system is partitioned into four cooperating subsystems, all coordinated
through FreeRTOS tasks and shared global state on the STM32L432KC:

1. **Sensing subsystem**: MQ-135 and MQ-3 analog outputs are sampled by
   ADC1 in DMA circular-buffer mode so that fresh raw counts are always
   available without CPU polling. The DHT22 is read with a bit-banged
   1-Wire driver on PA5 every cycle.
2. **Scoring subsystem**: `Food_Score.c` converts raw ADC counts to a
   per-sensor spoilage percentage using a logistic (sigmoid) curve centred
   between the fresh and borderline thresholds for the currently selected
   food. Temperature and humidity contribute linearly. A weighted sum
   produces the 0–100 freshness score.
3. **User-interface subsystem** A 16×2 LCD on a PCF8574 I²C backpack
   shows the food mode, status label, score percentage, live PPM estimates,
   and temperature. A push button on PA0  cycles
   through the four food profiles with debouncing.
4. **Power subsystem** an 18650 Li-ion cell feeds a TP4056 charge
   controller; the cell output is boosted to 5 V by an MT3608 and supplied
   to the Nucleo board's VIN pin. The 3.3 V LDO on the Nucleo powers the
   sensors and LCD logic.

The four subsystems are decoupled through shared global variables
(`adc_buffer[]`, `lastScore`, `currentFoodMode`) and the FreeRTOS task
notifications, which keep each task's code simple and let the scoring loop
run at a fixed 5-second cycle without blocking the LCD Display.

---

# 3. Hardware Design

## 3.1 Component Selection

**Controller (STM32L432KC):** Chosen for its 32-bit ARM Cortex-M4 core
running at 80 MHz with a built-in FPU, which the sigmoid scoring math leans on
since it uses floating-point `expf()` calls every cycle. It also has a fast
multi-channel ADC for the two gas sensors, low-power modes that suit an
always-on monitor, and an on-board ST-LINK so we can flash and debug straight
over USB without extra hardware.

**Ammonia / VOC sensor (MQ-135):** Chosen because it responds to ammonia and
the broad mix of volatile organic compounds that come off rotting protein,
which is exactly the signature of spoiling meat and dairy. It's cheap, its
analog output drops straight onto an ADC pin, and it's well documented, so we
could focus on the scoring logic rather than sensor bring-up.

**Ethanol sensor (MQ-3):** Chosen because it's tuned for ethanol, which is the
main gas given off by overripening fruit, fermenting bread, and souring dairy.
Pairing it with the MQ-135 lets us tell different kinds of spoilage apart
instead of relying on one general gas reading.

**Temperature & humidity sensor (DHT22 / AM2302):** Chosen because it gives
both temperature and humidity from a single part over one data line, with
±0.5 °C and ±2 % RH accuracy that's good enough to catch a fridge warming up.
We used the 3-pin breakout module, which already has the pull-up resistor on
board, so the wiring stays simple.

**Display (16×2 LCD with PCF8574 I²C backpack):** Chosen to keep the wiring
and pin count down. The I²C backpack drives the LCD over just two lines (SDA
and SCL) instead of the seven parallel pins a bare HD44780 needs, which frees
GPIO and keeps the breadboard clean.

**Food-mode button:** Chosen as a single momentary push button so the user can
cycle through the four food profiles (meat, bread, fruit, dairy). We wired it
to an external interrupt (EXTI) with software debounce so a press is caught
instantly without the CPU having to poll for it.

**Power (18650 cell + TP4056 + MT3608):** Chosen so the device runs untethered
near the food instead of being tied to a wall adapter. The TP4056 safely
charges the 18650 lithium cell over USB-C, and the MT3608 boosts the cell up
to the 5 V the sensors and LCD need.

## 3.2 Schematics & Wiring

![Wiring and connections](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/docs/images/connections.png?raw=true)

### Pinout

| MCU Pin | Function           | Connected to                |
|---------|--------------------|-----------------------------|
| PA0     | EXTI0 input        | Push button (other side GND, internal pull-up) |
| PA1     | ADC1 IN6           | MQ-135 analog output (AO)   |
| PA4     | ADC1 IN9           | MQ-3 analog output (AO)     |
| PA5     | GPIO open-drain    | DHT22 DATA (3-pin module pull-up on board) |
| PB6     | I²C1 SCL           | PCF8574 SCL                 |
| PB7     | I²C1 SDA           | PCF8574 SDA                 |
| PB3     | GPIO output        | LD3 status LED              |
| VIN     | 5 V                | MT3608 boost output         |
| 3.3 V   | 3.3 V              | DHT22 V+, sensor logic side |
| GND     | Common ground      | All modules                 |

## 3.3 Bill of Materials (BOM)

| # | Component                  | Qty | Part / Notes                         | Approx. cost (EGP) |
|---|----------------------------|-----|--------------------------------------|--------------------|
| 1 | NUCLEO-L432KC dev board    | 1   | STM32L432KCU6, on-board ST-LINK V2-1 | 1250                |
| 2 | MQ-135 gas sensor module   | 1   | NH₃ / VOC, on-board comparator       | 90                 |
| 3 | MQ-3 gas sensor module     | 1   | Ethanol, on-board comparator         | 80                 |
| 4 | DHT22 (AM2302) 3-pin module | 1  | T + RH digital, 1-wire, on-board pull-up | 260             |
| 5 | 16×2 LCD + I²C backpack    | 1   | HD44780 + PCF8574                    | 150                |
| 6 | Push button (momentary)    | 1   | Tactile switch                       | 5                  |
| 7 | 18650 Li-ion cell          | 2   | 3.7 V, ~2600 mAh                     | 200                |
| 8 | TP4056 charge module       | 1   | USB-C input                          | 30                 |
| 9 | MT3608 boost converter     | 1   | Adjustable, set to 5 V               | 25                 |
| 10| Breadboard + jumpers       |  -  | Prototyping                          | 80                 |
|   | **Total**                  |     |                                      | **≈ 2 370  EGP**    |

## 3.4 Power Budget

| Rail   | Component       | Typical (mA) | Peak (mA) |
|--------|-----------------|--------------|-----------|
| 5 V    | MQ-135 heater   | 130          | 160       |
| 5 V    | MQ-3 heater     | 130          | 160       |
| 5 V    | LCD backlight   | 25           | 40        |
| 3.3 V  | STM32L432KC     | 8 (run)      | 15        |
| 3.3 V  | DHT22           | 1.5          | 2.5       |
| 3.3 V  | PCF8574 logic   | 0.5          | 1         |
|        | **Total**       | **≈ 295 mA** | **≈ 380 mA** |

An 18650 at 2 600 mAh therefore provides roughly **6–8 hours** of continuous
runtime at typical draw. The MT3608 can sustain up to 2 A at 5 V, which is
well above peak demand.

---

# 4. Software Implementation

## 4.1 Software Architecture

The firmware is built on **FreeRTOS (CMSIS-RTOS v2)** running on top of the
ST HAL. CubeMX generates the peripheral init code; application logic lives in
four tasks declared in `Core/Src/main.c` and bodies in the same file:

| Task             | Stack | Priority      | Period   | Responsibility |
|------------------|-------|---------------|----------|----------------|
| `defaultTask`    | 128 W | Normal        | 1 s tick | Idle / heartbeat |
| `SensorReadTask` | 512 W | AboveNormal   | 5 s loop | Read DMA buffer + DHT22, call `ComputeFreshnessScore()`, update `lastScore` |
| `DisplayTask`    | 512 W | Normal        | 1 s loop | Render the LCD from `lastScore` and `currentFoodMode` |
| `ButtonTask`     | 256 W | High          | event    | Sleeps on a task notification from the EXTI0 ISR, debounces, advances `currentFoodMode`, re-enables the IRQ |

Shared state (`adc_buffer[]`, `lastScore`, `currentFoodMode`) is plain global
memory protected by the fact that producers and consumers write/read
independent fields no mutex is required for the current cadence.

## 4.2 Flowcharts & State Machines

**Boot sequence**

```mermaid
flowchart TD
    A[Reset] --> B[HAL_Init &<br/>SystemClock_Config<br/>80 MHz MSI+PLL]
    B --> C[MX_GPIO / ADC1 / DMA /<br/>I2C1 / TIM2 / USART2 Init]
    C --> D[osKernelInitialize<br/>create 4 tasks]
    D --> E[osKernelStart]
    E --> F[SensorReadTask warm-up<br/>33 s heater stabilisation]
    F --> G[ADC DMA continuous +<br/>DisplayTask shows<br/>'Initializing…']
    G --> H[Steady state:<br/>scoring loop @ 5 s<br/>LCD refresh @ 1 s]
```

**Food-mode state machine** (driven by button press)

```mermaid
stateDiagram-v2
    [*] --> MEAT
    MEAT --> BREAD: press
    BREAD --> FRUIT: press
    FRUIT --> DAIRY: press
    DAIRY --> MEAT: press
```

**Freshness state machine** (output of every scoring cycle)

```mermaid
flowchart LR
    S([score]) --> Q{score &ge; 70?}
    Q -- yes --> F[STATUS_FRESH<br/>LCD: 'FRESH']
    Q -- no --> Q2{score &ge; 40?}
    Q2 -- yes --> W[STATUS_WARN<br/>LCD: 'WARN ']
    Q2 -- no --> SP[STATUS_SPOIL<br/>LCD: 'SPOIL']
```

## 4.3 Key Algorithms

### 4.3.1 Sigmoid-based gas-sensor spoilage

Raw ADC counts are mapped to a per-sensor spoilage percentage using a
logistic curve centred between the fresh and borderline thresholds:

```c
half_band = (border_adc - fresh_adc) / 2
mid       = (fresh_adc + border_adc) / 2
k         = ln(19) / half_band      // ≈ 2.944 / half_band
spoilage  = 100 / (1 + exp(-k * (raw - mid)))
```

`k` is derived so that the curve reads ~5 % at `fresh_adc` and ~95 % at
`border_adc`. This gives a smooth, monotonic response that doesn't snap
between bands.

### 4.3.2 Linear T / RH spoilage ramps

```c
temp_spoilage = clamp01((temp_c - safe_max) / 15) * 100
rh_spoilage   = clamp01((rh - rh_safe_max) / (rh_danger_max - rh_safe_max)) * 100
```

15 °C above `safe_max` is treated as the “fully spoiled by temperature”
boundary. RH ramps between the food's safe and danger humidity bands.

### 4.3.3 Weighted score & clean-air snap

```c
weighted_sum = w_MQ135*s_MQ135 + w_MQ3*s_MQ3 + w_Temp*s_Temp + w_RH*s_RH
score        = 100 - weighted_sum / sum(w_*)
```

Because the sigmoid never returns exactly 0, in still clean air the score
would idle around 97–98 %. We **snap the score to 100** when both raw ADC
readings are within +10 counts of the calibrated clean-air baselines
restoring a clean “100 %” read for the user.

### 4.3.4 PPM display estimate

For the LCD's live PPM readout, raw ADC counts are linearly mapped onto each
sensor's documented full-scale range:

- MQ-135: 0–400 counts ↦ 0–200 ppm NH₃/VOC
- MQ-3: 0–4095 counts ↦ 0–400 ppm ethanol

This is a coarse estimate true PPM requires a logarithmic Rs/R0 mapping
per the Hanwei datasheet but it is sufficient for relative monitoring.

## 4.4 Development Environment

- **MCU:** STM32L432KCU6 (NUCLEO-L432KC dev board)
- **IDE:** Keil µVision MDK-ARM v5.38 with Arm Compiler 6
- **Configurator:** STM32CubeMX 6.10 (peripheral init + FreeRTOS setup)
- **HAL:** STM32Cube FW_L4 v1.18.0
- **RTOS:** FreeRTOS via CMSIS-RTOS v2
- **Debugger:** ST-LINK V2-1 (on-board)
- **Version control:** Git + GitHub

---

# 5. Testing, Validation & Debugging

## 5.1 Unit Testing

| Module        | Test                                                          | Outcome |
|---------------|---------------------------------------------------------------|---------|
| `lcd_i2c`     | Write static strings to row 0 / row 1 immediately after boot  | ✅ Verified all 32 cells render |
| `Food_Score`  | Bench-fed synthetic ADC values for each food profile and verified score | ✅ All four profiles return 100 % @ baseline, 0 % @ saturation |
| `dht22`       | Read sensor in known room conditions (~24 °C, ~55 % RH)       | ✅ Within ±0.5 °C |
| Button ISR    | Tapped button 15-20 in a row, counted mode changes             | ✅ No phantom presses after debounce window added |

## 5.2 Integration Testing

End-to-end behaviour was validated using known stimuli inside the enclosure:

| Stimulus              | Mode  | Expected outcome           | Result |
|-----------------------|-------|----------------------------|--------|
| Clean room air        | any   | score = 100, FRESH         | ✅      |
| Hand sanitizer (ethanol-rich) | BREAD | score → SPOIL within 30 s  | ✅      |
| Hand sanitizer        | MEAT  | score remains FRESH        | ✅ (validates that MEAT correctly down-weights ethanol) |
| Spoiled dill (real sample) | FRUIT| score → SPOIL              | ✅ see demo video |


## 5.3 Challenges & Solutions

- **MQ sensor warm-up** both MQ-135 and MQ-3 produce varying
  readings for ~30 seconds after power-on as the internal heater stabilises.
  *Solution:* `SensorReadTask` blocks for 33 s before its first scoring
  iteration, and the LCD displays a clear `Initializing…` banner until
  then.
- **Button bounce caused phantom mode changes** a single tap could cycle
  through two or three modes.
  *Solution:* the EXTI0 ISR immediately disables itself, notifies the
  `ButtonTask`, which waits 50 ms, samples the pin, waits for release, then
  re-enables the IRQ.

## 5.4 Known Limitations

- **PPM values are estimates, not lab-grade.** The MQ sensors are mapped
  linearly from ADC counts onto a nominal full-scale PPM range. A true
  concentration reading requires per-sensor Rs/R₀ calibration against
  reference gases (logarithmic curve from the Hanwei datasheet). The values
  are reliable for *relative* trend monitoring, not absolute air-quality
  measurement.
- **Single-point calibration.** Clean-air baselines are captured once after
  warm-up; the system does not compensate for long-term sensor drift,
  ambient temperature effects on the MQ heaters, or sensor aging.
- **MQ heater warm-up delay.** The system needs ~33 s after power-on before
  the first valid score, so it is not suited to instantaneous spot checks.
- **No data logging or connectivity.** Readings are shown live on the LCD
  only; there is no historical logging, wireless alerting, or companion app
  in the current build.
- **Thresholds are literature-derived, not empirically fitted per food
  item.** The gas-weight profiles come from published food-science ranges;
  individual products (e.g. a specific cheese vs. milk) may spoil at
  somewhat different gas signatures.
- **Shared global state without mutexes.** The current task cadence makes
  data races benign, but the design would need explicit synchronisation if
  task periods or priorities changed significantly.

---

# 6. Results & Demonstration

## 6.1 Final Prototype

![Final prototype on bench](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/docs/images/connections.png?raw=true)

![LCD live demo](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/docs/images/lcd-demo.png?raw=true)

## 6.2 Video Demonstration

- [Changing food modes demo](https://github.com/user-attachments/assets/2d888a54-9fe3-4e32-b70f-12c1d8b9b7e7)
- [Spoiled dill score drops to SPOIL](https://github.com/user-attachments/assets/ac265d47-4b94-411a-9478-dec1e55d7a4c)

## 6.3 Performance Metrics

| Metric                                  | Target  | Measured |
|-----------------------------------------|---------|----------|
| Score-update latency                    | ≤ 10 s  | 5 s      |
| LCD refresh rate                        | ≥ 0.5 Hz| 1 Hz     |
| Cold-boot to first valid score          | ≤ 60 s  | ~33 s    |
| Score differentiation MEAT vs BREAD on ethanol | distinct | ✅ MEAT stays FRESH, BREAD drops to SPOIL |

---

# 7. Project Management

## 7.1 Division of Labor

| Member     | Primary responsibilities |
|------------|--------------------------|
| Amal Fouda | LCD integration in code, sensor calibration, connecting sensors and debugging, freshness-score algorithm, power subsystem with batteries, wiring & enclosure|
| Omar Saleh | DHT22 integration in code, sensor calibration, freshness-score algorithm, connecting sensors and debugging, wiring & enclosure, scientific-literature review for thresholds |

Both members co-authored the proposal, the milestone report, and this wiki.

## 7.2 Timeline

![Project timeline](https://github.com/amalfouda/Smart-Food-Freshness-Monitor/blob/main/docs/images/timeline.png?raw=true)

---

# 8. Appendices & References

## 8.1 Source Code Repository

https://github.com/amalfouda/Smart-Food-Freshness-Monitor

## 8.2 References

[1] Y. Xu, Z. Liu, J. Lin, J. Zhao, N. D. Hoa, N. V. Hieu, A. A. Ganeev,
V. Chuchina, A. Jouyban, D. Cui, Y. Wang, and H. Jin, “Integrated Smart Gas
Tracking Device with Artificially Tailored Selectivity for Real-Time
Monitoring Food Freshness,” *Sensors*, vol. 23, no. 19, p. 8109, Sep. 2023.
[Online]. Available: https://doi.org/10.3390/s23198109

[2] H. Jayan, R. Zhou, C. Sun, C. Wang, L. Yin, and X. Zou, “Intelligent
Gas Sensors for Food Safety and Quality Monitoring: Advances, Applications,
and Future Directions,” *Foods*, vol. 14, no. 15, p. 2706, Aug. 2025.
[Online]. Available: https://doi.org/10.3390/foods14152706

[3] D. M. G. Preethichandra, M. D. Gholami, E. L. Izake, A. P. O'Mullane,
and P. Sonar, “Conducting Polymer Based Ammonia and Hydrogen Sulfide
Chemical Sensors and Their Suitability for Detecting Food Spoilage,”
*Advanced Materials Technologies*, vol. 8, p. 2200841, Nov. 2022.
[Online]. Available: https://doi.org/10.1002/admt.202200841
