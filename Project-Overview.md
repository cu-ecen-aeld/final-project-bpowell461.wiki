# Overview
This project aims to develop a motion-activated video streaming system using the Beaglebone Black. The primary goal is to create a reliable and efficient system that can detect motion using a PIR sensor, capture video using a USB webcam, and stream the video over UDP to a host PC. The motivation behind this project is to explore the capabilities of the Beaglebone Black in handling real-time video processing and streaming, as well as to gain hands-on experience with embedded Linux systems.

The block diagram below illustrates the hardware components and their interactions:

```mermaid
graph TD
    PIR_Sensor -->|Detects Motion| Beaglebone_Black
    USB_Webcam -->|Captures Video| Beaglebone_Black
    Beaglebone_Black -->|Streams Video over UDP| Host_PC

    subgraph Components
        PIR_Sensor[PIR Sensor]
        USB_Webcam[USB Webcam]
        Beaglebone_Black[Beaglebone Black Board]
        Host_PC[Host PC]
    end
```

# Target Build System
Buildroot. Default configuration for Beaglebone Black is located [here](https://github.com/buildroot/buildroot/blob/master/configs/beaglebone_defconfig)

# Hardware Platform
We plan to use the Beaglebone Black as our hardware platform. The Beaglebone Black is a low-cost, community-supported development platform for developers and hobbyists. It features an AM335x 1GHz ARM® Cortex-A8 processor, 512MB DDR3 RAM, and 4GB 8-bit eMMC on-board flash storage.

To support this hardware with our build platform, we will use Buildroot. The default configuration for the Beaglebone Black is available [here](https://github.com/buildroot/buildroot/blob/master/configs/beaglebone_defconfig). This configuration provides a solid starting point for building a custom Linux system tailored to our project requirements.

For more information on the Beaglebone Black, please refer to the [official documentation](https://beagleboard.org/black).

# Open Source Projects Used
[Video 4 Linux 2 (V4L2)](https://git.linuxtv.org/v4l-utils.git)

# Previously Discussed Content
    - Pthreads
    - Sockets
    - Signals

# New Content
    - Soft Realtime Multi-Tasking
    - Image and Video Processing

# Shared Material
N/A

# Source Code Organization

Source code is hosted [here](https://github.com/bpowell461/Beaglebone-Black-Motion-Detector/).

The source code for this project is organized into several directories, each containing specific components of the system:

- **nvm**: Contains the code for non-volatile memory management, including `nvm.c` which handles initialization and task management for saving and streaming frames.
- **transcoder**: Contains the code for video transcoding, including `transcoder.c` which handles initialization and task management for processing frames.
- **camera**: Contains the code for video capturing, including `camera.c` which handles initialization and task management for capturing frames.
- **detection**: Contains the code for motion detecting, including `detection.c` which handles initialization and task management for detecting motion.
- **osal**: Contains the OS abstraction layer code.
- **utils**: Contains utility functions used across the project.
- **camera_cfg**: Contains configuration files for the camera.
- **image**: Contains image processing functions.

# Team Project Members

- Brad Powell: Lead Maintainer

# Schedule Page

[Schedule Page](https://github.com/cu-ecen-aeld/final-project-bpowell461/wiki/Final-Project-Assignment-Schedule-Page-Tempate)