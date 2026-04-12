## Design Philosophy

All world objects are built using a shared interaction framework. This ensures consistency across gameplay systems.

---

## 🧩 Entity Categories

| Category | Description |
|----------|-------------|
| Player   | The central actor composed of multiple systems (movement, survival, inventory, etc.). |
| Wildlife | Autonomous agents driven by behavior systems. They respond dynamically to player presence and environmental conditions. |
| **[Items](Item-System)**    | Collectible, usable, and craftable objects that support survival, crafting, exploration, and progression. |