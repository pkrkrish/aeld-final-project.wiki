# Project Schedule & Sprint Tracking

## 1. Project Management Infrastructure
* **Main Project Repository:** [aeld-final-project GitHub Repository](https://github.com/pkrkrish/aeld-final-project)
* **GitHub Projects Board:** [View Live Kanban & Schedule Board](https://github.com/users/pkrkrish/projects/1) *(Replace with your actual GitHub Projects board link)*
* **Team Members:** Pravin Radhakrishnan (Sole Developer)

---

## 2. Top-Level Schedule & Milestone Overview

| Sprint / Milestone | Focus Area | Planned Dates | Status | Key Deliverable Link |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | Buildroot Toolchain, Kernel Defconfig & POSIX Thread Framework | Weeks 1–3 | In Progress | [Sprint 1 Issues](#sprint-1-deliverables--issues) |
| **Sprint 2** | v4l2 Camera Capture & IPC Message Queue Pipeline | Weeks 4–6 | Not Started | Upcoming |
| **Sprint 3** | NEON Optimization, Real-Time Tuning & Final Integration | Weeks 7–9 | Not Started | Upcoming |

---

## 3. Sprint 1 Deliverables & Issues

### Issue #1: Raspberry Pi 5 Buildroot Toolchain & Kernel Setup
* **Assignee:** Pravin Radhakrishnan
* **Status:** In Progress 
* **Dependencies / Blockers:** None.
* **Description:** Initialize and configure the Buildroot environment for the Raspberry Pi 5 target architecture (`bcm2712`), establish a custom kernel defconfig, and verify successful cross-compilation of the root filesystem.
* **Definition of Done (DoD):**
  1. Buildroot successfully builds an image containing a working cross-compilation toolchain (`aarch64-buildroot-linux-gnu-`).
  2. The custom Linux kernel boots on the Raspberry Pi 5 target hardware via SD card.
  3. Basic serial console access and BusyBox shell prompt are fully operational.
  4. Build logs and configuration files (`defconfig`) are committed and pushed to the main repository.

### Issue #2: POSIX Thread Framework & SCHED_FIFO Real-Time Setup
* **Assignee:** Pravin Radhakrishnan
* **Status:** To Do
* **Dependencies / Blockers:** Dependent on successful cross-compilation toolchain from Issue #1.
* **Description:** Develop the multi-threaded C++ application skeleton utilizing POSIX threads (`pthreads`), high-resolution clocks (`CLOCK_MONOTONIC`), and `SCHED_FIFO` real-time scheduling policies.
* **Definition of Done (DoD):**
  1. Application successfully spawns worker threads with assigned real-time priorities.
  2. Code compiles cleanly with no warnings using the Buildroot toolchain.
  3. Execution logs verify correct thread creation, priority inheritance/settings, and clean signal handling (`SIGINT`) without memory leaks.
  4. Source code is organized under `/apps/frame_processor` with a working Makefile.

---
👉 **[Back to Project Overview Wiki Page](./Project-Overview)**