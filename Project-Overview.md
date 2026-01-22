# Overview
The goal of this project is to implement an IoT temperature sensor node to learn more about industry-standard IoT practices.
This project will include the following features:
- Custom temperature sensor and LED drivers
- MQTT publishing
- OTA updates
- Secure boot

![block-diagram](https://github.com/danielpardo716/final-project-danielpardo716/blob/main/docs/block-diagram.png)

# Target Build System
This project will use the Yocto build system.

# Hardware Platform
This project will be targeted towards Raspberry Pi Zero W.
Additional testing will occur on a QEMU target before flashing to hardware.

# Open Source Projects Used
The following open-source projects and Yocto layers will be used:
- meta-oe
- meta-raspberrypi
- meta-security
- meta-secureboot
- SWUpdater

# Previously Discussed Content
I plan to use aesdchar and its associated scripts as a starting point for the device drivers.

# New Content
I plan to implement some new concepts not yet covered in the course, including a secure bootloader, OTA updates, and MQTT.

# Shared Material
I will leverage the following wiki pages:
- [Build-basic-YOCTO-image-for-RaspberryPi](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi)
- [Using libgpiod to access GPIO](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Using-libgpiod-to-access-GPIO)
- [Enabling-SPI-on-Raspberry-Pi-Yocto](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-SPI-on-Raspberry-Pi-Yocto)
- [MQTT-Using-Mosquitto-on-Yocto](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/MQTT-Using-Mosquitto-on-Yocto)
- [WiFi-and-ssh-Configuration-on-RaspberryPi-with-Yocto-Image](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/WiFi-and-ssh-Configuration-on-RaspberryPi-with-Yocto-Image)

# Source Code Organization
The source code will be organized in a mono repo at [final-project-danielpardo716](https://github.com/danielpardo716/final-project-danielpardo716).

# Schedule Page
See [Wiki/Schedule](https://github.com/danielpardo716/final-project-danielpardo716/wiki/Schedule)