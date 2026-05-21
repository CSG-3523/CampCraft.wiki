---
layout: assignment-spec
course_id: CSG-3523
assignment_num: A2
brief_type: Tier 2 Technical System Spec (SRS / PRD)
project_correlate: Camp Craft
---

# 📊 Technical System Spec: Survival Status & State Machine

## 🛠️ Functional Specifications
You are tasked with engineering the back-end data logic and core UI feedback loops for the **Camp Craft Survival Status Monitor**. The system must independently track four floating-point metrics, manage their decay over runtime, and trigger discrete UI/Gameplay states when thresholds are breached.

### 1. Core Data Entities & Decay Logic
The system must maintain the following parameters:
*   **Hunger:** Scaled `0.0` to `100.0`. Base decay rate of `-0.5` units per real-time minute.
*   **Thirst:** Scaled `0.0` to `100.0`. Base decay rate of `-1.0` units per real-time minute.
*   **Warmth:** Scaled `0.0` to `100.0`. Base decay matches current environment exposure metrics.
*   **Stamina:** Scaled `0.0` to `100.0`. Depletes explicitly during sprinting or tool usage.

### 2. State Machine Requirements
The manager must evaluate the data metrics every frame and transition the player through a discrete state machine:
*   `Active / Healthy`: All meters are above `20.0`. Player functions normally.
*   `Debuffed`: Hunger or Thirst drops below `20.0`. Sprinting is disabled; Stamina regeneration rate is halved.
*   `Starving / Freezing`: Hunger, Thirst, or Warmth reaches `0.0`. The system must initiate an asynchronous damage tick loop, subtracting `2.0` Health units every 5 real-time seconds.
*   `Fainted (Game Over)`: Health reaches `0.0`. Freeze all controller inputs and dispatch a broadcast event to load the End Scene.

### 3. Failsafe & Edge-Case Constraints
*   **Clamping:** Metrics must be strictly clamped between `0.0` and `100.0`. Consuming items cannot overflow data structures past maximum caps.
*   **Pause State Logic:** All decay ticks must listen to the global game state; if the player opens the Pause or Inventory menu, decay calculations must instantly freeze.