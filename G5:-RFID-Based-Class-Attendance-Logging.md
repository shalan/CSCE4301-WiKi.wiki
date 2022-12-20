# RFID-Based Class Attendance Logging
## Group Members
1. Adham Meligy - 900181762
2. Ahmad Shaaban - 900171600
3. Amr Abdalla - 900172775
4. Mohamed Mansour - 900172822

## Repos
- [ESP32 Attendance Logger Repo](https://github.com/nyuriumuri/RFIDAttendanceLogger.git)
- [Web Server Repo](https://github.com/nyuriumuri/attendance-logger-web.git)

## Motivation
Traditional methods of attendance logging (roll call, pen and paper, etc) are cumbersome. They take away time from lecturing, can be easily tampered with. In addition, traditional logging methods require additional bookkeeping to be compiled into meaningful data which reflects trends such as student attendance/absence ratios. In this project, we suggest and prototype a solution which utilizes cheaply and readily available NFC Student ID cards to automate the process of attendance logging.
## Solution
Using cheap and widely available components, we create a logging system which:
* Automatically logs students
* Is capable of sending notifications students regarding where they stand in terms of absences
* Saves time on the cumbersome pen-and-paper logging process

## Software
![software tools used](https://user-images.githubusercontent.com/31044841/208577703-c33f1c8a-0d87-4d8b-84b8-126a758e1836.jpg)
- Arduino IDE
- SvelteKit (using TypeScript)
- PocketBase (For storing data) 

## Hardware
### 1. ESP32 MCU
![ESP32-Development-Board](https://user-images.githubusercontent.com/31044841/208579117-1ac8206f-05c0-4ceb-a322-57f230baf20e.jpg)
### 2. RC522 RFID Reader
![RC522 RFID Reader](https://user-images.githubusercontent.com/31044841/208579474-8c36ec8e-1081-4034-a4b4-1ad955450482.jpg)
### 3. LEDs
![LEDs](https://user-images.githubusercontent.com/31044841/208579836-2abe97d4-deef-4469-b179-4d2e179dfe7c.jpg)
### 4. Buzzer
![Buzzer](https://user-images.githubusercontent.com/31044841/208579896-621a70b5-8069-4645-bb4f-185ab4cf012b.jpg)
### 5. 3.7V Battery
![3.7v battery](https://user-images.githubusercontent.com/31044841/208581420-8f29a484-8d39-4f56-be3e-e8377bc969df.jpg)

## System Block Diagram
![Block Diagram](https://user-images.githubusercontent.com/31044841/208582031-e89dc092-05a1-48b8-941f-8bf97a99d038.png)

Communication between the hardware components and the webserver is implemented through MQTT. 

## Web Interface

### Logging Page
![image](https://user-images.githubusercontent.com/81811871/208611919-37f96801-1b6a-460c-92b4-b5959af5fc79.png)


Users can download attendance data for a course on a spreadsheet:
![image](https://user-images.githubusercontent.com/81811871/208611757-c1a002e0-35be-4ccc-9b00-50df745dd957.png)

## Demo

[Demo Video](https://drive.google.com/file/d/1FEtrBdS6fDU6jxxaYv6VAPlF837HeVEf/view)

## Progress I:
- [x] Interfaced RC522 with ESP32 Micro Controller
- [x] ESP32 broadcast RFIDs over websocket
- [x] Implemented minimal client to display attendance
- [ ] Add buzzer and LEDs to indicate circuit status
- [ ] Persistent storage for attendance data
- [ ] Battery power source
- [ ] Change ESP32's wifi credentials without re-uploading the program

## Progress II:
- [x] Interfaced RC522 with ESP32 Micro Controller
- [x] ESP32 broadcast RFIDs over websocket
- [x] Implemented minimal client to display attendance
- [x] Add buzzer and LEDs to indicate circuit status
- [x] Persistent storage for attendance data
- [x] Battery power source
- [x] Change ESP32's wifi credentials without re-uploading the program
- [x] 3D Printed Casing

## Future Work:
* Implement the email notification System
* Improve the 3D Printed Case
* Visualize the data collected over time to illustrate trends in a dashboard
* Deploying webserver and database to a hosting service

## Limitations: 
* Time Constraints
* 3D Printing time constraints
* Key Protection of NFC Memory

## References and Libraries:
- [ESP32 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
- [RCC522 Datasheet](http://www.handsontec.com/dataspecs/RC522.pdf)
- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer.git)
- [Arduino MFRC522 v2](https://github.com/OSSLibraries/Arduino_MFRC522v2.git)
