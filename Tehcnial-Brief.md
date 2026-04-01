## Overview
This document defines the technical foundation of _Camp Craft_, a cozy survival game centered on exploration, resource management, and environmental interaction. The goal of this technical structure is to support a **low-stress, systemic gameplay experience**, where systems interact to create a responsive and immersive forest ecosystem.

Rather than treating systems as isolated features, this architecture emphasizes **interconnected gameplay loops**:

-   Player actions affect the environment
-   The environment influences survival systems
-   Survival systems shape player decision-making

---
## Game Engine & Development Tools
The following toolchain prioritizes accessibility for the team while remaining scalable as systems grow in complexity.  
All systems should be implemented using the specified Unity frameworks to ensure consistency, maintainability, and compatibility across the project.

-   **Unity 6.3.6f1** game engine
-   **Universal Render Pipeline (URP)** for optimized stylized rendering
-   **Unity UI Toolkit** _(required for all UI implementation)_
-   **Unity New Input System** _(required for all player input handling)_
-   **C# scripting** for gameplay systems
-   **Blender** for low-poly asset creation
-   **Git-based version control** to support collaborative development
-   **Visual Studio or Rider** for scripting and debugging

---

## Player Controls

The game is designed primarily for **PC with full Steam Deck compatibility**, meaning all input and UI decisions must support both mouse/keyboard and controller play.

### Input Philosophy

Input is designed around **context-sensitive interaction** rather than complex control schemes. A single interaction key/button adapts based on what the player is targeting (e.g., gathering, interacting, crafting).

This reduces friction and reinforces the game’s “cozy” design goal.

#

### Input Controls

-   **Keyboard & Mouse (Primary)**
    -   WASD: Movement
    -   Mouse: Camera control
    -   E: Interact
    -   Tab: Inventory
    -   Number keys: Quick slots
-   **Controller Support (Steam Deck priority)**
    -   Left stick: Movement
    -   Right stick: Camera
    -   Face buttons: Interact, jump, craft
    -   Triggers: Context actions (gather/use)

---

## Resolution

The game targets a **16:9 aspect ratio** to ensure consistency across PC and Steam Deck devices.

**Supported Resolutions:**

-   **1280×720** (minimum supported)
-   **1920×1080** (standard target)
-   **2560×1440** (optional high-end support)

All in-game cameras and rendering systems should be designed with this aspect ratio in mind to prevent stretching or unintended framing issues.

#

### UI Framework & Scaling

The user interface will be implemented using **Unity UI Toolkit** to ensure a consistent, modern, and maintainable UI workflow across the project.

UI layouts should be built using **flexbox-based layout principles** provided by UI Toolkit, rather than fixed positioning. This allows the interface to adapt cleanly across different screen sizes and resolutions.

**Scaling Considerations:**

-   UI must remain readable and usable at **720p (minimum resolution)**
-   Elements should scale proportionally across resolutions without overlap or clipping
-   Font sizes, padding, and spacing should be tested on both **standard PC displays and Steam Deck screen sizes**

> [!IMPORTANT]
> Legacy Canvas-based UI systems should not be used to avoid inconsistency in implementation.
>

---

## Performance Targets

Performance is a key constraint due to the dynamic nature of the environment.

-   Target: **60 FPS on mid-range PC**, **40–60 FPS on Steam Deck**
-   The forest environment is optimized through:
    -   Level of Detail (LOD) systems for distant objects
    -   Occlusion culling to reduce unnecessary rendering
    -   Lightweight shaders compatible with URP

Design decisions (such as limiting the number of active wildlife agents) directly support these performance goals.

---

## Required Software / Hardware Dependencies

### Development Requirements
-   Unity Hub + Unity Editor (LTS version)
-   Git client (GitHub Desktop recommended)
-   Blender
-   IDE: Visual Studio or JetBrains Rider

**Unity Package Dependencies** (must be installed for the project to function correctly):

-   **Unity UI Toolkit** – for all UI implementation
-   **Unity New Input System** – for player input handling
-   **Third Person Controller (Unity Starter Assets Package)** – for rapid player movement and camera setup
-   **[Simple Hierarchy Folders](https://github.com/ProfessorAkram/SimpleUnityHierarchyFolder)** – to ensure consistent organization of assets, prefabs, and scripts

These packages and templates are **required**, not optional. They provide standardized systems that support collaboration, maintainability, and rapid prototyping.

#

### Minimum Player Hardware
-   CPU: Intel i5 / Ryzen 5
-   RAM: 8 GB
-   GPU: Integrated or low-mid tier (GTX 1050 equivalent)
-   Storage: ~2–5 GB

The game is intentionally scoped to avoid high-end hardware requirements, aligning with its accessible design philosophy.