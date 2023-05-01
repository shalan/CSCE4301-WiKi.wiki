

# Smart Security System

## Group Members
| Name | ID | Github |
| :---: | :---: | :---: |
|Abdelwahab Ganna|900194119|[abdelwahabganna](https://github.com/abdelwahabganna)|
|Hashem Abdelfatah|900192812|[HashemKhaled](https://github.com/HashemKhaled)|
|Omar Sheta|900193026|[omar-sheta](https://github.com/omar-sheta)|

## The Proposal
Home and office security is a top priority for individuals and organizations alike. Traditional security systems can be expensive and complex to set up. This project aims to develop a cost-effective, versatile, and easy-to-implement security solution using Raspberry Pi 4, providing users with essential security features, such as motion detection, virtual line/wall crossing detection, and face detection. The system will enable users to monitor their premises effectively and receive real-time alerts. In addition to this, the system will also include a low-power operation mode when security is not needed to be excessive to save energy during the times in which the users are active. 

## Initial Design

![Project_diagram drawio](https://user-images.githubusercontent.com/70941685/235547781-dd1750b6-12c0-4d58-bca4-f6177dad9e0d.png)
## Identified Components
### Hardware Components
| Component | Image | Link |
| :---: | :---: | :---: |
| Raspberry Pi 4 |<img src="https://m.media-amazon.com/images/I/61DJCWJWxkL._AC_SL1296_.jpg" alt="Raspberry Pi 4" width="30%"> | [click here](https://www.amazon.eg/-/en/RASPBERRY-PI-Computer-MODEL-MADE/dp/B0BBRT2C2S/ref=sr_1_1?crid=35ZLPVV3QRMOC&keywords=raspberry+pi+4+4gb&qid=1682957948&sprefix=raspberry+pi+4+4gb%2Caps%2C140&sr=8-1) |
| Raspberry Pi Camera V2 |<img src="https://i0.wp.com/makerselectronics.com/wp-content/uploads/2018/01/raspberry-pi-camera-hd-v2-8mpx-original-camera.webp?fit=1080%2C1080&ssl=1" alt="Raspberry Pi Camera V2" width="30%"> | [click here](https://makerselectronics.com/product/raspberry-pi-camera-board-v2-8mp) |
| PIR Motion Sensor |<img src="https://m.media-amazon.com/images/I/51YXGoZ8KzL._AC_SL1500_.jpg" alt="PIR Motion Sensor" width="30%"> | [click here](https://www.amazon.eg/-/en/Arduino-Pyroelectric-Infrared-Motion-Detection/dp/B09Z35TFL9/ref=asc_df_B09Z35TFL9/?tag=egoshpadde-21&linkCode=df0&hvadid=545019313115&hvpos=&hvnetw=g&hvrand=1768244536285694879&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9112362&hvtargid=pla-1960917104598&psc=1) |
| Raspberry Pi 7 inch HDMI Touch Screen 1024 x 600 with Portable Case |<img src="https://m.media-amazon.com/images/I/51UficsothL._AC_SL1500_.jpg" alt="Raspberry Pi 4" width="30%"> | [click here](https://www.amazon.eg/-/en/Raspberry-inch-Touch-Screen-Portable/dp/B0BF17P17L/ref=asc_df_B0BF17P17L/?tag=egoshpadde-21&linkCode=df0&hvadid=544990505173&hvpos=&hvnetw=g&hvrand=12320817145663021109&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9112362&hvtargid=pla-1891758946052&psc=1) |
|Buzzer|![buzzer-removebg-preview](https://user-images.githubusercontent.com/66432580/235498269-09e48796-bdba-410b-a129-3aeb8cc4b2e5.png)| [click here](https://store.fut-electronics.com/products/buzzer-3-v?_pos=2&_sid=4215a7f5f&_ss=r)|
| LEDs |<img src="https://user-images.githubusercontent.com/64085224/201795173-47646bdd-0995-4ba8-93cf-7180681ad7a8.png" alt="LEDs" width="30%"> | [click here](https://store.fut-electronics.com/products/led-kit-5-colors-10-pieces?_pos=3&_sid=959c6e323&_ss=r?crid=35ZLPVV3QRMOC&keywords=raspberry+pi+4+4gb&qid=1682957948&sprefix=raspberry+pi+4+4gb%2Caps%2C140&sr=8-1) |
### Software Components
- **Raspbian OS or Raspberry Pi OS**
- **Python 3.x**
- **OpenCV** (Open Source Computer Vision Library)
- **imutils:** A Python package that provides a set of convenience functions to make basic image processing tasks easier with OpenCV.
- **dlib:** A modern C++ toolkit containing machine learning algorithms and tools for creating complex software in C++ to solve real-world problems, including facial detection and recognition. For installation: `pip install dlib`
- **face_recognition:** A simple library built on top of dlib for performing face detection and recognition tasks using deep learning. For installation: `pip install face_recognition`
- **picamera:** A Python library to control the Raspberry Pi Camera Module for Python 2.7 and 3. For installation: `pip install picamera`
- **gpiozero:** A simple interface to GPIO devices with Raspberry Pi, useful for controlling external hardware like PIR sensors for motion detection.


 
