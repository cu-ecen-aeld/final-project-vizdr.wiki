TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview
The robustness of CAN bus to distortions brings advantage for monitoring/alarm systems with remote sensors. The compactness of Raspberry Pi Zero boards and possibility to make relatively complex pre-handling of signal from sensors adds one more advantage. The presented project explores usage of basic Monitoring System with Alarm function via control of the color for LED matrix. The project output may be applied to estimate experimentally the mentioned benefits for low-cost commercial security applications. 

<p align="center">
  <img src="BlockDiagramm.png" width="700">
</p>

The diagram above shows how the modules communicate.


# Target Build System
Yocto.

# Hardware Platform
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
- 2 × Sound detection Sensor (GPIO)
- 2 × MCP2515 CAN Modules (SPI)
- 1 × RGB LED Hat - Overlay für Raspberry Pi (GPIO)

---

## Open Source Projects Used

- [Yocto Project](https://www.yoctoproject.org) – Custom embedded Linux build system 
- [SocketCAN](https://www.kernel.org/doc/Documentation/networking/can.txt) – CAN protocol stack in Linux  
- [can-utils](https://github.com/linux-can/can-utils) – CAN test/debug tools  

---

## Previously Discussed Content

- **Yocto Build System** (Assignment 6 – Yocto bring-up)   
- **Concepts** (Sleep and Timers, Kernel Debug techniques)
---

## New Content

- **MCP2515 CAN Controller Integration** over SPI with SocketCAN
- **Sound Detection Sensor integration via GPIO**
- **RGB LED Hat integration via GPIB**
- **Custom Yocto Layer**: `meta-aesd-project` for layering, recipes, systemd units, and config fragments

---

## Shared Material

This project uses yocto build setup covered in this AESD course.

- Running yocto on Raspberry Pi Yocto: https://docs.yoctoproject.org/
- Enabling CAN on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-CAN-on-Raspberry-Pi-Yocto
- Datasheet of MCP2515: https://handsontec.com/dataspecs/module/Networking/MCP2515%20CAN%20Module.pdf
- SPI on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-SPI-on-Raspberry-Pi-Yocto
- GPIO Kernel Driver on Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/GPIO-Kernel-Driver-on-Yocto

---

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.
