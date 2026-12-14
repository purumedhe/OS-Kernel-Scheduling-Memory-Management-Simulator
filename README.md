#  OS Kernel Scheduling & Memory Management Simulator

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-10b981?style=flat-square)

An interactive, zero-dependency, single-file web simulator for **Virtual Memory Page Replacement** and **Secondary Storage Disk I/O Head Scheduling**. Built to transform static textbook traces into step-by-step visual simulations with live performance comparison charts, automated anomaly detection, and multi-language support.

---

##  Key Features

### 1. Virtual Memory & Page Replacement Simulator
* **Side-by-Side Execution:** Simulates **FIFO** (First-In, First-Out), **LRU** (Least Recently Used), and **Optimal (Belady's OPT)** simultaneously across configurable memory frames (`1` to `7` frames).
* **Interactive Reference Tape:** Click any token in the reference string ribbon to jump directly to that execution step.
* **Eviction Transparency:** Color-coded **Page Hit** / **Page Fault** badges with plain-language explanations of every victim page evicted.
* **Belady's Anomaly Detector (1–6 Frame Sweep):** Automatically evaluates frame counts `1` through `6` on your active workload, plots fault curves, and flags an alert whenever FIFO exhibits a non-monotonic fault increase (e.g., `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` jumping from **9 faults at 3 frames** to **10 faults at 4 frames**).

### 2. Disk I/O & Head Scheduling Simulator
* **Six Disk Scheduling Policies:** Benchmarks **FCFS**, **SSTF**, **SCAN (Elevator)**, **C-SCAN**, **LOOK**, and **C-LOOK** across configurable cylinder bounds (`0` to `Max-1`), initial head positions, and initial sweep directions.
* **Interactive HTML5 Canvas Track Plot:** Multi-algorithm trajectory diagram with toggleable overlays and hover tooltips showing step numbers, cylinder coordinates, and cumulative seek distance.
* **Step-by-Step Seek Trace & Comparison Charts:** Live transition table (`From → To`, $|\Delta|$ seek jump, cumulative seek) paired with a total and average seek distance bar chart.

### 3. Controls, Accessibility & Localization
* **Time-Travel Playback:** **Play**, **Pause**, **Previous Step**, **Next Step**, **Show All**, and **Reset** controls with an adjustable playback speed slider (`0.2s` to `1.8s`).
* **Multi-Language Support:** Instant UI translation across **English**, **Kannada (ಕನ್ನಡ)**, **Hindi (हिन्दी)**, and **Spanish (Español)**.
* **Dual Themes & Presets:** High-contrast **Dark Mode** and **Light Mode**, built-in textbook presets, and random workload generators.

---

##  Quick Start (Run Locally or on GitHub Pages)

Because the entire application is self-contained inside **`os_cs_simulator.html`**, there are **no servers, build steps, or packages** to install:
* **Purushottam Medhe** (`2023LCSE07AED643`)
