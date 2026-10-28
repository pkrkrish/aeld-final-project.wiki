# Project Schedule & Sprint Tracking

## 1. Project Management Infrastructure
* **Main Project Repository:** [aeld-final-project GitHub Repository](https://github.com/pkrkrish/aeld-final-project)
* **GitHub Projects Board:** [View Live Kanban & Schedule Board](https://github.com/users/pkrkrish/projects/1)
* **Team Members:** Pravin Radhakrishnan (Sole Developer)

---

## 2. Top-Level Schedule & Milestone Overview

| Sprint / Milestone | Focus Area | Planned Dates | Status | Key Deliverable Link |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | Buildroot Toolchain, Kernel Defconfig & POSIX Thread Framework | Weeks 1–3 | In Progress | [Sprint 1 Issues](#3-sprint-1-deliverables--issues) |
| **Sprint 2** | v4l2 Camera Capture & IPC Message Queue Pipeline | Weeks 4–6 | Not Started | Upcoming |
| **Sprint 3** | NEON Optimization, Real-Time Tuning & Final Integration | Weeks 7–9 | Not Started | Upcoming |

---

## 3. Sprint 1 Deliverables & Issues

### Issue #1: Raspberry Pi 5 Buildroot Toolchain & Kernel Setup
* **Assignee:** Pravin Radhakrishnan
* **Status:** In Progress (Active build configuration underway; toolchain target `aarch64` configured, initial defconfig test compiles successfully on Ubuntu 22.04 LTS host).
* **Dependencies / Blockers:** None (Initial foundational task).
* **Description:** Initialize and configure the Buildroot environment for the Raspberry Pi 5 target architecture (`bcm2712`), establish a custom kernel defconfig, and verify successful cross-compilation of the minimal root filesystem.
* **Definition of Done (DoD):**
  1. Buildroot successfully builds an image containing a working cross-compilation toolchain (`aarch64-buildroot-linux-gnu-`).
  2. The custom Linux kernel boots successfully on the Raspberry Pi 5 target hardware via SD card.
  3. Basic serial console access and BusyBox shell prompt are fully operational and verified via hardware UART.
  4. Build logs, patch files, and configuration files (`defconfig`) are committed and pushed to the main repository.

### Issue #2: POSIX Thread Framework & SCHED_FIFO Real-Time Setup
* **Assignee:** Self
* **Status:** To Do (Queued for execution immediately following target boot validation in Issue #1).
* **Dependencies / Blockers:** **Blocked by / Dependent on Issue #1** (Requires a functioning cross-compilation toolchain and target execution environment to compile and run the POSIX binaries).
* **Description:** Develop the multi-threaded C++ application skeleton utilizing POSIX threads (`pthreads`), high-resolution clocks (`CLOCK_MONOTONIC`), and `SCHED_FIFO` real-time scheduling policies.
* **Definition of Done (DoD):**
  1. Application successfully spawns worker threads configured with assigned `SCHED_FIFO` real-time priorities.
  2. Code compiles cleanly with zero warnings using the Buildroot generated toolchain.
  3. Execution logs on the target hardware verify correct thread creation, priority assignments, and clean signal handling (`SIGINT`) without memory leaks or priority inversion anomalies.
  4. Source code is organized cleanly under `/apps/frame_processor` with a complete Makefile integrated into the project build structure.

---
👉 **[Back to Project Overview Wiki Page](./Project-Overview)**