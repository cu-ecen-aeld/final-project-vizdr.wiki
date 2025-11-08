# Overview
The robustness of CAN bus to distortions brings advantage for monitoring/alarm systems with remote sensors. The compactness of Raspberry Pi Zero boards and possibility to make relatively complex pre-handling of signal from sensors adds one more advantage. The presented project explores usage of basic Monitoring System with Alarm function via control of the color for LED matrix. The project output may be applied to estimate experimentally the mentioned benefits for low-cost commercial security applications. 

<p align="center">
  <img src="BlockDiagramm.png" width="750">
</p>

The diagram above shows communication of the project components.


## Target Build System
Yocto was chosen as common industrial standard and because of the reduced size of the resulted build image.

## Hardware Platform
**Platform**: 
Raspberry Pi 4B
Raspberry Pi Zero 2 WH

**Support**: Raspberry Pi is supported via the Yocto layer, which includes:

- Device tree overlays
- SPI  interface
- MCP2515 CAN controller integration
- GPIO subsystem

**Documentation**: [Yocto Raspberry Pi Support](https://github.com/agherzan/meta-raspberrypi)

**Hardware Requirements**:
- 1 × Raspberry Pi 4
- 1 x Raspberry Pi Zero 2
- 1 × Sound detection Sensor Module: Waveshare 9534 (GPIO)
- 2 × RS485 CAN Hat: Waveshare 14882 - MCP2515 CAN Modules (SPI)
- 1 × RGB LED Hat - Overlay für Raspberry Pi (GPIO)

---

## Open Source Projects Used

- [Yocto Project](https://www.yoctoproject.org) – Custom embedded Linux build system 
- [SocketCAN](https://www.kernel.org/doc/Documentation/networking/can.txt) – CAN protocol stack in Linux  
- [can-utils](https://github.com/linux-can/can-utils) – CAN test/debug tools 
- The library for the user space driver [WS2812B](https://github.com/jgarff/rpi_ws281x) for [RGB LED Hat](https://www.waveshare.com/wiki/RGB_LED_HAT) 

---

## Previously Discussed Content

- **Yocto Build System** (Assignment 6 – Yocto bring-up)   
- **Concepts** (Sleep and Timers, Kernel Debug techniques)
- **Socket Server with circular Buffer** (Assignment 7 and later)
---

## New Content

- **MCP2515 CAN Controller with  Integration** over SPI with SocketCAN for two different boards
- **Sound Detection Sensor integration via GPIO**
- user space driver in the custom Yocto Layer for **RGB LED Hat integration via GPIO**
- **Custom Yocto Layer**: `meta-aesd-project` for layering, recipes, systemd units, and config fragments

---

## Shared Material

This project uses yocto build setup covered in this AESD course.

- Running yocto on Raspberry Pi Yocto: https://docs.yoctoproject.org/
- Enabling CAN on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-CAN-on-Raspberry-Pi-Yocto
- Datasheet of MCP2515: https://handsontec.com/dataspecs/module/Networking/MCP2515%20CAN%20Module.pdf
- SPI on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-SPI-on-Raspberry-Pi-Yocto
- GPIO Kernel Driver on Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/GPIO-Kernel-Driver-on-Yocto
- Inspired by AESD Project https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub/wiki/Project-Overview

---

## Source Code Organization

Yocto Repository for the receiver and indicator board, **Raspberry Pi 4B**, [hosted at](https://github.com/cu-ecen-aeld/final-project-vizdr)

octo Repository for the sender board, **Raspberry Pi Zero 2 WH**, will be hosted [here](https://github.com/vizdr/final-project-assignment-vladzdravkov)

The additional repositoriy for **application code** can be found [here](https://github.com/vizdr/final-project-assignment-app-vizdr)

---
## Project member

Vladimir Ilia Zdravkov  

vladzdravkov@gmail.com

LinkedIn: https://www.linkedin.com/in/vladimir-zdravkov-51620914/

---

# Schedule Page

[Project Schedule](https://github.com/users/vizdr/projects/1)
