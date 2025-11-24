# Overview

This page provide's an overview of Vladimir Zdravkov's contribution to the AESD Final Project: 

### **Monitoring System with Alarm function based on Sound Detection and CAN communication**

# Video Outline
See https://www.youtube.com/watch?v=kjk83PRGsaA

The video demonstrates:
* Setup of sound detection on the sender board, **Raspberry Pi Zero 2 WH** with Sound sensor includes Mute On/Off on TV and launch of the **sound_detection** app - simply  run the app: /usr/bin/sound_detection. The video demonstrates console output with the value of counter for the running app. The same procedure has been applied for setup on the receiver board, where **ledhat** should be launched. Applications for CAN Socket server are launched from startup automatically using SystemV init scripts. 
* Transmition of the count of sound detection via CAN bus to the receiver board, **Raspberry Pi 4B** using CAN Socket servers on the both boards
* Show change of color for RGB LED Hat on the receiver side correspondingly to the number of sound detections on the sender board.
* Alarm function ( blinking with red color as soon as the number of sound detection overcomes the threshold), heartbeat (pulse), regular reset

## Challenges
My most difficult challenge when implementing this project were:
* Integration of user space driver for the RGB LED Hat to Yocto build for **Raspberry Pi Zero 2 WH**
* Setup and integration of CAN protocol, Implementation of C application with CAN socket server on both sender and receiver board in Yocto layers
* Setup and Integration of GPIO for the Sound sensor into Yocto layer 

## Lessons Learned
The most important topics I learned from this project were:
* The build with Yocto is quite time-consuming initially, but has benefits due to the possibility of iterative builds
* The functionality of sound detection works pretty well with the selected HW and is widely adjastable on both HW sánd SW side and has perspective to be used in comercial alsrm systems, based on sound detection.
* Low-cost and small size SoC board **Raspberry Pi Zero 2 WH** has enough performance to support at least basic digital signal processing and communication.

**The presented system can serve as first prototype for investigation of HW applicability for alsrm systems.**
**The implemented logic is quite simple and expected to be further developed in forthcoming projects.** 


