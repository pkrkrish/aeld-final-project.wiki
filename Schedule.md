# Project Schedule & Sprint Tracking

## 1. Project Management Infrastructure
* **Main Project Repository:** [aeld-final-project GitHub Repository](https://github.com/pkrkrish/aeld-final-project)
* **GitHub Projects Board:** [View Live Project-Schedule Board](https://github.com/users/pkrkrish/projects/1)
* **Team Members:** Pravin Radhakrishnan (Sole Developer)

---

## 2. Project Schedule (GitHub Projects View)

| Title | Assignees | Status | Sprint |
| :--- | :--- | :--- | :--- |
| **Create Project Skeleton #1** | Pravin Radhakrishnan | 🟡 In Progress | Sprint 1 |
| **Execute Initial Build #2** | Pravin Radhakrishnan | 🟢 Todo | Sprint 1 |
| **Write Device Driver Kernel Module #3** | Pravin Radhakrishnan | 🟢 Todo | Sprint 1 |
| **Acquire Hardware #4** | Pravin Radhakrishnan | 🟡 In Progress | Sprint 1 |

---

## 3. Sprint 1 Issue Definitions of Done (DoD) & Blockers

### Issue #1: Create Project Skeleton #1
* **Assignee:** Pravin Radhakrishnan
* **Status:** In Progress
* **Dependencies / Blockers:** None.
* **Definition of Done (DoD):** Repository directory structures for overlays, toolchain configurations, and app workspaces are fully initialized and committed.

### Issue #2: Execute Initial Build #2
* **Assignee:** Pravin Radhakrishnan
* **Status:** Todo
* **Dependencies / Blockers:** Dependent on Issue #1.
* **Definition of Done (DoD):** Buildroot compilation finishes successfully on Ubuntu 22.04 LTS host, generating valid kernel images, device trees, and root filesystems.

### Issue #3: Write Device Driver Kernel Module #3
* **Assignee:** Pravin Radhakrishnan
* **Status:** Todo
* **Dependencies / Blockers:** Dependent on Issue #2 and Issue #4.
* **Definition of Done (DoD):** Out-of-tree character device driver compiles against target headers, loads/unloads cleanly via `insmod`/`rmmod` on the physical target, and handles user-space I/O.

### Issue #4: Acquire Hardware #4
* **Assignee:** Pravin Radhakrishnan
* **Status:** In Progress
* **Dependencies / Blockers:** None.
* **Definition of Done (DoD):** Raspberry Pi 5 board, power supply, and UART serial cables are fully procured, bench-tested, and communicating with the host workstation.

---
👉 **[Back to Project Overview Wiki Page](./Project-Overview)**