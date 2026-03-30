# Overview
This page provides an overview, video demo, and reflections on my AESD Final Project.

# Video Outline
Video link: [AESD Embedded Linux Final Project](https://youtu.be/tx9VT0b3hD4)

This video demonstrates
1. Setup of repository and key components.
2. BME280 sensor driver performing reads.
3. MQTT daemons interacting with an external broker.

# Challenges
* I had originally intended on using Yocto, but my host machine ended up not being powerful enough to consistently perform builds without crashing.
* Sensor driver took a good deal of debugging. It took a while to understand the I2C subsystem and how the driver would interact with it while still being available under its own /dev/aesd_bme280 node.
* The device tree was quite the learning curve as there was limited documentation.
* When starting with TLS for MQTT, I was having an issue with certificate verification. After lots of debugging, I discovered it was because the system clock was set to 1/1/1970, and the certificates were only valid after the creation date.

# Lessons Learned
* More advanced kernel module design for sensors.
* Interacting with the device tree and how the kernel interacts with hardware peripherals.
* Implementing security best practices like TLS for network-connected devices.