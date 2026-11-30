# Multi-Process Network Simulator & Shortest-Path Visualizer

A concurrent Linux communication network simulator and real-time graph visualizer written in **C** using **Raylib**. Built incrementally across seven architectural milestones, the project evolves from a standalone Dijkstra shortest-path solver into a multi-process system featuring **IPC pipes**, **semaphore-based synchronization**, and a centralized **FCFS / SJF process scheduler**.

## Key Features
- **Shortest-Path Routing:** Implements Dijkstra's algorithm on weighted, directed graphs loaded from formatted `.txt` files.
- **Real-Time Raylib Visualization:** Renders network devices in a circular topology, animating travelers along optimal paths with movement speed inversely proportional to edge weights and visual cues for blocked/waiting processes.
- **Multi-Process Architecture (`fork()` & IPC Pipes):** Spawns autonomous child processes that independently compute paths and stream state updates to the parent process over unidirectional pipes.
- **Synchronization & Scheduling:** Enforces single-occupant vertex mutual exclusion via semaphores and coordinates access through a centralized parent scheduler supporting **First-Come, First-Served (FCFS)** and **Shortest Job First (SJF)** policies.

## Design Highlights
- **Why Pipes over Shared Memory (Milestone 5):** Chosen for built-in synchronization without extra locking overhead, cleanly matching the one-way child-to-parent telemetry flow.
- **Why FCFS vs. SJF (Milestone 7):** Provides a direct architectural comparison between a chronological baseline and a shortest-remaining-path optimization, using pipes for access requests and per-process wake-up semaphores for admission control.

## Prerequisites & Setup
- Linux environment with `gcc`, `make`, and POSIX IPC support
- **Raylib** (included setup script: `./raylib_install.sh`)

## Build & Run
Build and run the final scheduled simulation (Milestone 7):

```bash
make milestone7

# Run with First-Come, First-Served scheduling
./sim -schd fcfs graph.txt

# Run with Shortest Job First scheduling
./sim -schd sjf graph.txt
```

## Milestone Progression
Each stage is preserved in the repository's branch history and can be built individually via the `Makefile`:

| Milestone | Build Command | Run Command | Capabilities |
| :--- | :--- | :--- | :--- |
| **1. Core Routing** | `make milestone1` | `./dijkstra <file>` | Core Dijkstra shortest-path calculation on weighted, directed graphs. |
| **2. Static GUI** | `make milestone2` | `./sim <file>` | Static circular network topology display in Raylib. |
| **3. Path Animation** | `make milestone3` | `./sim <file>` | Single-traveler movement along shortest path; speed scales with edge weight. |
| **4. Multi-Process** | `make milestone4` | `./sim <file>` | Spawns multiple traveler child processes via `fork()`; parent manages routing & GUI. |
| **5. Autonomous IPC** | `make milestone5` | `./sim <file>` | Children compute paths independently and report to parent via IPC pipes. |
| **6. Synchronization** | `make milestone6` | `./sim <file>` | Semaphore-based vertex mutual exclusion (one traveler per node, visual waiting state). |
| **7. Scheduling** | `make milestone7` | `./sim -schd <fcfs\|sjf> <file>` | Centralized parent scheduler (FCFS / SJF) with pipe requests and wake-up semaphores. |

## Authors & Contributions
- **Shalev Yaacov** — Milestone 1 (co-author), Milestone 5 (autonomous IPC architecture), Milestone 7 (co-author)
- **Rotem Magen** — Milestone 1 (co-author), Milestone 6 (semaphore synchronization), Milestone 7 (co-author)
- **Itamar Dayan** — Milestones 2–4 (Raylib GUI & multi-process foundation), Milestone 7 (co-author)
