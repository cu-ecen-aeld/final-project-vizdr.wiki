# Overview

**Title**

**Monitoring System with Alarm function based on Sound Detection and CAN communication**


The robustness of CAN bus to distortions (can bus length limit can be up to 1000m) brings advantage for monitoring/alarm systems with remote sensors. The compactness of Raspberry Pi Zero boards and possibility to make relatively complex pre-handling of signal from sensors adds one more advantage. The presented project explores usage of basic Monitoring System with Alarm function via control of the color for RGB LED Hat, WS2812B. The logic of handling for sound detection uses functionality, which is similar to "Socket server with circular buffer" which was covered in this specialization, but is significantly simplified. The application on the sender side increments counter as soon as the chosen sound threshold is exceeded and writes the value in file. Timer resets the counter every X + delta second to zero. The second application with CAN Socket reads the counter and sends the readout over CAN bus every X second. The third application (receiver side) uses CAN Socket. It listens CAN bus and parses the incoming CAN message to the value, which should be written to the second file (receiver side). The fourth application reads the second file on the receiver side every X + delta2 sec. and controls the color of RGB LED HAT. If the received value is the same, then occurs the pulse (heartbeat). If the value exceeds the critical threshold, then alarm function initiates specific color and blinking. In other cases the color will change accordingly to the value.

 The resulted project output may be applied to estimate experimentally the above mentioned benefits for low-cost commercial security applications. 

<p align="center">
  <img src="BlockDiagramm.png" width="750">
</p>

The diagram above shows communication of the project components. Two RS485 CAN Hats, [Waveshare 14882](https://www.waveshare.com/wiki/RS485_CAN_HAT), are applied for CAN communication. [Sound sensor](https://www.waveshare.com/wiki/Sound_Sensor) Waveshare 9534 used as Sound detector with digital output.


## Project Goals

- Detect sound which exceed the adjustable threshold and monitor the count of the overheads using: **RGB LED matrix with controller** on **Raspberry Pi 4B**  board and **sound detection sensor** on **Raspberry Pi zero 2 WH** board.

- Enable **communication** using the **CAN protocol** using **CAN Socket** API for **RS485 CAN Hat** modeles based on MCP2515.

- Control of **Sound Sensor** and of **RGB LED Hat** module with **GPIO** on the Raspberry Pi Zero and 4B correspondingly.

- Implement apllication part with **ledhat controller** triggered by remote-side sound detection.

- Utilize **Yocto** to generate a lightweight Linux image with integrated kernel drivers and services.


## Target Build System
Yocto was chosen as common industrial standard and because of the reduced size of the resulted build image.

## Hardware Platform

All the boards were purchased from my own sources.

**Platform**: 
Raspberry Pi 4B
Raspberry Pi Zero 2 WH

**Support**: Raspberry Pi is supported via the Yocto layer, which includes:

- Device tree overlays
- SPI  interface for CAN
- MCP2515 CAN controller integration
- GPIO subsystem for **RGB Led Hat** and **Sound Sensor**
- User space library for Led-matrix controller of **RGB Led Hat**

**Waveshare modules support**:

- [Sound sensor](https://www.waveshare.com/wiki/Sound_Sensor): Waveshare 9534. Digital output handled via GPIO Pin 17 of Raspberry Pi zero 2

- Waveshare 14882 [RS485 CAN Hat](https://www.waveshare.com/wiki/RS485_CAN_HAT) supported CAN bus communication similarly to the implementaion of AESD [project](https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub/wiki/Project-Overview)

- WS2812B [RGB Led Hat](https://www.waveshare.com/wiki/RGB_LED_HAT) will be integrated via user space driver with use of the provided by Waveschare open source [library](https://github.com/jgarff/rpi_ws281x)

**Documentation**: [Yocto Raspberry Pi Support](https://github.com/agherzan/meta-raspberrypi)

**Wiki**: [Waveshare](https://www.waveshare.com/wiki/Main_Page) 

**Hardware Requirements**:
- 1 × Raspberry Pi 4
- 1 x Raspberry Pi Zero 2
- 1 × Sound detection Sensor Module: Waveshare 9534 (GPIO)
- 2 × RS485 CAN Hat: Waveshare 14882 - MCP2515 CAN Modules (SPI)
- 1 × RGB LED Hat: Waveshare WS2812B - Overlay für Raspberry Pi (GPIO)

---

## Open Source Projects Used

- [Yocto Project](https://www.yoctoproject.org) – Custom embedded Linux build system 
- [SocketCAN](https://www.kernel.org/doc/Documentation/networking/can.txt) – CAN protocol stack in Linux  
- [can-utils](https://github.com/linux-can/can-utils) – CAN test/debug tools 
- The library for the user space driver [WS2812B](https://github.com/jgarff/rpi_ws281x) for [RGB LED Hat](https://www.waveshare.com/wiki/RGB_LED_HAT) 
- [AESD final project](https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub/wiki/Project-Overview)

---

## Previously Discussed Content

- **Yocto Build System** (Assignment 6 – Yocto bring-up)   
- **Concepts** (Sleep and Timers, IPC with Socket API, File I/O, Threading, Debug techniques, user space drivers etc.)
- **Socket Server with circular Buffer** (Assignment 7 and later)
- **BusyBox init script**
---

## New Content

- Integration of **MCP2515 CAN Controller over SPI** of **RS485 CAN Hat** to CAN-Socket for two different Raspberry Pi boards
- **Sound Detection Sensor integration via GPIO**
- **User space driver** implementation in the custom Yocto Layer for **RGB LED Hat** using the provided by manufacurer library, using DMA, PWM via GPIO**
- **Custom Yocto Layers**: ledhat, sound sensor, can-init with can-server over CAN Socket for both boards, recipes, restructured build script for yocto

---

## Shared Material

This project uses yocto build setup covered in this AELD course.

- Running yocto on Raspberry Pi Yocto: https://docs.yoctoproject.org/
- Enabling CAN on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-CAN-on-Raspberry-Pi-Yocto
- Datasheet of MCP2515: https://files.waveshare.com/upload/8/83/MCP2515.pdf
- SPI on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-SPI-on-Raspberry-Pi-Yocto
- GPIO Kernel Driver on Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/GPIO-Kernel-Driver-on-Yocto

  **Waveshare:**

- User manual for RS485 CAN HAT from Waveshare WiKi:  https://files.waveshare.com/upload/2/29/RS485-CAN-HAT-user-manuakl-en.pdf
- Wiki page with reference to the used in the project library for RGB LED Hat: https://www.waveshare.com/wiki/RGB_LED_HAT
- Wiki page for Sound Sensor: https://www.waveshare.com/wiki/Sound_Sensor
---

## Source Code Organization

Yocto Repository for the receiver and indicator board, **Raspberry Pi 4B**, can be found [here](https://github.com/cu-ecen-aeld/final-project-vizdr)

Yocto Repository for the sender board, **Raspberry Pi Zero 2 WH**, will be hosted [here](https://github.com/vizdr/final-project-assignment-vladzdravkov)

The additional repositoriy for **application code** can be found [here](https://github.com/vizdr/final-project-assignment-app-vizdr)

---
## Project member

Vladimir Ilia Zdravkov  

vladzdravkov@gmail.com

LinkedIn: https://www.linkedin.com/in/vladimir-zdravkov-51620914/

---

# Schedule Page

[Project Schedule](https://github.com/users/vizdr/projects/1)
