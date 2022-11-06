# Overview
This project aims to prototype a parameter measuring module for a battery management system to measure temperature and humidity inside a battery module thereby detecting its lifetime. The temperature is measured by TMP102 (I2C) sensor and humidity is measured by DHT11 sensor (Serial One wire Protocol). A client-server model with Raspberry PI is being utilized for this prototype communicating via Socket Communication. The server device is configured with a kernel image generated using buildroot and transmits the temperature and humidity values continuously to the client device. On the client side, the Raspberry PI is interfaced with an LCD and motor which displays an indication message. The motor speed modulates based on a threshold condition.

#Target Build System
We will use buildroot as a target build system, for both client and server boards.
