# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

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
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

## Team project members:

- Brad Powell: Lead Maintainer

# Schedule Page
TBD: Include link to shared schedule wiki page below.