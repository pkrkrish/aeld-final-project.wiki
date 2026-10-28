# Project Schedule & Sprint Tracking

## 1. Project Management Infrastructure
* **Main Project Repository:** [aeld-final-project GitHub Repository](https://github.com/pkrkrish/aeld-final-project)
* **GitHub Projects Board:** [View Live Project-Schedule Board](https://github.com/users/pkrkrish/projects/5)
* **Team Members:** Self (Sole Developer)

---

## 2. Project Schedule (GitHub Projects Table View)

| Title | Assignees | Status | Sprint |
| :--- | :--- | :--- | :--- |
| **Create Project Skeleton #1** | Self | 🟣 Done[cite: 2] | Sprint 1[cite: 2] |
| **Execute Initial Build #2** | Self | 🟡 In Progress[cite: 2] | Sprint 1[cite: 2] |
| **Write Device Driver Kernel Module #3** | Self | 🟢 Todo[cite: 2] | Sprint 1[cite: 2] |
| **Acquire Hardware #4** | Self | 🟣 Done[cite: 2] | Sprint 1[cite: 2] |
| **Implement v4l2 Camera Stream Pipeline #5** | Self | 🟢 Todo[cite: 2] | Sprint 2[cite: 2] |
| **Setup POSIX Message Queue IPC #6** | Self | 🟢 Todo[cite: 2] | Sprint 2[cite: 2] |
| **Integrate OpenCV Frame Sharpening #7** | Self | 🟢 Todo[cite: 2] | Sprint 2[cite: 2] |
| **Configure SCHED_FIFO Real-Time Threading #8** | Self | 🟢 Todo | Sprint 3 |
| **Benchmark Timing & Determinism #9** | Self | 🟢 Todo | Sprint 3 |
| **Final System Integration & Polish #10** | Self | 🟢 Todo | Sprint 3 |

---

## 3. Detailed Issue Definitions of Done (DoD) & Blockers

### Sprint 1 Deliverables
* **Issue #1: Create Project Skeleton #1**
  * **Status:** Done[cite: 2] | **Assignee:** Self[cite: 2]
  * **Definition of Done (DoD):** Base repository directory structures (`/board`, `/configs`, `/apps`), `.gitignore`, and initial documentation wiki pages are successfully initialized and committed.
* **Issue #2: Execute Initial Build #2**
  * **Status:** In Progress[cite: 2] | **Assignee:** Self[cite: 2]
  * **Definition of Done (DoD):** Buildroot compilation finishes successfully on Ubuntu 22.04 LTS host, generating valid kernel images, device trees (`bcm2712`), and root filesystems.
* **Issue #3: Write Device Driver Kernel Module #3**
  * **Status:** Todo[cite: 2] | **Assignee:** Self[cite: 2]
  * **Dependencies / Blockers:** Blocked by Issue #2 and Issue #4[cite: 2].
  * **Definition of Done (DoD):** Out-of-tree character device driver compiles against target headers, loads/unloads cleanly via `insmod`/`rmmod` on the physical target, and handles user-space I/O.
* **Issue #4: Acquire Hardware #4**
  * **Status:** Done[cite: 2] | **Assignee:** Self[cite: 2]
  * **Definition of Done (DoD):** Raspberry Pi 5 board, power supply, and UART serial debug cables are fully procured, bench-tested, and communicating with the host workstation.

### Sprint 2 Deliverables
* **Issue #5: Implement v4l2 Camera Stream Pipeline #5**
  * **Status:** Todo[cite: 2] | **Assignee:** Self[cite: 2]
  * **Dependencies / Blockers:** Blocked by Sprint 1 completion.
  * **Definition of Done (DoD):** C++ application successfully opens the camera device via Video4Linux2 (v4l2), configures buffer streaming parameters, and captures raw frames.
* **Issue #6: Setup POSIX Message Queue IPC #6**
  * **Status:** Todo[cite: 2] | **Assignee:** Self[cite: 2]
  * **Dependencies / Blockers:** Blocked by Issue #5.
  * **Definition of Done (DoD):** Inter-thread communication using POSIX message queues correctly transfers captured frame buffers from the capture thread to worker threads without data corruption.
* **Issue #7: Integrate OpenCV Frame Sharpening #7**
  * **Status:** Todo[cite: 2] | **Assignee:** Self[cite: 2]
  * **Dependencies / Blockers:** Blocked by Issue #6.
  * **Definition of Done (DoD):** OpenCV core package is successfully cross-compiled via Buildroot and applies a grid-sharpening image filter pipeline to incoming frame buffers.

### Sprint 3 Deliverables
* **Issue #8: Configure SCHED_FIFO Real-Time Threading #8**
  * **Status:** Todo | **Assignee:** Self
  * **Dependencies / Blockers:** Blocked by Sprint 2 completion.
  * **Definition of Done (DoD):** Worker threads are explicitly configured with `SCHED_FIFO` real-time priorities and thread core affinity mappings.
* **Issue #9: Benchmark Timing & Determinism #9**
  * **Status:** Todo | **Assignee:** Self
  * **Dependencies / Blockers:** Blocked by Issue #8.
  * **Definition of Done (DoD):** System execution timing metrics are logged using POSIX high-resolution clocks (`CLOCK_MONOTONIC`) to verify bounded jitter and deterministic execution.
* **Issue #10: Final System Integration & Polish #10**
  * **Status:** Todo | **Assignee:** Self
  * **Dependencies / Blockers:** Blocked by Issue #9.
  * **Definition of Done (DoD):** Final bootable Buildroot image boots automatically on target hardware, starts application services via init scripts, handles `SIGINT` cleanly, and documentation is fully finalized.

---
👉 **[Back to Project Overview Wiki Page](./Project-Overview)**