# Final Project Video & Technical Overview
📹 Video Demonstration Link
Google Drive Video: [Watch Final Project Video Demo](https://drive.google.com/file/d/1pQyhY-OIJ8gePJAfhCuWHSmWWkw4oMbX/view) 

* 👉 **[View Project Schedule & Sprint Plan](./Schedule)**

* 👉 **[Project Overview Wiki Page](./Project-Overview)**

* **Main Project Repository:** [aeld-final-project GitHub Repository](https://github.com/pkrkrish/aeld-final-project)

## 1. Project Architecture & Scope
This project implements a high-performance, real-time multi-threaded video frame processing pipeline targeted for the Raspberry Pi 5 (8GB) running a custom embedded Linux distribution built via Buildroot. The architecture combines kernel-level video streaming interfaces, inter-thread synchronization queues, accelerated image processing, and deterministic real-time scheduling.

## 2. Video Demonstration Topic Outline
### Introduction & System Overview (0:00 - 0:45)

Overview of the Raspberry Pi 5 target hardware and custom Buildroot rootfs target image.

System goals: Deterministic frame capture, bounded latency, and real-time OpenCV image filtering.

### V4L2 Zero-Copy Memory-Mapped Capture (0:45 - 1:45)

Implementation of Video4Linux2 (V4L2) streaming interface utilizing memory-mapped (mmap) buffers to eliminate redundant user-space memory copies.

Configuring buffer queues, format enumeration, and stream initiation (VIDIOC_STREAMON).

### Inter-Thread Communication via POSIX Message Queues (1:45 - 2:30)

Utilizing POSIX message queues (/frame_queue) to decouple the high-speed V4L2 capture thread from the asynchronous image processing consumer threads.

Managing bounded queue capacities and non-blocking metadata passing.

### OpenCV Spatial Filter Sharpening Convolution (2:30 - 3:30)

Implementation of custom spatial filter matrices in main.cpp using OpenCV4.

Performance benchmarking comparing single-threaded execution against multi-threaded core saturation across high-resolution frames.

### Real-Time SCHED_FIFO Scheduling & Core Pinning (3:30 - 4:15)

Configuring POSIX real-time scheduling policies (SCHED_FIFO) with strict priority assignments.

Applying CPU affinity masks to pin processing threads to designated processor cores on the Raspberry Pi 5 SoC.

Automated boot initialization via the custom BusyBox rootfs overlay script (board/rootfs_overlay/etc/init.d/S99app).

### Demo Walkthrough & Summary (4:15 - 5:00)

Live demonstration of system startup, kernel log verification, and real-time frame processing telemetry.

## 3. Key Challenges Faced & Lessons Learned
### Challenge 1: V4L2 Buffer Starvation & Synchronization

Hurdle: Managing frame acquisition latency when consumer processing threads experienced momentary CPU contention under heavy convolution loads.

Lesson Learned: Proper tuning of queue depths and implementing robust error handling for VIDIOC_QBUF and VIDIOC_DQBUF prevent driver-level stalls and dropped frames.

### Challenge 2: Real-Time Scheduling Determinism (SCHED_FIFO)

Hurdle: Avoiding priority inversion and ensuring that high-frequency video capture loops were not preempted by standard user-space background tasks.

Lesson Learned: Combining SCHED_FIFO priority configuration with explicit CPU core affinity allocation effectively isolated the real-time pipeline from general system jitter.

### Challenge 3: Buildroot Rootfs Overlay Integration

Hurdle: Ensuring that custom startup scripts (S99app) and compiled binaries were correctly packaged into the root filesystem image without requiring manual post-boot configuration.

Lesson Learned: Leveraging Buildroot's BR2_ROOTFS_OVERLAY mechanism streamlined target deployment and automated the initialization of runtime drivers and application binaries.