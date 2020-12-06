# G1 Page - IoT Based AC Controller Unit
GitHub repo link: https://github.com/iTankurBank/IoT-Based-AC-Controller-Unit-System.
This repo includes the CubeMX file for the F303K8, the F303K8 Keil Vision files, the .INO file for the ESP32 on Arduino IDE, and finally, the .HTML and .CSS files needed to be loaded into the ESP32 through Arduino IDE. Also, the link to our Google Slides presentation (checking the history of it, you will be able to traverse through different milestones).

# General implementation
- Essentially, the ESP32 connects to WiFi (has to be the same as the computer it's connected to whilst programming) and hosts a Web Server with .HTML and .CSS pages loaded into the ESP32. It is connected to the STMF303K8 microcontroller through UART2, and that microcontroller is connected to a temperature sensor, Infrared Receiver, and Infrared Emitter modules.

- The hosting of the Web Server is handled by the ESPAsyncWebServer library. By checking our repo, more specifically the .INO and .HTML files, you will be able to find how to communicate with this Web Server.

- By connecting the temperature sensor to the i2C and successfully getting the readings onto the F303K8, HAL_UART_Transmit(huart2...) will send it from the F303K8. On the Arduino side, Serial2.readString() will read from UART2. Whilst sending we added an apostrophe at the end of each temp reading being sent, and we used the Serial2.readStringUntil(') to have the reading done better. 

# Potential Errors
- Do not try to use UART1 on the ESP32. It is not fully supported. The GPIO pins for it aren't properly accessible either, it requires tinkering with the software, but don't attempt it, it's best to stick with UART0 or UART2. UART0 and UART2 are supported and the pins are accessible (highlighted in the datasheet). UART0 is also communicated through the USB, so it helps with debugging onto Arduino IDE's monitor. 

- When writing from the ESP to the F303, DO NOT use the Serial2.write, use Serial2.print or Serial2.println (this will just add a \n) to the end of what's being sent). The .write only sends bytes at a time through the interface, the .print will send the entire char array straight away.

- Be careful of the difference between String and string. The "string" library is not supported in Arduino, it's only the "String" library. Yes, they are different. The problem mostly arises when getting commands off of the Web Page (it uses the "string" there). Using the function "toCharArray" ended up helping us here, but it's important to point out that these two libraries are very different.


