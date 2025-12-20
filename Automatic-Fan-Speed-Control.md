## Project Overview
This update implements a temperature monitoring system using the DS18B20 digital temperature sensor with an STM32L432KC Nucleo board. Temperature readings are transmitted via UART for display on a serial terminal.

## Hardware Setup Specification

### Components Required
* STM32L432KC Nucleo Board
* DS18B20 Digital Temperature Sensor (TO-92 package or waterproof probe) -- [SetUP Link :)](https://randomnerdtutorials.com/guide-for-ds18b20-temperature-sensor-with-arduino/)
* 4.7kΩ Pull-up Resistor
* Connecting wires
* Breadboard

### Wiring Connections

| DS18B20 Pin | Connection | Nucleo Pin | Notes |
| :--- | :--- | :--- | :--- |
| VCC (Pin 3) | Power | 3.3V or 5V | CN3 pin 4 or CN4 pin 2 |
| GND (Pin 1) | Ground | GND | CN3 pin 2 |
| Data (Pin 2) | Data Line | PA11 (GPIO) | CN3 pin 14 |
| Data to VCC | 4.7KΩ Resistor | Between Data and VCC | Required |

### DS18B20 Pinout (viewing flat side, pins down)

| FLAT | GND DATA VCC 1 2 3


## Hardware Justification

### Why PA11 for Data Line?
* PA11 is a general-purpose I/O pin with full GPIO capabilities.
* Supports open-drain output mode required for 1-Wire protocol.
* Available on the Arduino-compatible header (easy access).
* No conflicts with USART2 or other default peripherals.

### Why 4.7kΩ Pull-up Resistor?
The DS18B20 uses the 1-Wire protocol, which requires:
* **Open-drain communication:** Both master (STM32) and slave (DS18B20) can only pull the line LOW or release it to high-impedance.
* **External pull-up resistor:** Needed to pull the line HIGH when both devices release it.

**4.7kΩ is optimal:**
* Smaller values (like 1kΩ) waste power and may prevent proper LOW signals.
* Larger values (like 47kΩ) cause slow rise times and timing errors.
* 4.7kΩ balances speed and power consumption per the DS18B20 datasheet.

### Why USART2?
* Pre-configured on the Nucleo board, connected to ST-Link USB.
* Provides virtual COM port for easy PC communication.
* No additional USB-to-serial adapter required.
* Pins PA2 (TX) and PA3 (RX) are dedicated to this function.

***

# STM32CubeMX Configuration

## System Configuration
* **Microcontroller:** STM32L432KCU6
* **System Clock:** 80 MHz (PLL from MSI 4MHz)
* **Debug:** Serial Wire (SWD)

## Peripheral Configuration

### GPIO (PA11 - DS18B20 Data)

| Parameter | Setting | Justification |
| :--- | :--- | :--- |
| **Mode** | GPIO Output | Initially output, dynamically switched to input |
| **GPIO output level** | High | Default idle state for 1-Wire bus |
| **GPIO mode** | Output Open Drain | Required for 1-Wire bidirectional communication |
| **Pull-up/Pulldown** | No pull | External 4.7kΩ resistor handles this |
| **Maximum output speed** | High | Ensures fast transitions for timing-critical protocol |

### USART2 Configuration

| Parameter | Setting | Justification |
| :--- | :--- | :--- |
| **Mode** | Asynchronous | Standard UART communication |
| **Baud Rate** | 115200 | Common rate for terminal communication |
| **Word Length** | 8 Bits | Standard data frame size |
| **Parity** | None | Error detection not critical for this application |
| **Stop Bits** | 1 | Standard stop bit configuration |
| **Hardware Flow Control** | None | Simple point-to-point communication |

## Clock Configuration
* **HSI:** Not used
* **MSI:** 4 MHz (system default)
* **PLL:** Enabled
    * **Source:** MSI
    * **PLLM:** 1 (no pre-division)
    * **PLLN:** 40 (multiply by 40)
    * **PLLR:** 2 (divide by 2)
    * **Result:** 4 MHz x 40 / 2 = 80 MHz
* **SYSCLK:** 80 MHz
* **AHB/APB1/APB2:** No division (all 80 MHz)

***

# User Code Explanation

## Include Files and Definitions

```c
#include <stdio.h> // For sprintf()
#include <string.h> // For strlen()
#define DS18B20_PORT GPIOA
#define DS18B20_PIN GPIO_PIN_11
```

**Justification:**
* `stdio.h`: Enables formatted string output for temperature display.
* `string.h`: Provides `strlen()` for determining message length for UART transmission.
* Definitions create readable code and make pin changes easier.

## GPIO Mode Switching Functions
**Purpose:** Dynamically reconfigure the GPIO pin between output and input modes.

```c

void DS18B20_GPIO_Output(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    GPIO_InitStruct.Pin = DS18B20_PIN;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_HIGH;
    HAL_GPIO_Init(DS18B20_PORT, &GPIO_InitStruct);
}

void DS18B20_GPIO_Input(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    GPIO_InitStruct.Pin = DS18B20_PIN;
    GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    HAL_GPIO_Init(DS18B20_PORT, &GPIO_InitStruct);
}
```
**Justification:**
* 1-Wire protocol requires bidirectional communication on a single line.
* **Master (STM32) writes:** Pin configured as output to send commands.
* **Slave (DS18B20) responds:** Pin configured as input to read responses.
* **Open-drain output:** Allows both devices to share the bus without conflict.
* **No internal pull-up:** External resistor provides proper pull-up strength.

## Microsecond Delay Function
**Purpose:** Provide precise microsecond-level delays.

```c

void delay_us(uint32_t us) {
    // Calibrated for 80MHz system clock
    // Each loop iteration takes approximately 5 cycles
    us = (SystemCoreClock / 1000000) / 5;
    while(us--);
}
```
**Justification:**
* **1-Wire timing is critical:** Protocol requires delays of 1-60 microseconds.
* `HAL_Delay()` is insufficient as it only provides millisecond resolution.
* **Loop-based timing:** Uses CPU instruction cycles for accurate delays.

**Calculation:**
* At 80 MHz: 80 cycles = 1 microsecond.
* `(SystemCoreClock / 1000000)` gives cycles per microsecond.
* Divided by 5 to account for loop overhead (approximately 5 cycles per iteration).
* Uses a simple `while(us--))` loop for timing.

**Why This Method:**
* More reliable than DWT (Data Watchpoint and Trace) on the L432KC.
* Self-calibrating: Uses `SystemCoreClock` for different MCU speeds.
* Simple and effective: No special hardware initialization required.
* Good enough: 1-Wire protocol has tolerance margins that accommodate minor timing variations.
* **Note:** While DWT is still enabled in main() (for potential future use), this delay function doesn't depend on it.

## DS18B20 Initialization (Presence Detection)
**Purpose:** Initialize communication and verify sensor presence.
```c
uint8_t DS18B20_Init(void) {
    uint8_t response = 0;

    // Master pulls bus LOW for 480us (reset pulse)
    DS18B20_GPIO_Output();
    HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_RESET);
    delay_us(480);

    // Master releases bus (pulled HIGH by resistor)
    HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_SET);
    delay_us(70);

    // Switch to input to read presence pulse
    DS18B20_GPIO_Input();

    // If sensor present, it pulls bus LOW
    if (HAL_GPIO_ReadPin(DS18B20_PORT, DS18B20_PIN) == GPIO_PIN_RESET) {
        response = 1; // Sensor detected
    }

    // Wait for sensor to release bus
    delay_us(410);

    return response;
}
```

**Protocol Steps:**
1.  **Reset Pulse (480µs LOW):** Master signals the start of communication.
2.  **Release (60-240µs HIGH):** Master waits for sensor response.
3.  **Presence Pulse (60-240µs LOW):** Sensor acknowledges its presence (sampled by master).
4.  **Recovery (≥480µs total time):** Both devices release the bus.

**Return Value:**
* `1`: Sensor present and responding.
* `0`: No sensor detected (check wiring/power).

**Justification:**
* Every 1-Wire transaction begins with this sequence.
* Verifies the sensor is connected and powered, which is critical for reliable communication.

## Write One Bit
**Purpose:** Write a single bit (0 or 1) to the DS18B20.
```C

void DS18B20_WriteBit(uint8_t bit) {
    DS18B20_GPIO_Output();
    HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_RESET);
    delay_us(2);

    if (bit) {
        // Write '1' slot: Pull low briefly, then release
        HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_SET);
    } 
    // Write '0' slot: Keep low for the entire duration

    delay_us(60); // Wait for remaining slot time (Master must hold '0' for ~60µs)
    HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_SET); // Ensure release
    delay_us(2); // Recovery time
}
```
**Protocol:**
* **Write 0:** Pull LOW for 60-120µs.
* **Write 1:** Pull LOW for 1-15µs, then release HIGH.

**Timing Explanation:**
1.  Pull bus LOW for minimum 1µs (start of time slot).
2.  If bit is **1**: Release immediately (sensor samples HIGH after 15µs).
3.  If bit is **0**: Keep LOW for the full 60µs (sensor samples LOW).
4.  Release bus and wait for recovery.

**Justification:**
* The sensor samples the bus 15-60µs after the falling edge.
* Master must hold the bus in the correct state during the sample window.
* Recovery time prevents slots from overlapping.

## Write One Byte
**Purpose:** Send a complete byte (8 bits) to the sensor.

**Process:**
1.  Extract least significant bit: `(data & 0x01)`
2.  Send bit using `DS18B20_WriteBit()`
3.  Shift data right: `(data >>= 1)`
4.  Repeat for all 8 bits.

**Justification:**
* 1-Wire transmits LSB (least significant bit) first.
* Right-shift efficiently processes each bit in order.
* Used for sending commands (e.g., `0x44`, `0xBE`, `0xCC`).

## Read One Bit
**Purpose:** Read a single bit from the DS18B20.
```C

void DS18B20_Write(uint8_t data) {
    for (int i = 0; i < 8; i++) {
        DS18B20_WriteBit(data & 0x01);
        data >>= 1;
    }
}
```
**Protocol:**
1.  Master initiates read slot: Pull LOW for >1µs.
2.  Master releases: Within 15µs.
3.  Sensor transmits: Holds LOW for a '0', releases for a '1'.
4.  Master samples: Between 15-60µs after the start.
5.  Recovery: Wait for the slot to complete (total slot time ≥ 60µs).

**Critical Timing:**
* Must sample between 15-60µs from the start of the time slot.
* The sensor holds data valid during this window.
* Too early or too late can lead to reading the wrong value or interfering with the next time slot.