---
layout: assignment-spec
course_id: CSG-1000 / CSG-2000
assignment_num: A3
brief_type: Tier 3 Architecture Spec (Asset & Pipeline Blueprint)
project_correlate: Camp Craft
---

# 📐 Architecture Spec: Game-Ready Wildlife Asset Pipeline

## 🛠️ Production Constraints
To maintain a stable frame rate on target hardware (Steam Deck), you must model, texture, and export a game-ready **Wolf Asset** for *Camp Craft*. This asset must strictly conform to our technical optimization guidelines and naming conventions to ensure the engine import tools do not reject the build.

### 1. Topology & Mesh Budgets
*   **Maximum Polycount:** The skeletal mesh must not exceed **2,500 triangles** total. 
*   **Quads/Tris Only:** Ngons are strictly prohibited and will cause automated ingestion pipeline failure.
*   **Pivots:** The model’s transform origin point must be centered exactly at `(0,0,0)` between the asset's front paws at ground level before rigging.

### 2. Rendering & Texture Budgets
*   **Workflow:** Must utilize a strict **PBR (Physically Based Rendering)** Metallic/Roughness stylized shader model.
*   **Texture Limit:** A maximum of **one (1) texture set** at a locked resolution of **2K ($2048 \times 2048$ pixels)**.
*   **Maps Required:** Albedo/BaseColor, Roughness, Normal, and Ambient Occlusion. Packing Roughness into the Alpha channel of the Metallic map is required.

### 3. Strict Pipeline Compliance & File Naming
Assets must utilize the standard lowercase, snake_case syntax defined in the `26SP_FileNaming_Scheme`. Deviation will result in an automatic pipeline error.
*   **Root Folder Destination:** `_content/art/actors/wildlife/wolf/`
*   **Skeletal Mesh Name:** `sk_wolf_01.fbx`
*   **Texture Map Names:** 
    *   `t_wolf_01_albedo.png`
    *   `t_wolf_01_normal.png`
    *   `t_wolf_01_rma.png` (Roughness/Metallic/AO packed)