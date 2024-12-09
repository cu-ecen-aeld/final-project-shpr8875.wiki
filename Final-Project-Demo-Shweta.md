# Climate Change Monitoring System

## Overview
The **Climate Change Monitoring System** is a project designed to monitor environmental data by utilizing two Raspberry Pi 3B devices. The primary goal of the project is to read data from a BMP180 sensor, which provides temperature and pressure readings, and transmit this data to another Raspberry Pi over MQTT. The second Raspberry Pi receives the data and displays it on LCD. This system is built using the Yocto Project, which enables a customized, lightweight build for the Raspberry Pi hardware.

### Project Goals:
- Efficiently monitor environmental conditions (temperature and pressure).
- Communicate sensor data between devices over MQTT.
- Utilise own buildin I2C Driver for communicationg with the sensor on Raspberry Pi 3B.
- Read sensor data on first Raspberry Pi 3B.
- Application for MQTT server and client to establish the communication in Python or Rust.
- Display real-time sensor data on LCD on the second Raspberry Pi 3B.
- Use Yocto to create a customized build for the Raspberry Pi 3B platform.

## Contribution
- Basic yocto setup with the basic yocto layers installed.
- Developed image by bit bake in yocto.
- Enabled UART.
- Created two python scripts to communicate with bmp180 sensor over I2C and get the values on UART.
- Created one python scripts to interface I2C Based LCD and display sensor data on LCD.
- Collaborated with Induja to finalise the publisher.py and subscriber.py
- Collabrated with Induja to do final test-setup and testing.
- Advantages of BMP180 sensor over other sensor for IoT projects.
- Worked in a team of two with Induja and me. :)

## Video Outline
- The demo video link can be found here. [Final_Demo_Shweta](https://drive.google.com/file/d/1ljb3POg4uXDCQY9BZCj_igyvgV1wK-_x/view?usp=drive_link)
- A walkthrough on code and other changes added.
- Connection of bmp180 sensor and LCD with raspberry pi 3b.
- Final test setup and testing demo.

## Challenges
- The first initial build on Raspberry Pi 3B was hard and took time to figure out right git repo to use for reference and the need layers for initial boot-up.
- The interfacing of the bmp 180 sensor and LCD on Raspberry pi 3B took time to connect the connections.
- And also since the python package that we installed initially was not have smbus, have to think and make use of low-level system calls for I2C interfacing.

## Lessons Learnt
- Learnt about interfacing the bmp 180 sensor and LCD on Raspberry pi 3B.
- Learnt to read data-sheets for sensor and lcd.
- Learnt to make use of low-level systems calls to interface with I2C.
- Learnt how to bootup yocto on Raspberry Pi 3B.

## References 
- Bmp180 sensor interface with rpi3b : https://thepihut.com/blogs/raspberry-pi-tutorials/18025084-sensors-pressure-temperature-and-altitude-with-the-bmp180?srsltid=AfmBOoohj0E8e3ScUSGWvnS-nJ7y3uECrelpVJzQlNFqnEDq8bK_J_7P
- LCD interface with raspberypi3b : https://community.element14.com/products/raspberry-pi/b/blog/posts/16x2-lcd-interfacing-with-raspberry-pi