# Overview
This page provides an overview of Swapnil Ghonge's contribution to the AESD Final Project - Battery Monitoring System.
# Video Outline
See [Video.](https://drive.google.com/file/d/1fXHKsINxg8w7PFukqbFalSRjBKbx8tQI/view?usp=drivesdk)
* Interfacing BME280 Sensor over I2c Bus
* Communication between the server and client to pass the sensor data.
* Implementation of a Message Queue using mqueue.h library to receive the sensor data in the server and send to client

# Challenges
The most difficult challenges I faced when implementing this project were:
* Implementing I2C bus on raspberry pi. 
* Adding socket and client & server.c files as a package.
* Communication between Server and Client over Ethernet. 
# Lessons Learned
* Understanding concepts of Buildroot in-depth and building images for target hardware.
* Understanding open source resources like Buildroot documentation, PiGPIO library. I2C detect.