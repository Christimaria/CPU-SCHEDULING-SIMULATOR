# ◈ Schedula — CPU Scheduling Simulator
> A study in elegance and efficiency.

**Schedula** is a high-fidelity web simulator that visualizes CPU scheduling algorithms through a refined, glassmorphic interface. It transforms abstract Operating System concepts into an intuitive, visual experience.

---

## ✦ Key Features
*   **Dual-Algorithm Engine**: Seamlessly switch between **FCFS** (First-Come, First-Served) and **Non-Preemptive SJF** (Shortest Job First).
*   **Dynamic Gantt Visualization**: Real-time generation of execution timelines with automatic "Idle Time" detection.
*   **Automated Analysis**: Generates narrative commentary explaining the *Convoy Effect*, *Starvation*, and algorithmic optimality based on your specific data.
*   **Responsive UI**: A bespoke design featuring CSS backdrop filters, radial gradients, and fluid animations.
*   **Sample Library**: Curated scenarios to demonstrate specific CPU behaviors like arrival gaps and execution bottlenecks.

---

## ◈ Algorithms Overview

### 1. First Come, First Served (FCFS)
The most fundamental scheduling logic. Processes are dispatched strictly according to their arrival time.
*   **Characteristics**: Non-preemptive, simple, but prone to the "Convoy Effect" where long jobs stall shorter ones.

### 2. Shortest Job First (SJF)
A greedy algorithm that selects the process with the smallest burst time currently in the ready queue.
*   **Characteristics**: Optimal for minimizing average waiting time, though it risks "Starvation" for longer processes.

---

## ◈ Technical Stack
*   **Frontend**: HTML5, CSS3 (Modern Flexbox/Grid, Keyframe Animations)
*   **Logic**: Vanilla JavaScript (ES6+)
*   **Typography**: *Cormorant Garamond* for elegance and *DM Sans* for technical clarity.

---

## ◈ Getting Started
1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/Christimaria/schedula.git](https://github.com/Christimaria/schedula.git)
    ```
2.  **Launch**: Simply open `index.html` in any modern browser.
3.  **Simulate**:
    *   Enter Process ID, Arrival Time, and Burst Time.
    *   Click **+ Add**.
    *   Hit **Simulate ◈** to view the results and analysis.

---

## ◈ Visualizing Results
After running a simulation, Schedula provides:
*   **Gantt Chart**: A scaled timeline of CPU occupancy.
*   **Performance Metrics**: Instant calculation of Average Waiting Time and Average Turnaround Time.
*   **Detailed Table**: A row-by-row breakdown of Completion Time (CT), Turnaround Time (TAT), and Waiting Time (WT).

---

## ◈ License
This project is open-source and available under the **MIT License**.

---
*“Simplicity is the ultimate sophistication.” — Schedula*
