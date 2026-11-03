Welcome to the aeld-final-project wiki!
# Project Overview

* 👉 **[View Project Schedule & Sprint Plan](./Schedule)**

* 📹 **[Final Project Video Demo](https://github.com/pkrkrish/aeld-final-project/wiki/Final-Project-Video)**

* **Main Project Repository:** [aeld-final-project GitHub Repository](https://github.com/pkrkrish/aeld-final-project)

## 1. Project Goals and Motivation
- **Objective:** Design, cross-compile, and deploy an embedded Linux platform using Buildroot for the Raspberry Pi 5. The system hosts a deterministic multi-threaded application (real-time video frame capture and image processing pipeline) using POSIX threads, IPC message queues, and rate-monotonic real-time scheduling policies.
- **Motivation:** Demonstrate complete control over the embedded stack—from customized bootloaders and minimal root filesystems to low-level real-time C/C++ user-space application pipelines on modern ARM64 target hardware.

### System Architecture Diagram
```text
+-----------------------------------------------------------------------------------+
|                            Host Development System                                |
|                   (Ubuntu 22.04 LTS / WSL2 / Custom Toolchain)                    |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          | Cross-compilation & Image Generation
                                          v
+-----------------------------------------------------------------------------------+
|                             Target Hardware Platform                              |
|                          Raspberry Pi 5 (ARM64 / Broadcom)                        |
|                                                                                   |
|  +-----------------------------+               +-------------------------------+  |
|  | Custom Linux Kernel 6.x     | <-----------> | Buildroot Root Filesystem     |  |
|  | & Device Tree (bcm2712)     |               | (BusyBox, Glibc, C/C++ Libs)  |  |
|  +--------------+--------------+               +---------------+---------------+  |
|                 |                                              |                  |
|                 v                                              v                  |
|  +-----------------------------------------------------------------------------+  |
|  |                   Multi-Threaded Video Processing Application               |  |
|  |  * Camera Capture Thread (v4l2 / OpenCV) -> POSIX Message Queue              |  |
|  |  * Frame Processing Thread (Grid Sharpening / Filter Engine)                |  |
|  |  * Telemetry Logger Thread (POSIX Clocks & SCHED_FIFO Priority)               |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```
## 2. Target Build System
Selected Build System: [Buildroot](https://buildroot.org/)

Rationale: Provides a lightweight, fast, and fully deterministic mechanism for building cross-compilation toolchains, custom Linux kernel images, and minimal compressed root filesystems tailored specifically to resource-constrained hardware without unnecessary overhead.


## 3. Hardware Platform Selected
Hardware Platform: [Raspberry Pi 5 (8GB)](https://www.raspberrypi.com/products/raspberry-pi-5/)

Support Details: Supported via standard Buildroot ARM64 defconfigs and upstream Raspberry Pi kernel/firmware repositories.

[Buildroot Raspberry Pi 5 Defconfig Reference](https://github.com/buildroot/buildroot/tree/master/board/raspberrypi)

[Raspberry Pi Linux Kernel Documentation](https://www.raspberrypi.com/documentation/computers/linux_kernel.html)


## 4. Open Source Projects Intended to be Used
[Buildroot Base System](https://buildroot.org/): Main cross-compilation framework used to generate rootfs and toolchains.

[Video4Linux2 (v4l2-utils)](https://www.google.com/search?q=https://git.linuxtv.org/v4l2-utils.git): Used for camera video stream capture and hardware device abstraction.

[OpenCV Core](https://github.com/opencv/opencv): Integrated as a lightweight package within Buildroot to perform optimized matrix operations and image sharpening filters.

## 5. Previous Assignment Content Intended to be Used
Reutilization of multi-threaded POSIX synchronization primitives (pthreads, mutexes, semaphores), message queue IPC pipelines, and custom system startup scripts (S99 init scripts) developed during earlier coursework assignments.


## 6. Previously Discussed Course Content Covered
Real-Time Thread Scheduling: Configuring SCHED_FIFO priorities and thread core affinity mapping to ensure bounded execution time.

Kernel & Storage Configuration: Bootloader configuration (config.txt, cmdline.txt), custom driver module loading, and root filesystem partitioning.

Deterministic Execution Analysis: Benchmarking timing metrics using POSIX high-resolution clocks (CLOCK_MONOTONIC).

## 7. New Content / Advanced Scope Not Covered in Course
Integration of ARM64 NEON vector instruction acceleration for frame sharpening algorithms.

Custom BitBake / Buildroot package recipe creation to build and bundle proprietary application binaries into the final image automatically.

## 8. Source Code & Repository Organization
Main Project & Buildroot Configuration Repository:

Contains the main Buildroot configuration (defconfig), board support packages, overlay directories, and build automation scripts.

[View Project Repository](https://github.com/pkrkrish/aeld-final-project)

## 9. Team Project Members and Roles
Myself

Responsibilities: Architecture design, Buildroot configuration, kernel custom defconfigs, POSIX multi-threaded C++ application implementation, real-time tuning, and system validation.

---
## 10. Schedule & Tracking
* 👉 **[View Project Schedule & Sprint Plan](./Schedule)**

