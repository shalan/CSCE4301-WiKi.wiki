# Submitted By

MagdElDin AbdalRaaof: [MagdElDinAhmed](https://github.com/[MagdElDinAhmed](https://github.com/MagdElDinAhmed))
Tarek Kassab: [TataKassab](https://github.com/tatakassab)
Youssef Mansour: [youssef-mansor](https://github.com/youssef-mansor)

# Github Repo

https://github.com/youssef-mansor/stm32-wakemath-system

# The Proposal

WakeMath is an embedded systems project built on the STM32 Nucleo-L432KC.
It detects prolonged inactivity using a PIR motion sensor, triggers a buzzer alarm,
and requires the user to solve a math challenge on a Qapass LCD using the
Digilent Pmod KYPD keypad before the alarm will stop.
Additionally, a mobile app will be used to change settings of the alarm like the duration before activation.

# Current HW Block Diagram

<img width="781" height="341" alt="Untitled" src="https://github.com/user-attachments/assets/a5f881e9-ab41-4924-b371-a86eef05d194" />

# Proposed Components

All hardware was provided courtesy of the CSCE Workshop.

## STM32-L432KC

![F1438574-01-3179008049](https://github.com/user-attachments/assets/181500ab-4c93-447e-aba2-848e5e1ff5a7)

The STM32-L432KC is a significantly weaker board than the original Raspberry Pi 4 as intended. Additionally, the CubeMX software allows for easy pin and connectivity configuration. Furthermore, our lab work provides us with a solid basis for how to program for this board.

## HC-SR501 PIR Motion Sensor

![hc-sr501-pir-ir-passive-infrared-motion-detector-sensor-module-for-arduino-diy-450778_480x480-1424195945](https://github.com/user-attachments/assets/8c11cdd9-8b0b-40a2-a8f6-ba62801b77fe)

This PIR motion sensor proved effective at detecting motion in one of the senior projects presented back in the Spring 2025 semester. Alternatives such as heart rate monitors were considered, but this was the least invasive. Most importantly, it is significantly cheaper than the Raspberry Pi Camera it is meant to replace.

## Keypad (Pmod KYPD)

![2335471-3684496124](https://github.com/user-attachments/assets/1beb4414-a359-4276-96d9-bc8c1954c445)

Its availability combined with ease of use makes it perfect for the portion of our application that requires solving the math problems.

## LCD Screen (LCD1602 I2C)

![i2c-serial-lcd-1602-module-1581311608](https://github.com/user-attachments/assets/4dba0878-850a-46b8-8c8a-e8ee5a72424c)

The use of the I2C version was necessary to conserve pins on the board and the LCD is meant to display the math problems on screen as well as the user's answer as they are writing it.

## Buzzer

(Not exact photo)

![D_NQ_NP_932322-MLM46724371667_072021-V-1363314137](https://github.com/user-attachments/assets/d4792b26-2e6b-4997-a09c-969fad83c41c)

It turns on when the alarm signal is activated and only turned off when the math problem is solved.

# First Update

 