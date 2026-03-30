# Overview
The goal of this project is to implement an IoT environmental sensor node to learn more about industry-standard IoT practices.
This project will include the following features:
- LED control using libgpiod.
- Custom BME280 environmental sensor driver with device tree integration.
- TLS-secured MQTT publishing and subscribing to an external broker.

![block-diagram](https://github.com/danielpardo716/final-project-danielpardo716/blob/main/docs/block-diagram.png)

# Target Build System
This project will use the Buildroot build system.

# Hardware Platform
This project will be targeted towards Raspberry Pi Zero W.

# Open Source Projects Used
The following open-source projects and Buildroot packages will be used:
- [dropbear](https://github.com/mkj/dropbear)
- [libgpiod](https://github.com/brgl/libgpiod)
- [BME280_SensorAPI](https://github.com/boschsensortec/BME280_SensorAPI)
- [Mosquitto](https://mosquitto.org/)
- [OpenSSL](https://openssl-library.org/)

# Previously Discussed Content
I plan to use aesdchar and its associated scripts as a starting point for the device drivers. I will also use the module_load and module_unload scripts.

# New Content
I plan to implement some new concepts not yet covered in the course, including MQTT and cryptography.

# Shared Material
I will leverage the buildroot-assignments-base hw-rpi branch, as well as the following wiki pages:
- [Setting up Buildroot for Hardware Builds](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds)
- [Raspberry Pi Hardware Support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
- [Custom I2C Kernel Driver Overview](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Custom-I2C-Kernel-Driver-Overview)
- [Libgpiod as a replacement of WiringPi](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Libgpiod-as-a-replacement-of-WiringPi)
- [Wifi Configuration](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration)
- [MQTT Using Mosquitto on Yocto](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/MQTT-Using-Mosquitto-on-Yocto)

# Source Code Organization
The source code will be organized in a mono repo at [final-project-danielpardo716](https://github.com/danielpardo716/final-project-danielpardo716).

# Schedule Page
See [Wiki/Schedule](https://github.com/danielpardo716/final-project-danielpardo716/wiki/Schedule)