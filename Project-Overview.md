# Battery Life Monitoring and Alert System
# Overview
This project aims to prototype a parameter measuring module for a battery management system to measure temperature and humidity inside a battery module thereby detecting its lifetime. The temperature is measured by TMP102 (I2C) sensor and humidity is measured by BME280 sensor (Serial One wire Protocol). A client-server model with Raspberry PI is being utilized for this prototype communicating via Socket Communication. The server device is configured with a kernel image generated using buildroot and transmits the temperature and humidity values continuously to the client device. On the client side, the Raspberry PI is interfaced with an LCD and motor which displays an indication message. The motor speed modulates based on a threshold condition.

# Block Diagram
![AESD_project (1)](https://user-images.githubusercontent.com/36632481/202308736-325f1a60-9f35-41a2-8f6a-b62c9e30d32b.jpg)


# Target Build System
We will use buildroot as a target build system, for both client and server boards.

# Hardware Platform:
1. Raspberry PI 3 (1 each for Server and Client)
2. TMP 102 Temperature Sensor.
3. DHT11 Humidity Sensor.
4. LCD Module.
5. DC motor.

# Open Source Projects
1. [Libgiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git)
2. [I2C_Example](https://github.com/shenki/linux-i2c-example/blob/master/i2c_example.c)
3. [Client_I2C_Kernel](https://docs.kernel.org/i2c/writing-clients.html)
4. [I2C_Linux](https://www.ti.com/tool/LM75SW-LINUX](https://www.ti.com/tool/LM75SW-LINUX))

# New Content
1. Socket Programming between 2 raspberry PI boards.
2. Buildroot on Raspberry PI
3. I2C and Serial communication protocol on buildroot.
4. GPIO configuration on buildroot.
5. PWM Implementation on buildroot.

# Shared Material
N/A

# Source Code Organization
* Buildroot Server will be hosted at [Buildroot Server](https://github.com/cu-ecen-aeld/final-project-swapnilghonge) 
* Buildroot Client will be hosted at [Buildroot Client](https://github.com/cu-ecen-aeld/final-project-srki3050) 
* Application Code with Server Client and Gpio will be hosted at [Application Code](https://github.com/swapnilghonge/AESD_swapnil_sricharan_shared) 

# Group Overview
**Swapnil Ghonge**
* Interfacing Humidity Sensor with Server Board.
* Implement Socket Server Programming
* Building Image on buildroot for Server
* LCD GPIO interfacing with client device.

**Sricharan Kidambi**
* Interfacing Temperature Sensor with Server Board
* Implement Socket Client Programming
* Building client image on buildroot for client.
* PWM Motor Interfacing with the client device.

# Team Members
1. Swapnil Ghonge (Embedded Software Developer)
2. Sricharan Kidambi (Embedded Software Developer)

# Schedule Page
Click [here](https://github.com/cu-ecen-aeld/final-project-swapnilghonge/wiki/Project-Schedule) to view detailed schedule page